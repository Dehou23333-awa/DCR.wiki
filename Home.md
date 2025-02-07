# Dehou Chat Room (DCR) 💬 - 简洁实用的在线聊天室

## 🚀 简介

欢迎来到 Dehou Chat Room (DCR)！🎉 这是一个基于 Flask 和 Socket.IO 构建的实时在线聊天应用。DCR 旨在提供一个简洁、流畅、安全的用户体验，让你与世界各地的朋友实时交流，分享你的想法，参与有趣的讨论。无论你是想寻找新的伙伴，还是仅仅想找个地方放松心情，DCR 都欢迎你！🤝

## ✨ 特性

*   **实时聊天:** 基于 Socket.IO 实现的实时消息传输，让你体验零延迟的沟通。💨
*   **多聊天室支持:**  创建和加入不同的聊天室，和不同兴趣的朋友畅聊。 🏘️
*   **简洁的用户界面:**  基于 Tailwind CSS 和 DaisyUI 构建，提供美观、易用的用户界面。 🎨
*   **管理员面板:**  强大的管理员功能，轻松管理用户、聊天室等。 👮
*   **安全可靠:**  使用 CSRF 保护、输入清理和密码哈希等技术，确保应用的安全性和可靠性。🛡️
*   **可定制性:**  基于 Flask 框架，方便进行二次开发和定制。 ⚙️
*   **用户身份管理:** 支持用户修改昵称、修改密码，管理员可以模拟登录用户，方便管理。 🔑

## 🛠️ 技术栈

*   **后端:**
    *   Flask (Python):  Web 应用框架。
    *   Flask-SocketIO:  SocketIO 集成。
    *   SQLite:  嵌入式数据库。
    *   Werkzeug: 提供 CSRF保护和密码哈希等功能
    *   python-dotenv: 读取环境变量
*   **前端:**
    *   Tailwind CSS:  原子化 CSS 框架。
    *   DaisyUI:  Tailwind CSS 组件库。
    *   Socket.IO (JavaScript 客户端):  客户端 SocketIO 库。
    *   Timeago.js：显示相对时间
*   **部署:**
    *   Gunicorn: WSGI 服务器。
    *   Nginx: 反向代理服务器。

## 🧑‍💻 如何开始

[快速开始](https://github.com/Dehou23333-awa/DCR/wiki/%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B-%F0%9F%9A%80)

## 🔑 管理员账户

默认管理员账户：

*   用户名: `admin`
*   密码: `CHANGEME`  ⚠️ **请务必立即修改默认管理员密码！** ⚠️

## 🤝 贡献

欢迎参与 DCR 的开发！如果你有任何建议或发现了 Bug，请提交 Issue 或 Pull Request。一起让 DCR 变得更好！ ❤️

## 📜 许可

MIT License