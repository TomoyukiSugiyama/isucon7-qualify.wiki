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
# ログイン
$ docker exec -it isucon7-qualifier_app_1 bash
(# ホストマシンでベンチを実行しておく)
($ docker-compose up bench)
# プロファイラを実行
go# go tool pprof http://localhost:6060/debug/pprof/profile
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

