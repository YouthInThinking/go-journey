# go-journey

我的 Go 中级进阶之旅 —— 目标:2026-12-31 前达到中级 Go 开发工程师水准。

## 怎么跑
单一 module,每个练习是一个子目录,里面一个 `main.go`。运行某个练习:

```bash
go run ./phase1-fundamentals/xxx-demo
```

## 目录
- `phase1-fundamentals/` 第 1–4 周:基础,目标是"不看教程能写出小脚本"
- `phase2-cli/` 第 5–8 周:接口/错误处理/测试,交付一个带测试的 CLI
- `phase3-concurrency/` 第 9–12 周:并发,交付并发下载器
- `phase4-restapi/` 第 13–16 周:REST API + 数据库
- `phase5-capstone/` 第 17–18 周:读开源 + 综合项目

## 纪律
- 每天最低写 20 分钟代码;没写代码 = 这天算没学
- 卡住先自己死磕 15 分钟,到点就问导师
- 啃不动的概念记进 `blockers.md`,跳过继续走,周末集中还债
- 每天在 `log.md` 记一行

## 终点线(8 项能勾 7 项 = 中级达标)
1. 30 分钟内徒手写出读文件/调 API/处理数据的脚本
2. 熟练 struct / method / interface
3. Go 惯用错误处理(wrap、errors.Is/As)
4. 并发:goroutine + channel + select + context + sync
5. 标准库:net/http、encoding/json、io、os、database/sql
6. 工程化:go mod、项目布局、表驱动测试
7. 读懂并改动一个中小型开源 Go 项目
8. 独立交付带测试的 REST API + CLI 工具
