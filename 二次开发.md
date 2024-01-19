## 代码结构
```
goInsight    后端代码
goInsight-fe 前端代码
```

## build前端代码
```
yarn build ---mode production --dest ../goInsight/dist
```

## build后端代码
```
GOOS=linux GOARCH=amd64 go build -o bin/goInsight -ldflags "-X main.version=1.0.0" main.go
```