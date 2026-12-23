# Wallet Balance Multi-Function Collider

钱包余额多功能碰撞器 — 纯 Rust 单文件桌面软件（约 4.9 MB）。

**本地生成 BIP39 助记词 → 本地派生多链地址 → 直连 RPC/API 查余额 → 命中自动保存**（不加载浏览器/插件，查余额需联网）。

## 功能

- **双查询模式（单选）**
  - **EVM 多链**：ETH / BSC / ARB / OP / BASE / AVAX，6 条链原生币 + USDT，Multicall3 `aggregate3` 整批压成 1 个 `eth_call`
  - **TRON 单链**：TRX + TRC20 USDT，按 API Key 轮换查询
- **并发线程**：仅 1 / 5 / 10 / 20 四档，默认 1 线程免费
  - 5 线程卡密 （TG 频道免费获取：https://t.me/eth18188 ）
  - 10 线程卡密 （TG 联系作者 ）
  - 20 线程卡密 （TG 联系作者 ）
  - 卡密激活后永久使用，
- **批量与日志**：每批 20 条助记词；底部日志实时滚动显示每次查询结果（最多 400 行）
- **命中自动保存**：任一链原生币或 USDT 余额 > 0 即命中，保存到 `output\success\hit_*.txt`并后台静默推送钉钉通知；卡密激活成功同样后台静默推送钉钉（界面不显示推送状态）
- **内置 TronGrid Key**：9 个 Key 自动轮换，界面留空即可用；也可填自己的 Key（多个逗号分隔）

## 使用

1. 双击 `Wallet Balance Multi-Function Collider.exe` 启动（无需安装）
2. 选择并发线程（5/10/20 需点开输入卡密激活）
3. 选择查询模式：`EVM 多链` 或 `TRON 单链`（二选一）
4. 需要 TRON 时在 `TRON API Key` 输入框填 Key（留空=内置 Key 轮换）
5. 点 **开始运行**，日志区实时滚动结果；**停止** 后可在输出目录查看 `success\hit_*.txt`

## TRON API Key 获取教程（TronGrid）

1. 打开 **https://www.trongrid.io/，点右上角 **Sign In / Sign Up**
2. 填邮箱 + 密码注册，去邮箱点验证链接
3. 登录后进入 **Dashboard** → 左侧 **API Keys** → **Create New Key**
4. 填个项目名（如 `wallet`）确认创建，复制生成的 UUID 格式 Key（如 `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`）
5. 回到软件粘贴到 **TRON API Key** 输入框 → 点显示核对 → 开始运行
   - 留空 = 使用内置 9 个 Key 自动轮换
   - 多个 Key 用英文逗号分隔（`key1,key2,key3`），按请求轮换，遇到 429 自动换 Key 重试
   - Key 会自动保存到 exe 同目录 `tron_api_key.txt`，下次启动自动回填；也可用环境变量 `TRON_API_KEY`

备选：打开 **https://www.trongrid.io/ 登录 → 个人中心 → API Keys → 创建，复制后同样填入即可。

## 命令行与环境变量

```bat
Wallet Balance Multi-Function Collider.exe --cli -w 1 --duration 60
Wallet Balance Multi-Function Collider.exe --check "助记词"
```

- `-w` 并发数（默认 1）、`--duration` 运行秒数、`--out` 输出目录、`--verbose` 明细、`--check` 单条查询
- `ONCHAIN_CHAINS` 命令行查询链（默认 `ETH,BSC,ARB,OP,BASE,AVAX`）、`ONCHAIN_BATCH` 每批数量（默认 20）
- `TRON_API_KEY` TRON Key（多个逗号分隔）、`ONCHAIN_TRON_INTERVAL_MS` TRON 请求间隔（默认 120ms）
- `ONCHAIN_RPC_<KEY>` 给指定链追加自定义 RPC URL（可带 Key），如 `ONCHAIN_RPC_BSC=https://...`

## 文件说明

```
Wallet Balance Multi-Function Collider.exe  主程序
activation.txt        卡密激活记录（签名+本机绑定）
tron_api_key.txt      界面填写的 TRON Key
output\success\       命中保存的 hit_*.txt
tools\make_font.py    改动界面文案后重建内嵌字体子集
```
