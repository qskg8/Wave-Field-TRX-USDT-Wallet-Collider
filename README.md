# 钱包碰撞 · 本地 RPC 版（路线 B）

纯 Rust 单文件桌面软件（约 4.8 MB）：**本地生成 BIP39 助记词 → 本地派生多链地址 → 直连公共 RPC/API 查余额 → 命中即自动保存**。
不启动浏览器、不加载钱包扩展、不依赖外部运行库；查余额需要联网。

> 当前版本：`v4.2 Rust · Multicall3`

---

## 一、功能特性

- **双查询模式（单选）**
  - **EVM 多链模式**：ETH / BSC / ARB / OP / BASE / AVAX 共 6 条链，一次 `Multicall3.aggregate3` 把整批地址的原生币 + USDT 查询压成 **1 个 `eth_call`**（失败自动回退 JSON-RPC batch）
  - **TRON 单链模式**：TRX 原生币 + TRC20 USDT，按 API Key 轮换 + 全局节流查询
- **多线程并发**：仅 1 / 5 / 10 / 20 线程四档，默认 1 线程免费；5 / 10 / 20 线程需卡密永久激活
- **批量生成**：每个线程每批 20 条助记词（可用 `ONCHAIN_BATCH` 调整 1~50）
- **命中自动保存 **：任意链原生币或 USDT 余额 > 0 即判定命中，自动写入 `output\success\hit_*.txt`，日志提示「命中已自动保存」；
- **实时日志**：底部日志区滚动显示每次查询结果（批次耗时、链列表、失败原因），最多保留 400 行，可一键清空 / 打开目录
- **运行统计**：总运行次数、碰撞成功数量、运行状态、运行时长、平均速度、查询批次
- **内置 TronGrid Key**：9 个内置 Key 自动轮换，界面留空即可用；也支持填写自己的 Key（多个逗号分隔）
- **公告栏**：内置 TG 频道入口，5 线程卡密可在频道免费获取

---

## 二、界面说明

软件窗口分为四块：

| 区域 | 内容 |
|---|---|
| 顶部栏 | 标题、版本标签、运行状态胶囊（已停止 / 运行中 / 停止中）、**开始运行**、**停止** |
| 左栏 | **运行统计**（6 个统计卡片）、命中条件、输出目录与当前配置摘要 |
| 右栏上 | **并发线程**（1 / 5 / 10 / 20 线程按钮，未激活显示「卡密」）、激活面板、**公告栏**（TG 频道链接） |
| 右栏下 | **查询模式**（EVM 多链 / TRON 单链，二选一）、TRON API Key 输入框、运行说明 |
| 底部通栏 | **运行日志**（实时滚动）、自动滚动开关、清空、打开目录、官方网站 |

---

## 三、快速上手

1. 双击 `TPWalletCollisionRust.exe` 启动软件（无需安装）。
2. 选择**并发线程**：
   - `1 线程`：默认，免费直接可用
   - `5 线程`：卡密 （TG 频道可免费获取，见下文）
   - `10 线程`：卡密 （在TG联系作者）
   - `20 线程`：卡密 （在TG联系作者）
   - 点击锁定的线程按钮 → 在弹出面板输入卡密 → 点「激活」→ **永久生效**（写入 exe 同目录 `activation.txt`，下次启动自动读取；激活高线程会同时解锁低线程）
3. 选择**查询模式**（单选，选中一项另一项自动取消）：
   - `EVM 多链`：查 ETH BSC ARB OP BASE AVAX 的原生币 + USDT
   - `TRON 单链`：查 TRX + TRC20 USDT（建议填写自己的 TronGrid API Key，或直接留空使用内置 9 个 Key 轮换）
4. 点右上角 **开始运行**，底部日志开始滚动；点 **停止** 结束。
5. 命中后自动在 `output\success\` 生成 `hit_时间戳.txt`，文件内容示例：

```
time=2026-12-23 09:19:52
amount=SOL-SOL 0.00203928; TRON-TRX 4.073358
mnemonic=book fit fly ketchup also elevator scout mind edit fatal where rookie
url=local://ETH=0x3479... TRON=TDED... SOL=H7DX...
tokens=SOL-SOL=0.00203928 TRON-TRX=4.073358
```

---

## 四、卡密与激活说明

| 线程数 | 卡密 | 说明 |
|---|---|---|
| 1 线程 | 无需卡密 | 默认免费 |
| 5 线程 | 可在 TG 频道免费获取 |
| 10 线程 | 付费卡密 |（在TG联系作者）
| 20 线程 | 付费卡密 |（在TG联系作者）

- **5 线程卡密可免费获得**：加入 TG 频道 https://t.me/eth18188 ，在频道内免费获取卡密
- **卡密激活后可永久使用**：激活记录保存在 exe 同目录 `activation.txt`，重装/覆盖 exe 不影响（只要该文件还在）；删除该文件会重置激活状态
- 输入错误卡密会提示「卡密错误，请重新输入」，不会改变当前线程设置
- 激活 10 线程会同时解锁 5 线程；激活 20 线程会同时解锁 10 / 5 线程

---

## 五、TRON API Key 注册与获取教程（TronGrid）

TRON 没有批量查询接口（1 个地址 = 1 次 REST 请求），公共节点限流较严，**强烈建议申请一个免费的 TronGrid API Key** 填进软件。

### 方法一：TronGrid 官网注册（推荐）

1. 打开浏览器访问 **https://www.trongrid.io/**（TronGrid 是 TRON 官方提供的 API 服务）。
2. 点击页面右上角的 **Sign In / Sign Up**（登录 / 注册）。
3. 选择 **邮箱注册**：填写常用邮箱 + 设置密码，提交后去邮箱点击验证链接完成注册（没收到可查垃圾箱）。
4. 登录后进入 **Dashboard（控制台）**。
5. 在左侧菜单找到 **API Keys**（或首页的 "Create API Key" 按钮）。
6. 点击 **Create New Key / 新建 API Key**，随便填一个项目名称（例如 `wallet-check`），确认创建。
7. 页面会生成一串 **UUID 格式的 Key**，例如：
   `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
   点击复制按钮保存好（Key 只代表你的调用配额，不要发给别人）。
8. 回到软件，在右栏 **TRON API Key** 输入框粘贴该 Key（点「显示」可核对是否粘对），然后点 **开始运行** 即可。
   - 输入框留空 = 使用软件内置的 9 个 Key 自动轮换
   - 支持**一次填多个 Key**，用英文逗号分隔，如 `key1,key2,key3`，软件会按请求自动轮换、遇到 429 立即换下一个 Key 重试
   - 填写的 Key 会自动保存到 exe 同目录 `tron_api_key.txt`，下次启动自动回填
   - 也可用环境变量：`set TRON_API_KEY=你的key`（多个用逗号分隔）

### 方法二：Tronscan 账号申请（备用）

1. 打开 **https://tronscan.org/** 并登录（支持钱包签名或邮箱）。
2. 进入个人中心 → **API Keys** → 创建新的 API Key，复制生成的 Key。
3. 同样粘贴到软件的 TRON API Key 输入框即可（请求头会带 `TRON-PRO-API-KEY`）。

### 使用小贴士

- 单个 Key 有每秒/每日配额，**多个 Key 轮换可叠加额度**；把 2~3 个 Key 用逗号分隔填入即可
- 刚申请完 Key 若仍偶发 429，通常是被短时限流（暂停十几秒），稍等即可恢复
- 若勾选 TRON 模式，整体速度会受 TRON 配额约束（默认节流约 8 次/秒，5 个任务每批 100 个地址请求约需 12 秒查完）；只跑 EVM 6 链可达到约 110 次/秒
- 如需调整 TRON 节流：环境变量 `ONCHAIN_TRON_INTERVAL_MS`（默认 120，毫秒，越小越快，Key 多可调小）、`ONCHAIN_TRON_CONCURRENCY`（默认 4）

---

## 六、命令行模式

```bat
TPWalletCollisionRust.exe                               :: 启动图形界面（默认 1 线程）
TPWalletCollisionRust.exe --cli -w 5 --duration 60     :: 命令行跑 60 秒，5 并发
TPWalletCollisionRust.exe --cli -w 1 --max-runs 1000   :: 累计尝试 1000 次后停止
TPWalletCollisionRust.exe --check "助记词"              :: 仅派生并查询这一条助记词
```

| 参数 | 说明 |
|---|---|
| `--cli` | 命令行模式 |
| `-w, --windows N` | 并发任务数 1~20（默认 1） |
| `--out DIR` | 输出目录（默认 exe 同目录 `output`） |
| `--duration SEC` | 运行指定秒数后停止 |
| `--max-runs N` | 累计尝试 N 次后停止 |
| `--verbose` | 输出每条未命中的查询结果明细 |
| `--check "助记词"` | 查询单条助记词并打印各链地址与余额（会做 BIP39 校验和提示） |
| `-h, --help` | 帮助 |

---

## 七、环境变量

| 变量 | 说明 |
|---|---|
| `ONCHAIN_CHAINS` | 命令行要查询的链，逗号分隔；默认 `ETH,BSC,ARB,OP,BASE,AVAX`（POL/TRON/BTC/SOL/LTC 需显式加入）。界面为单选双模式，不走该变量 |
| `ONCHAIN_BATCH` | 每批助记词数 1~50，默认 **20** |
| `TRON_API_KEY` | TronGrid API Key，可多个用逗号分隔轮换；未设置时使用内置 9 个 Key |
| `ONCHAIN_TRON_INTERVAL_MS` | TRON 全局请求间隔（毫秒），默认 `120`（约 8 次/秒） |
| `ONCHAIN_TRON_CONCURRENCY` | TRON 全局并发上限，默认 `4` |
| `ONCHAIN_RPC_<KEY>` | 给某条链追加自定义 RPC URL（可带 API Key，多个逗号分隔，排在默认端点前）；KEY=`ETH/BSC/POL/ARB/OP/BASE/AVAX/TRON/BTC/SOL/LTC`，例：`set ONCHAIN_RPC_BSC=https://bsc-mainnet.nodereal.io/v1/<key>` |
| `ONCHAIN_MC_ONLY` | 设为 `1` 时 EVM 只用 Multicall3、禁用 RPC 回退（调试） |
| `ONCHAIN_DEBUG_EVM_ADDR` | 调试：把 EVM 查询地址强制替换为该地址（验证 Multicall3 链路） |
| `ONCHAIN_FIXED_MNEMONIC` | 测试：让 worker 使用固定助记词（配合 `--cli --max-runs` 验证命中保存） |

---

## 八、常见问题（FAQ）

**Q1：为什么查出来的余额都是 0？**
先确认助记词是否完整且顺序正确。用 `--check "助记词"` 时若提示「BIP39 校验和不通过」，说明助记词抄错词或顺序不对，标准钱包无法导入，派生出的地址自然不是原钱包地址。注意不要把两条 12 词助记词拼成一条 24 词。

**Q2：为什么 TRON 老是超时 / 429？**
TRON 每地址需要 1 次 REST 请求，公共节点配额有限。请按第五节申请 TronGrid API Key 填入，或使用内置 9 Key 轮换；也可把 `ONCHAIN_TRON_INTERVAL_MS` 调大（如 200）降低请求频率。仅跑 EVM 6 链不涉及 TRON 限流。

**Q3：卡密激活后换电脑 / 重装还有效吗？**
激活记录保存在 exe 同目录 `activation.txt`，覆盖升级 exe 不影响；把该文件一起带走即可。删除该文件后需重新激活。

**Q4：5 线程卡密怎么免费拿？**
加入 TG 频道 https://t.me/eth18188 ，频道内免费获取卡密；卡密激活后可永久使用。

**Q5：界面上的文字变成方框（□）？**
内嵌中文字体是子集，修改界面文案后需运行 `python tools/make_font.py` 重新生成 `assets/font.ttf` 再编译。

**Q6：速度能调吗？**
EVM 模式默认 batch 20、5 线程约 110 次/秒（实测 6 链 w5 15 秒约 2600~2800 次）；可通过 `ONCHAIN_BATCH` 调大（30/50 更快）或调整线程数。线程 5/10/20 需卡密激活。

**Q7：软件报毒 / 打不开？**
单文件 exe 无签名，部分杀毒软件可能误报，添加信任即可；确认从可信渠道获取 exe。

---

## 九、注意事项

- 请仅在合法授权范围内使用本软件，妥善保管助记词、私钥与 API Key，不要上传到第三方网站
- 公共 RPC 为第三方服务，可能出现限流、延迟或维护，属正常现象
- 软件不保存你生成的助记词（仅命中时写入本地 `success` 目录），请自行保管好命中文件
