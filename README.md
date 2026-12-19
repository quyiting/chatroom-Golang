# chatroom-Golang
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个使用 Go + gorilla/websocket 实现的极简聊天室示例，附带一个无需构建的浏览器客户端。

## 功能

- WebSocket 实时收发消息
- 显示当前在线人数和在线用户列表
- 用户上线 / 下线系统通知
- 多个浏览器标签页即可模拟多用户聊天

## 技术栈

- Go 1.24.3
- [gorilla/websocket](https://github.com/gorilla/websocket) v1.5.3
- [gorilla/mux](https://github.com/gorilla/mux) v1.8.1

## 快速开始

```bash
go mod download
go run .
```

服务默认监听 `127.0.0.1:8080`，WebSocket 端点为 `ws://127.0.0.1:8080/ws`。

用浏览器打开 `local.html`，输入用户名后即可进入聊天室；多开几个标签页可以测试多人聊天。

> 先启动服务，再打开页面。若浏览器不允许 `file://` 页面连接本地 WebSocket，可以在当前目录执行 `python3 -m http.server 8000`，然后访问 `http://127.0.0.1:8000/local.html`。

## 项目结构

| 文件 | 作用 |
|---|---|
| `server.go` | HTTP 服务与 WebSocket 路由 |
| `hub.go` | 连接注册与消息广播 |
| `connection.go` | 单个连接的读写循环 |
| `data.go` | 消息结构 |
| `local.html` | 浏览器客户端 |

## 说明

这是一个用于学习 Go 并发与 WebSocket 的本地示例，没有鉴权、持久化和生产级安全配置，请勿直接暴露到公网。

## 开源协议

本项目采用 [MIT License](LICENSE) 开源。
