# This README is write by AI(hy4flash)
# 生成式人工智能产物仅供参考 请仔细辨别！
---

## 1. 这个项目是什么

GAFBot 是面向 Telegram 号商的多功能 Bot，使用 Python 编写（`README.md:20-22`）。它不是单一进程，而是两个常驻进程一起工作：

| 进程 | 入口 | 作用 |
| --- | --- | --- |
| Telegram Bot | `bot.py` | 菜单、命令、文件上传、批量任务调度；用 `python-telegram-bot` 的 `run_polling()` |
| 验证码 Web 服务 | `luyou.py` | Flask 提供 `/getcode`，按 `id` 读取 `acd/` 下的 session 取验证码/2FA |

统一由 `start.py` 拉起并守护：`start.py:23-40` 依次启动 `luyou.py`、`bot.py`，每 5 秒检查一次，子进程退出就重启。

```text
start.py
├── luyou.py   → Flask :7788 → /getcode?id=xxx
└── bot.py     → Telegram 长轮询 → 菜单/任务 → task_engine.py → 各业务模块
```

---

## 2. 部署前要确认的事

### 2.1 环境与版本

- **Python 版本**：仓库没有明确声明版本（`README.md` 只写了 `pip install -r requirements.txt`）。仓库内的 `.pyc` 是 `cpython-311`，因此建议用 **Python 3.11**。
- **依赖**：`requirements.txt` 共 50 项且**全部没有锁定版本**（`requirements.txt:1-50`）。其中 `opentele-kugua` 不是常见的官方发行名，安装失败时先确认私有源/供应商包是否可用；这一点不确定，需要在你的环境里实测。
- **网络**：Bot 需要能连 Telegram API；Web 服务默认监听 `0.0.0.0:7788`（`luyou.py:422-423`）。
- **不要直接双击运行**：所有配置和数据路径都是相对路径，必须在源码根目录启动。

### 2.2 目录布局

```text
D:\gafbot\GAFBot\
├── acs\                     # 历史/示例账号数据，当前代码没有引用，别当运行时目录
├── wiki\                    # 本文档所在位置
└── GAFBot\                  # 真正的源码根目录（Git 仓库在这里）
    ├── .env                 # 配置；注意：当前已被 Git 跟踪
    ├── requirements.txt
    ├── start.py
    ├── bot.py
    ├── luyou.py
    ├── task_engine.py
    ├── i18n.py
    ├── pay.py
    ├── proxy.txt
    ├── suc.html
    ├── unavailable.html
    ├── copy.svg / logo.svg
    ├── users.json           # 运行后生成，用户/VIP/语言
    ├── orders.json          # 运行后生成，支付订单
    ├── sessions\            # 登录功能导出的 session/json/tdata
    ├── downloads\           # 运行时临时文件
    └── acd\                 # 转 API 与验证码服务使用的 session/api.json
```

注意：`acs/`（c）和代码里的 `acd/`（d）是两个不同目录。当前代码只使用源码根目录下的 `acd/`，由 `bot.py:937` 和 `zhuanapi.py:471` 自动创建；外层 `acs/` 没有任何 `.py` 引用。

---

## 3. 快速部署

### 3.1 Windows / PowerShell

```powershell
cd D:\gafbot\GAFBot\GAFBot
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python start.py
```

如果激活虚拟环境时报执行策略错误，可先在当前窗口执行：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### 3.2 Linux

```bash
cd /opt/gafbot/GAFBot
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python start.py
```

路径按你实际上传的位置调整，重点是 **`cd` 到含 `start.py` 的目录再启动**。

### 3.3 用 systemd 常驻（可选）

仓库没有附带 systemd/supervisor/Docker 配置。最小可用示例：

```ini
[Unit]
Description=GAFBot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/gafbot/GAFBot
ExecStart=/opt/gafbot/GAFBot/.venv/bin/python start.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`WorkingDirectory` 不能省，否则相对路径会指错地方。

---

## 4. 配置 `.env`

`.env` 必须放在**源码根目录**，也就是和 `start.py` 同一层。代码里 `load_dotenv()` 在 `bot.py:63`、`luyou.py:20` 等位置执行。

> `.gitignore` 写了 `.env`，但当前仓库实际上已经把 `.env` 加进版本控制了。里面如果有真实 token，公开仓库前必须先处理，见第 8 节。

### 4.1 最小配置模板

下面只是占位示例，不要原样用于生产：

```dotenv
SERVER_IP=127.0.0.1
API_PORT=7788
DM=

BOT_TOKEN=replace-with-bot-token
ADMIN_ID=123456789
TELEGRAM_APP_ID=replace-with-app-id
TELEGRAM_APP_HASH=replace-with-app-hash

OKPAY_ID=
OKPAY_TOKEN=
OKPAY_PAYED=
OKPAY_COST=
OKPAY_RETURN_URL=https://t.me/

START_JOIN_USERNAME=
START_MESSAGE=
START_MESSAGE_UN=
START_JOIN_MESSAGE=

MK_TIME=4
MK_LIST_TIME=120
THREADS=1
TASK_TIMEOUT=1800
ACCOUNT_TIMEOUT=120
ADS_1=
ADS_2=
ADS_3=
```

实际仓库的 `.env` 还包含大量 `*_BACK`、`*_BACK_EN`、`*_BACK_TW` 文案键，建议直接以现有 `.env` 为模板修改。

### 4.2 关键变量说明

| 变量 | 默认值 | 说明 / 代码位置 |
| --- | --- | --- |
| `BOT_TOKEN` | 无 | Telegram Bot Token；缺失时 `bot.py:939` 构建应用会失败 |
| `ADMIN_ID` | 无 | 管理员 Telegram 数字 ID；`bot.py:732,751,769,780` 用**整个字符串**比较，多个管理员用逗号拼接会让 Bot 命令失灵 |
| `TELEGRAM_APP_ID` | 无 | `luyou.py:26` 直接 `int(...)`，没配会让验证码服务启动失败 |
| `TELEGRAM_APP_HASH` | 无 | 同上；其他模块有内置兜底值，但 Web 服务没有 |
| `API_PORT` | `7788` | Flask 监听端口（`luyou.py:28,423`）；转 API 链接也会用它（`zhuanapi.py:28,475`），改端口时 Nginx 要同步 |
| `SERVER_IP` | 无 | 转 API 链接的主机部分（`zhuanapi.py:27,475`） |
| `DM` | 空 | 域名；设置后直接作为链接前缀，覆盖 `http://SERVER_IP:API_PORT`（`zhuanapi.py:476-477`） |
| `OKPAY_ID` / `OKPAY_TOKEN` | 无 | OkayPay 商户凭证（`bot.py:71-72`，`pay.py:74-82`） |
| `OKPAY_PAYED` | 空 | `.env` 注释里是“支付币种”，变量名容易误导 |
| `OKPAY_COST` | 空 | 金额；**留空时新用户默认直接是 `vip`**，填了才走免费/支付流程（`bot.py:97`） |
| `OKPAY_RETURN_URL` | `https://t.me/` | 支付返回地址（`pay.py:101`） |
| `START_JOIN_USERNAME` | 空 | 设置后要求用户先加入频道/群才能用 Bot（`bot.py:844-855`） |
| `START_MESSAGE` / `START_MESSAGE_UN` | 空 | VIP / 非 VIP 启动文案；支持 `\n`，VIP 文案支持 `{USER}` |
| `START_JOIN_MESSAGE` | 空 | 未入群提示；对应三语键 `START_JOIN_MESSAGE_EN/_TW` |
| `ADS_1` ~ `ADS_3` | 空 | 格式 `文字-URL`，按第一个 `-` 拆开；用于菜单按钮和网页 meta（`bot.py:895-900`，`luyou.py:138-151`） |
| `MK_TIME` | `4` | 上传解压后的单文件上限，单位 MB（`chaibao.py:19` 等） |
| `MK_LIST_TIME` | `120` | 单任务提醒时间，可写 `120S`（`chaibao.py:20` 等） |
| `THREADS` | `1` | 批量任务并发协程数（`task_engine.py:16-18`） |
| `ACCOUNT_TIMEOUT` | `120` | 单账号处理超时秒数（`task_engine.py:21`） |
| `TASK_TIMEOUT` | `1800` | 整批任务看门狗秒数，多个模块调用 `arm_timeout()` |
| `*_BACK` 及 `_EN/_TW` | 空 | 各功能入口说明文案；读取优先级见第 6.2 节 |

注意：`MK_TIME`、`MK_LIST_TIME` 这类别名在 `.env` 中**留空会报错**，因为代码对空字符串做 `int()`；不想配置就删掉该行，让它走默认值。

---

## 5. 启动与验证

### 5.1 启动顺序

```powershell
python start.py
```

正常时能看到类似输出：

```text
启动 luyou.py...
启动 bot.py...
Bot 正在运行...
```

然后单独验证两个进程：

```powershell
# Bot 是否在 Telegram 回复 /start：手动发消息测试

# Web 服务是否在监听：缺少 id 参数应返回 400
curl http://127.0.0.1:7788/getcode

# 依赖是否能导入
python -c "import telegram, telethon, opentele, flask; print('ok')"
```

### 5.2 Nginx 反向代理

README 给的是 `/getcode` 反代示例（`README.md:54-68`）：

```nginx
server {
    listen 80;
    server_name 你的域名;

    location /getcode {
        proxy_pass http://127.0.0.1:7788;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

生产环境建议补 HTTPS、访问来源限制或 Basic Auth：`/getcode` 会返回验证码和 2FA，属于高敏感接口。`copy.svg` / `logo.svg` 也由 Flask 提供（`luyou.py:414-420`），如果页面图标加载不出来，需要一并反代或改成静态托管。

### 5.3 代理配置

`proxy.txt` 可选，放在源码根目录。README 要求 IPv4 出口的 HTTP 代理（`README.md:70-78`）：

```text
IP:端口:账户:密码:过期时间戳
```

- 每行一个，`#` 开头是注释。
- 过期时间戳是 Unix 秒级时间戳；解析后会过滤已过期代理（`luyou.py:34-84`）。
- 代理列表缓存 60 秒；改完不需要重启，但最多等一分钟。
- 使用代理后操作耗时明显增加，配合 `ACCOUNT_TIMEOUT` / `TASK_TIMEOUT` 一起调。

---

## 6. 运行时数据文件

| 路径 | 生成方式 | 作用 |
| --- | --- | --- |
| `users.json` | 首次用户进入时 `pay.py:153-167` | 用户 ID、姓名、VIP 状态、语言 |
| `orders.json` | 支付流程 `pay.py:12-26` | 待支付订单；每 60 秒清理过期订单（`bot.py:957`） |
| `acd/api.json` | 转 API 功能 `zhuanapi.py:569-579` | `id → 手机号 / 2FA / app_id / app_hash / 设备指纹` 的映射 |
| `acd/<id>.session` | 转 API 功能复制生成 | 验证码服务按 `id` 打开对应会话（`luyou.py:220`） |
| `sessions/<phone>.session` | 登录功能 `login.py:107-108,301-302` | 手机/扫码登录导出的会话 |
| `sessions/<phone>.json` | 登录功能 `login.py:229,430` | 设备指纹、`app_id/hash`、2FA 等，后续批量任务会读 |
| `downloads/` | `bot.py:936` 自动创建 | 上传 ZIP、导出文件等临时目录 |
| `suc.html` / `unavailable.html` | 源码自带 | 验证码成功/失败页，`luyou.py:153-167,209-253` 渲染 |
| `copy.svg` / `logo.svg` | 源码自带 | Web 页面静态资源 |

**这些文件都等价于账号凭证，不要提交到 Git，也不要用普通 HTTP 明文传输。**

---

## 7. 自己改：最小改动路径

### 7.1 新增一条命令

1. 在 `bot.py` 写一个异步处理函数，签名用 `(update: Update, context: ContextTypes.DEFAULT_TYPE)`。
2. 在 `bot.py:939-945` 附近注册：

```python
app.add_handler(CommandHandler("mycmd", my_cmd_handler))
```

3. 如果需要出现在主菜单，在 `bot.py:872-893` 的 `keyboard` 里加按钮，并在 `process_button_callback()`（`bot.py:228-429`）加对应 `callback_data` 分支。
4. 文案不要写死：按钮用 `tr("menu.my_feature", lang)`，大段说明用 `get_env_i18n("MY_FEATURE_BACK", lang)`。

### 7.2 新增一个批量功能

推荐照着 `shaihuo.py:792-802` 或 `zhuanapi.py:559-561` 这套模式来：

1. 新建 `myfeature.py`，至少暴露：
   - `show_myfeature()`：展示说明和操作按钮；
   - `handle_myfeature_document()`：接收 ZIP / session / tdata；
   - `user_myfeature_states = {}`：保存用户当前步骤。
2. 在 `bot.py` 顶部 import，在 `process_button_callback()` 里接入菜单分支。
3. 如果有中间步骤，在 `bot.py:430-598` 的文本/文档分发里加状态分支；同时在 `start()` 开头清理该状态，避免用户中途返回主菜单后卡住。
4. 批量执行用 `task_engine.py`：

```python
task = BatchTask(user_id, chat_id, accounts, module_name="myfeature")
wd = arm_timeout(task, int(os.getenv("TASK_TIMEOUT", "1800")))
await run_batch(update, context, task, process_one, on_progress=on_progress)
wd.cancel()
```

`process_one(item, task)` 里只处理一个账号；并发度、单账号超时、停止按钮和进度消息由 `run_batch()` 统一管理（`task_engine.py:67-182`）。

### 7.3 改文案与多语言

- 内置字典：`i18n.py:5-451` 的 `STRINGS`，加三语键：

```python
"menu.my_feature": {"zh": "我的功能", "tw": "我的功能", "en": "My Feature"},
```

- `tr()` 缺键会回退简体（`i18n.py:470-475`）。
- 可在 `.env` 覆盖的说明文案走 `get_env_i18n()`：依次读 `KEY`、`KEY_EN`、`KEY_TW`，再回退内置字典（`i18n.py:496-518`）。
- `.env` 里的 `\n` 会被自动替换成真实换行。
- 用户语言存在 `users.json` 的 `lang` 字段，用 `/lang` 切换。

### 7.4 改验证码 Web 页面

- 路由：`luyou.py:209-253` 的 `/getcode`。
- 错误文案映射：`luyou.py:237-250`。
- 成功/失败页模板：源码根目录的 `suc.html`、`unavailable.html`；`render_with_ads()` 会替换 `{code}`、`{twofa}`、`{time}`、`{error}` 等占位符并注入广告 meta。
- 端口：`API_PORT`（`luyou.py:28,423`）。

### 7.5 加一个环境变量

1. 在使用处 `os.getenv("MY_OPTION", "默认值")`。
2. 把新键写进 `.env`。
3. 如果是面向用户的说明文案，同时补 `MY_OPTION_EN` / `MY_OPTION_TW`，并用 `get_env_i18n()` 读取。

---

## 8. 已知风险与注意事项

这些不是“必须马上修好才能跑”的阻断项，但改代码或上线前应该知道：

1. **`.env` 已被 Git 跟踪**：`.gitignore:7` 写了 `.env`，但 `git ls-files .env` 仍有输出。真实 token 一旦提交就应视为泄露；公开仓库前先 `git rm --cached .env`，并轮换所有凭证。
2. **`/getcode` 没有鉴权**：只靠 `id` 参数，且会返回验证码和 2FA（`luyou.py:209-253`）。必须放在 HTTPS + 访问控制后面。
3. **`qingli.py:161` 使用 `eval()`** 解析远端错误文本，存在代码执行风险。改成 `ast.literal_eval()` 或直接正则提取更安全。
4. **支付请求关闭 TLS 校验**：`pay.py:111,138` 传了 `verify=False`，存在中间人风险。
5. **JSON 文件读改写无锁**：`pay.py:23-26,164-167` 的 `users.json` / `orders.json` 在并发下可能丢更新。
6. **管理员 ID 只支持单个**：`bot.py:732,751,769,780` 用整个字符串比较；部分业务模块虽然会 `split(",")`，但 Bot 命令不会。
7. **默认 Telegram API 值硬编码**：多个模块 fallback 到同一组 `app_id/app_hash`，建议全部改为自己的 API 凭证，降低共用指纹风险。
8. **session / json / `.Passkey` 是敏感文件**：改名会影响设备指纹（`task_engine.py:335-355` 从 session 文件名推导 `unique_id`），不要随手重命名。

---

## 9. 故障排查速查

| 现象 | 常见原因 | 检查 |
| --- | --- | --- |
| `bot.py` 启动即退出 | `BOT_TOKEN` 缺失/错误 | 看日志里 `ApplicationBuilder().token(...)` 报错 |
| 验证码服务起不来 | `TELEGRAM_APP_ID/HASH` 没配 | `luyou.py:26-27` 无默认值，`int(None)` 会直接抛错 |
| 提示 `文件不存在` | 启动目录不对 | 必须 `cd` 到含 `start.py` 的源码根目录 |
| `/getcode` 404 Session不存在 | `acd/` 里没有对应 session | 先用“转 API”功能生成，或检查 `id` 是否正确 |
| 导入失败 | 依赖没装全或版本不兼容 | 确认虚拟环境已激活；重点看 `opentele-kugua`、`cryptg`、`TgCrypto` |
| 任务很慢或大量超时 | 代理导致延迟；`THREADS` 太低；超时设置太小 | 调 `ACCOUNT_TIMEOUT` / `TASK_TIMEOUT`，必要时调 `THREADS` |
| 用户进不了菜单 | 未入群或不是 VIP | 检查 `START_JOIN_USERNAME`、`OKPAY_COST`、`users.json` 的 `status` |
| 改完代码不生效 | 改的是外层目录，或没重启 | 改 `GAFBot\GAFBot\*.py`，然后重启 `start.py` |

---

## 10. 一句话记住

**在源码根目录配好 `.env`，`pip install -r requirements.txt`，`python start.py`；改功能先找 `bot.py` 的分发，再找 `task_engine.py` 的批量执行，最后补 `i18n.py` 的文案。**
