# 配置指南 ⚙️

本页面详细介绍了 Dehou Chat Room (DCR) 的各种配置选项。

## 环境变量

DCR 使用环境变量进行配置。 您需要在项目根目录下创建一个名为 `.env` 的文件，并在其中设置以下环境变量：

*   **`DATABASE_URL`**

    *   描述: 数据库连接 URL。
    *   格式: `chat.db` (SQLite)
    *   示例: `DATABASE_URL=chat.db`
    *   注意: SQLite 使用本地文件存储数据

*   **`SECRET_KEY`**

    *   描述: 用于加密 Session 和 CSRF Token 的密钥。
    *   示例: `SECRET_KEY=your_secret_key_here`
    *   注意: 请务必将 `your_secret_key_here` 替换为一个**安全、随机**的密钥。可以使用 Python 的 `secrets` 模块生成。
*   **`SESSION_COOKIE_SECURE`**

    *   描述:  是否只允许通过 HTTPS 连接发送 Session Cookie。
    *   值: `True` 或 `False`
    *   示例: `SESSION_COOKIE_SECURE=True`
    *   注意:  建议在生产环境中设置为 `True`，以提高 Session 安全性。
*   **`SESSION_COOKIE_HTTPONLY`**

    *   描述:  是否禁止 JavaScript 访问 Session Cookie。
    *   值: `True` 或 `False`
    *   示例: `SESSION_COOKIE_HTTPONLY=True`
    *   注意:  建议设置为 `True`，以防止 XSS 攻击。

*   **`TIMEZONE`**
     *  描述: 设置程序使用的时区
     *  示例: `TIMEZONE=Asia/Shanghai`
     *  注意: 默认使用 Asia/Shanghai 时区，您也可以修改为其他时区

## 日志配置

DCR 使用 Python 的 `logging` 模块进行日志记录。 可以通过修改 `chat_app/__init__.py` 文件中的代码来配置日志级别和日志格式。

## 用户界面定制

可以使用 Tailwind CSS 和 DaisyUI 来定制 DCR 的用户界面。 可以修改 `static/css/daisyui.min.css` 文件中的 CSS 变量，或者创建自定义的 CSS 文件。