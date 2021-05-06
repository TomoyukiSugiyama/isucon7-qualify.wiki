# redisの導入
redis立ち上げ
```yml
  redis:
    image: "redis:latest"
    ports:
      - "6379:6379"
    #volumes:
    #  - "./data/redis:/data"
    networks:
      - backend
```

appでは、go-redisをインストール

https://github.com/go-redis/redis

```
go get github.com/go-redis/redis/v8
```

# appの改造

```go
import (
	"context"
	"github.com/go-redis/redis/v8"
)
var ctx = context.Background()
var rdb *redis.Client
func init() {
	rdb = redis.NewClient(&redis.Options{
		Addr:     "redis:6379",
		Password: "", // no password set
		DB:       0,  // use default DB
	})
}
func getKey(key string, ctx context.Context) ([]byte, error) {
	res, err := rdb.Get(ctx, key).Bytes()
	if err != nil {
		return nil, err
	}
	return res, nil
}

func setKey(key string, value []byte, ctx context.Context) error {
	if err := rdb.Set(ctx, key, value, 10*time.Second).Err(); err != nil {
		return err
	}
	return nil
}
```

DBから取ってきて、iconsをredisに保存

```go
func main() {
	e.GET("/initialize_redis", getInitializeRedis)
}
func getInitializeRedis(c echo.Context) error {
	type Image struct {
		Name string
		Data []byte
	}

	imgs := []Image{}
	err := db.Select(&imgs, "SELECT name, data FROM image")
	if err != nil {
		return err
	}
	log.Printf("Loaded %d images", len(imgs))
	rdb.FlushDB(ctx)
	for _, img := range imgs {
		if err := setKey(img.Name, img.Data, ctx); err != nil {
			return err
		}
	}
	log.Printf("Save %d images", len(imgs))
	return nil
}
```
redisからiconを取ってくるように変更

```go
func getIcon(c echo.Context) error {

	name := c.Param("file_name")
	data, err := getKey(name, ctx)
}
```

# 結果
score : 6802 -> 103762

## 改造前

```
bench_1  | [isu7q-bench] 2021/05/05 13:03:53.539779 bench.go:187: CheckGetHistory 9.3997574s
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.041536 bench.go:394: validationMain() Done
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.041897 bench.go:313: ----- Request counts -----
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.041961 bench.go:316: GET|/icons/* 735
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042099 bench.go:316: POST|/message 397
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042189 bench.go:316: POST|/login 287
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042304 bench.go:316: GET|/channel/* 128
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042362 bench.go:316: GET|/fonts/glyphicons-halflings-regular.ttf 119
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042432 bench.go:316: GET|/css/bootstrap.min.css 119
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042592 bench.go:316: GET|/js/tether.min.js 119
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042751 bench.go:316: GET|/fonts/glyphicons-halflings-regular.woff2 119
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.042925 bench.go:316: GET|/favicon.ico 118
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.043068 bench.go:316: GET|/js/jquery.min.js 118
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.043268 bench.go:316: GET|/css/main.css 118
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.043457 bench.go:316: GET|/fonts/glyphicons-halflings-regular.woff 118
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.043584 bench.go:316: GET|/js/chat.js 118
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.043760 bench.go:316: GET|/fonts/glyphicons-halflings-regular.eot 117
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.043925 bench.go:316: GET|/fonts/glyphicons-halflings-regular.svg 117
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044072 bench.go:316: GET|/message?* 117
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044218 bench.go:316: GET|/js/bootstrap.min.js 116
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044267 bench.go:316: POST|/add_channel 95
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044484 bench.go:316: GET|/history/* 45
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044660 bench.go:316: GET|/profile/* 28
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044809 bench.go:316: POST|/profile 25
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044908 bench.go:316: POST|/register 24
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.044936 bench.go:316: GET|/fetch 21
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045100 bench.go:316: GET|/logout 18
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045168 bench.go:316: GET|/add_channel 4
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045303 bench.go:316: GET|/register 3
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045423 bench.go:316: GET|/login 3
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045479 bench.go:316: GET|/ 3
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045544 bench.go:319: ----- Other counts ------
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045693 bench.go:323: staticfile-200 2076
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.045798 bench.go:323: get-message-count 1818
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.046046 bench.go:323: load-level-up 3
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.046224 bench.go:323: message-bonus 1
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.046329 bench.go:326: -------------------------
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.046513 bench.go:405: get 2521
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.046743 bench.go:406: fetch 21
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.046876 bench.go:407: post 828
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.047118 bench.go:408: msg 1818
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.047401 bench.go:409: s304 0
bench_1  | [isu7q-bench] 2021/05/05 13:03:54.047526 bench.go:410: score 6802
```

## 改造後
```
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.256132 bench.go:190: CheckFecthUnreadCount 1.1587702s
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.756507 bench.go:394: validationMain() Done
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757520 bench.go:313: ----- Request counts -----
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757563 bench.go:316: POST|/login 3982
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757580 bench.go:316: POST|/message 2163
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757592 bench.go:316: GET|/history/* 1981
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757605 bench.go:316: GET|/message?* 1511
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757617 bench.go:316: GET|/profile/* 1015
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757646 bench.go:316: GET|/channel/* 1011
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757661 bench.go:316: GET|/logout 1010
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757732 bench.go:316: GET|/css/main.css 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757750 bench.go:316: GET|/fonts/glyphicons-halflings-regular.svg 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757764 bench.go:316: GET|/fonts/glyphicons-halflings-regular.woff2 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757779 bench.go:316: GET|/js/tether.min.js 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757795 bench.go:316: GET|/css/bootstrap.min.css 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757814 bench.go:316: GET|/favicon.ico 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757833 bench.go:316: GET|/js/jquery.min.js 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757868 bench.go:316: GET|/fonts/glyphicons-halflings-regular.eot 990
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757880 bench.go:316: GET|/js/chat.js 989
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757891 bench.go:316: GET|/fonts/glyphicons-halflings-regular.woff 988
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757902 bench.go:316: GET|/fonts/glyphicons-halflings-regular.ttf 988
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757916 bench.go:316: GET|/js/bootstrap.min.js 988
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757931 bench.go:316: POST|/register 936
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757946 bench.go:316: POST|/profile 931
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757976 bench.go:316: GET|/fetch 534
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.757991 bench.go:316: POST|/add_channel 97
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758006 bench.go:316: GET|/icons/* 29
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758016 bench.go:316: GET|/ 6
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758041 bench.go:316: GET|/register 6
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758052 bench.go:316: GET|/add_channel 6
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758079 bench.go:316: GET|/login 6
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758090 bench.go:319: ----- Other counts ------
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758101 bench.go:323: get-message-count 60981
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758115 bench.go:323: staticfile-200 11801
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758141 bench.go:326: -------------------------
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758302 bench.go:405: get 18988
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758333 bench.go:406: fetch 534
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758348 bench.go:407: post 8109
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758363 bench.go:408: msg 60981
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758378 bench.go:409: s304 0
[36mbench_1  |[0m [isu7q-bench] 2021/05/06 03:41:50.758406 bench.go:410: score 103762
```