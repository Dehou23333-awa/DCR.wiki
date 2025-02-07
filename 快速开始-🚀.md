# 快速开始 🚀 - 几分钟内启动 DCR！

本页面将指导您在本地或服务器上快速启动 Dehou Chat Room (DCR)。

## 准备工作 ⚙️

在开始之前，请确保您已经安装了以下软件：

*   **Python 3.7 或更高版本:**  从 [Python 官网](https://www.python.org/downloads/) 下载安装。
*   **Git:**  用于克隆代码仓库。 从 [Git 官网](https://git-scm.com/downloads) 下载安装。
*   **pip:** Python 包管理工具（通常随 Python 一起安装）。

## 本地启动 🏡

1.  **克隆代码仓库:**

    打开终端或命令提示符，运行以下命令：

    ```bash
    git clone https://github.com/Dehou23333-awa/DCR
    cd DCR
    ```

2.  **创建并激活虚拟环境 (推荐):**

    ```bash
    python3 -m venv venv    # 创建虚拟环境
    source venv/bin/activate  # (Linux/macOS) 激活虚拟环境
    venv\Scripts\activate  # (Windows) 激活虚拟环境
    ```

    使用虚拟环境可以隔离项目依赖，避免与其他 Python 项目冲突。

3.  **安装依赖:**

    ```bash
    pip install -r requirements.txt
    ```

    这将安装项目所需的所有 Python 包。

4.  **配置环境变量:**

    *   在项目根目录下创建一个名为 `.env` 的文件。
    *   在 `.env` 文件中添加以下内容 (示例)：

        ```
        DATABASE_URL=sqlite:///chat.db  # SQLite 数据库文件路径
        SECRET_KEY=your_secret_key_here  # 替换为你的安全密钥
        ```

        ⚠️ 请务必将 `your_secret_key_here` 替换为一个**安全、随机**的密钥。 可以使用 Python 的 `secrets` 模块生成：

        ```python
        import secrets
        print(secrets.token_urlsafe(32))
        ```

5.  **运行应用:**

    ```bash
    python main.py
    ```

    应用将在本地服务器上运行，默认地址为 `http://127.0.0.1:5000/`。

## 服务器部署 ☁️ (简要步骤)

1.  **购买并配置服务器:**

    选择一个云服务器提供商 (例如 AWS、阿里云、腾讯云)，购买一台云服务器。
    配置服务器的防火墙，允许 HTTP (80) 和 HTTPS (443) 端口的访问。

2.  **安装必要的软件:**

    通过 SSH 连接到服务器，并安装 Python、Git、pip 等软件。

3.  **克隆代码、创建虚拟环境、安装依赖 (同本地启动步骤)。**

4.  **配置 Gunicorn:**

    安装 Gunicorn： `pip install gunicorn`

    创建一个 Gunicorn 配置文件 (例如 `gunicorn.conf.py`)：

    ```python
    bind = "0.0.0.0:8000"  # 监听地址和端口
    workers = 3  # 工作进程数量 (根据服务器 CPU 核心数调整)
    worker_class = "gevent" # 使用 gevent 协程处理并发
    ```

5.  **配置 Nginx (反向代理):**

    安装 Nginx： `sudo apt install nginx` (Ubuntu/Debian)

    配置 Nginx 反向代理，将 HTTP 请求转发到 Gunicorn：

    ```nginx
    server {
        listen 80;
        server_name your_domain.com;  # 替换为你的域名

        location / {
            proxy_pass http://127.0.0.1:8000;  # Gunicorn 监听地址
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
    ```

    将 `your_domain.com` 替换为你的域名。

6.  **启动 Gunicorn 和 Nginx:**

    启动 Gunicorn： `gunicorn --config gunicorn.conf.py main:app`

    启动 Nginx： `sudo systemctl start nginx`

7.  **访问应用:**

    通过浏览器访问你的域名 (`your_domain.com`) 即可访问 DCR。

## 常见问题 ❓

*   **启动失败:**  检查 `.env` 文件是否存在！
*   **端口占用:**  请尝试更换应用监听的端口 (通过修改 `gunicorn.conf.py`)。

希望本页面能够帮助您快速启动 DCR！ 🎉