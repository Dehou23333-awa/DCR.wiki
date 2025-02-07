# 开发 🧑‍💻 - 贡献代码，共建 DCR！

本页面旨在帮助开发者参与 Dehou Chat Room (DCR) 的开发。

## 代码结构 🏛️

DCR 的代码结构如下：

```
dehou-chat-room/
├── main.py             # 应用入口点
├── requirements.txt    # 项目依赖
├── chat_app/
│   ├── __init__.py     # Flask 应用创建和配置
│   ├── config.py       # 应用配置
│   ├── db/
│   │   ├── database.py # 数据库操作函数
│   │   └── schema.sql  # 数据库 schema
│   ├── routes/
│   │   ├── auth.py     # 用户认证相关路由
│   │   ├── chat.py     # 聊天室相关路由
│   │   └── admin.py    # 管理员相关路由
│   ├── socket/
│   │   └── events.py   # SocketIO 事件处理函数
│   ├── templates/        # HTML 模板
│   └── utils/
│       ├── auth.py     # 权限验证装饰器
│       └── helpers.py  # 模板辅助函数
└── static/             # 静态资源 (CSS, JavaScript)
```

理解代码结构可以帮助您快速定位代码和理解项目。

## 开发流程 🔄

1.  **~~Star~~Fork 仓库:** 在 GitHub 上 ~~Star~~Fork DCR 仓库。
2.  **Clone Forked 仓库到本地:**  `git clone <你的 Forked 仓库地址>`
3.  **创建并切换到新的分支:**  `git checkout -b feature/your-feature-name`
4.  **进行代码修改:**  根据您的需要修改代码。
5.  **创建 Pull Request:**  在 GitHub 上创建 Pull Request，将您的代码合并到主分支。

## 贡献指南 📝

*   **提交 Issue:** 如果您发现了 Bug 或有任何建议，请提交 Issue。
*   **提交 Pull Request:** 如果您修复了 Bug 或添加了新功能，请提交 Pull Request。
*   **参与讨论:**  参与 Issue 和 Pull Request 的讨论，提供您的意见和建议。

## 开发提示 💡

*   **调试:**  使用 Flask 的调试模式 (`debug=True`) 可以方便地调试代码。
*   **日志:**  使用 `current_app.logger` 记录日志，方便排查问题。
*   **数据库:**  可以使用 SQLite 可视化工具查看数据库内容。
*   **测试:**  编写单元测试可以提高代码质量，减少 Bug。

## 感谢您的贡献！ ❤️

感谢您对 DCR 的贡献！ 您的代码将会让 DCR 变得更好！