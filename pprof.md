# pprofの導入

`app.go`に追記

```go
import (
	_ "net/http/pprof"
)

func main() {
	go func() {
		log.Println(http.ListenAndServe(":6060", nil))
	}()
}
```

# pprofで解析

```sh
＃ ビルド
$ docker-compose up -d --build app
＃ ビルドキャッシュが残っている場合は、キャッシュなしでビルドして起動
$ docker-compose build --no-cache app
$ docker-compose up -d app
# ログイン
$ docker exec -it isucon7-qualifier-docker_app_1 bash
(# あらかじめホストマシンでベンチを実行し、計測する)
($ docker-compose up bench)
# プロファイラを実行
go# go tool pprof http://localhost:6060/debug/pprof/profile
# main関数を解析
(pprof) list main
Total: 4.41s
ROUTINE ======================== main.(*Renderer).Render in /home/isucon/isubata/webapp/go/src/isubata/app.go
         0      170ms (flat, cum)  3.85% of Total
         .          .     38:type Renderer struct {
         .          .     39:   templates *template.Template
         .          .     40:}
         .          .     41:
         .          .     42:func (r *Renderer) Render(w io.Writer, name string, data interface{}, c echo.Context) error {
         .      170ms     43:   return r.templates.ExecuteTemplate(w, name, data)
         .          .     44:}
         .          .     45:
         .          .     46:func init() {
         .          .     47:   seedBuf := make([]byte, 8)
         .          .     48:   crand.Read(seedBuf)
ROUTINE ======================== main.addMessage in /home/isucon/isubata/webapp/go/src/isubata/app.go
         0       40ms (flat, cum)  0.91% of Total
         .          .    104:   }
         .          .    105:   return &u, nil
         .          .    106:}
         .          .    107:
         .          .    108:func addMessage(channelID, userID int64, content string) (int64, error) {
         .       40ms    109:   res, err := db.Exec(
         .          .    110:           "INSERT INTO message (channel_id, user_id, content, created_at) VALUES (?, ?, ?, NOW())",
         .          .    111:           channelID, userID, content)
         .          .    112:   if err != nil {
         .          .    113:           return 0, err
         .          .    114:   }
ROUTINE ======================== main.ensureLogin in /home/isucon/isubata/webapp/go/src/isubata/app.go
         0       90ms (flat, cum)  2.04% of Total
         .          .    151:
         .          .    152:func ensureLogin(c echo.Context) (*User, error) {
         .          .    153:   var user *User
         .          .    154:   var err error
         .          .    155:
         .       40ms    156:   userID := sessUserID(c)
         .          .    157:   if userID == 0 {
         .          .    158:           goto redirect
         .          .    159:   }
         .          .    160:
         .       50ms    161:   user, err = getUser(userID)
         .          .    162:   if err != nil {
         .          .    163:           return nil, err
         .          .    164:   }
         .          .    165:   if user == nil {
         .          .    166:           sess, _ := session.Get("session", c)

```
# 解析結果
getIconとjsonifyMessageに時間がかかっていることがわかる

```go
ROUTINE ======================== main.getIcon in /home/isucon/isubata/webapp/go/src/isubata/app.go
         0      1.40s (flat, cum) 32.18% of Total
         .          .    684:}
         .          .    685:
         .          .    686:func getIcon(c echo.Context) error {
         .          .    687:   var name string
         .          .    688:   var data []byte
         .      100ms    689:   err := db.QueryRow("SELECT name, data FROM image WHERE name = ?",
         .      1.20s    690:           c.Param("file_name")).Scan(&name, &data)
         .          .    691:   if err == sql.ErrNoRows {
         .          .    692:           return echo.ErrNotFound
         .          .    693:   }
         .          .    694:   if err != nil {
         .          .    695:           return err
         .          .    696:   }
         .          .    697:
         .          .    698:   mime := ""
         .          .    699:   switch true {
         .          .    700:   case strings.HasSuffix(name, ".jpg"), strings.HasSuffix(name, ".jpeg"):
         .          .    701:           mime = "image/jpeg"
         .          .    702:   case strings.HasSuffix(name, ".png"):
         .          .    703:           mime = "image/png"
         .          .    704:   case strings.HasSuffix(name, ".gif"):
         .          .    705:           mime = "image/gif"
         .          .    706:   default:
         .          .    707:           return echo.ErrNotFound
         .          .    708:   }
         .      100ms    709:   return c.Blob(http.StatusOK, mime, data)
         .          .    710:}
         .          .    711:
         .          .    712:func tAdd(a, b int64) int64 {
         .          .    713:   return a + b
         .          .    714:}
```

```go
ROUTINE ======================== main.jsonifyMessage in /home/isucon/isubata/webapp/go/src/isubata/app.go
         0      390ms (flat, cum)  8.84% of Total
         .          .    351:   return c.NoContent(204)
         .          .    352:}
         .          .    353:
         .          .    354:func jsonifyMessage(m Message) (map[string]interface{}, error) {
         .          .    355:   u := User{}
         .      380ms    356:   err := db.Get(&u, "SELECT name, display_name, avatar_icon FROM user WHERE id = ?",
         .          .    357:           m.UserID)
         .          .    358:   if err != nil {
         .          .    359:           return nil, err
         .          .    360:   }
         .          .    361:
         .          .    362:   r := make(map[string]interface{})
         .          .    363:   r["id"] = m.ID
         .          .    364:   r["user"] = u
         .       10ms    365:   r["date"] = m.CreatedAt.Format("2006/01/02 15:04:05")
         .          .    366:   r["content"] = m.Content
         .          .    367:   return r, nil
         .          .    368:}
         .          .    369:
         .          .    370:func getMessage(c echo.Context) error {
```


