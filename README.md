# R1 STUDIO AGENT

> **一个能真正动手、每一步都可核对的本地桌面智能体**
> 面向制造业车间场景：推理留在厂内、过程摊开给人看、故障自己修。

| 项目 | 说明 |
|---|---|
| 版本 | v1.2.0（已通过 6 项端到端验收） |
| 形态 | Windows 桌面客户端（安装版 / 免安装单文件）+ 完整前后端源码 |
| 算力 | 本地 DGX（NVIDIA GB10）+ Ollama，不经过任何第三方云端 |
| 模型 | 文本 `qwen3-coder:30b`；视觉 `qwen3-vl:30b-a3b-instruct`（MoE，激活 3B） |
| 通信 | 局域网直连 / Tailscale 自动探路，换网络不改 IP |
| 许可证 | MIT |

---

## 一、产品是什么

R1 STUDIO AGENT 不是一个聊天窗口，而是一个**能调用真实工具、把执行轨迹完整摊开、出错能自己换线修复**的桌面 Agent。

它解决制造业把大模型用进车间的三个真实卡点：

| 痛点 | 本项目的解法 |
|---|---|
| 工艺视频、图纸、标注不能上公有云 | **全本地推理**：文本与视觉模型全部跑在自有 DGX 的 Ollama 上，数据不出内网 |
| 服务半夜挂了、第二天开班才发现 | **五链路自动选路 + 四道闸看门狗 + 故障自愈**，断线自动换线，绝不静默卡死 |
| 智能体只会说不会做、结论无法下产线 | **ReAct 真实工具调用**：读写文件、检索、执行 Python/命令，每一步 Thought / Action / Observation 可展开核对 |

### 界面与执行轨迹

![产品界面](assets/screenshots/studio_ui.png)

![ReAct 执行轨迹](assets/screenshots/evo_trace.png)

---

## 二、六大创新点

1. **推理全留厂内** — 自有 DGX + Ollama，零公有云依赖，数据不出内网。
2. **过程可解释、结论可核对** — 真实工具调用 + 完整轨迹记录，答案由工具算出，用户可以自己数一遍（如 `1~1000 质数之和 = 76127`，可复跑核对）。
3. **双层并行执行** — 会话级并行（任务表 + 并发槽取代全局锁）+ 工具级并行（一轮内只读工具 4 路线程池并发，有副作用严格串行）；3 会话实测 **22s → 7.4s**。
4. **五链路自动选路 + 无数据看门狗** — 每池 5–9 条候选并行探测，内网网关 20ms 命中；发请求前硬探 3s、首字节 180s、出字后 75s 无数据自动换线重试。
5. **生产边界隔离 + 故障自愈** — 破坏性命令代码层硬拦；视觉任务按负载分流到空闲机，绝不压生产机；服务异常时生成候选方案逐个验证打分，失败即回滚全程留痕。
6. **MoE 稀疏激活选型** — `qwen3-vl:30b-a3b` 仅激活 3B，识别质量与 33.4B 稠密模型一致，热机端到端 **4.2s**（稠密 32b 为 54.3s）。

---

## 三、实测性能（全部来自真实运行记录，可复核）

### 3.1 六项端到端验收 — 全部 PASS

验收对象：**安装后的 exe**（不是源码直接跑），详见 [`docs/验收记录.md`](docs/验收记录.md)

| # | 项 | 实测值 | 判定 |
|---|---|---|---|
| 1 | 视觉看图（冷启动） | 23.6s，落点 `spark4.<你的tailnet>.ts.net` | PASS |
| 2 | 视觉看图（热机） | **4.2s** | PASS |
| 3 | 纯文本问答 | 2.5s → **0.2s**（热） | PASS |
| 4 | Agent 工具调用 | 7.4s，真实列出 `E:` 顶层目录 | PASS |
| 5 | 三会话并发 | 单条 0.3 / 0.5 / 1.2s，**墙钟 1.2s** | PASS |
| 6 | 屏蔽局域网后自动换线 | **2.0s** 落到 Tailscale，正常回答 | PASS |

### 3.2 双层并行实测（2026-12-01，qwen3-coder:30b）

```
3 会话同时发问：running = [cc-a, cc-b, cc-c]
  cc-a 7338ms · cc-b 7411ms · cc-c 7259ms
总墙钟 7413ms —— 串行应约 22s
```

![双层并行加速](assets/charts/01_双层并行加速.png)

![三会话并发墙钟](assets/charts/02_三会话并发墙钟.png)

### 3.3 VLM 选型对照（同一张图、同一条链路）

| 模型 | 激活参数 | 总耗时 | 结论 |
|---|---|---|---|
| `qwen3-vl:32b` 稠密 | 33.4B | 54.3s | 太慢，弃用 |
| `qwen3-vl:30b-a3b` 冷启动 | 3B | 13.0s | 采用 |
| `qwen3-vl:30b-a3b` 热机稳态 | 3B | **4.2s** | 采用 |

![VLM 选型对照](assets/charts/03_VLM选型对照.png)

![MoE 稀疏激活对比](assets/charts/09_MoE稀疏激活对比.png)

### 3.4 五链路自动选路

| 链路 | 实测延迟 | 结果 |
|---|---|---|
| 内网网关（默认） | **20ms** | 命中 |
| 直连 Ollama（备用） | 20ms | 备用 |
| Tailscale 中继 | 2511ms | 超时自动跳过 |
| 公网机房 | 222ms | FAIL 自动跳过 |
| 公网 Funnel | – | DNS 解析卡住 |

![五链路选路](assets/charts/04_五链路选路延迟.png)

![选路原始记录](assets/screenshots/routes.png)

### 3.5 资源分流：不压生产机

| | spark-a8d2（生产） | spark-d69d（空闲新机） |
|---|---|---|
| GPU 利用率 | 34% | **1%** |
| 内存已用 | 83 / 121 GB | 17 / 121 GB |
| 生产容器 | **26 个** | 1 个 |

文本 / 工具调用 → 生产机（1ms 直连）；图片 / 视觉提问 → 空闲机（显存随便吃）。

![生产机空闲机分流](assets/charts/06_生产机空闲机分流.png)

![验收六项](assets/charts/07_验收6项全PASS.png) ![四道闸看门狗](assets/charts/08_四道闸看门狗.png) ![六维能力雷达](assets/charts/10_六维能力雷达.png)

> 全部 10 张性能图位于 [`assets/charts/`](assets/charts/)，更多原始证据图位于 [`assets/screenshots/`](assets/screenshots/)。

---

## 四、快速上手（部署教程）

### 路径 A：直接用（最快，30 秒）

1. 前往 [Releases v1.2.0](https://github.com/lemonbaby2/R1-Studio-Agent/releases/tag/v1.2.0) 下载：
   - `DGX-R1-Agent-Studio-Setup-v1.2.0.exe`（安装版，带卸载项，一路下一步）
   - `R1-Portable.exe`（免安装单文件，绿色运行）
   - `R1-Demo-2min.mp4`（2 分钟产品展示视频，含字幕与国语旁白）
2. 前置条件：内网已有一台跑 Ollama 的 DGX，并拉取模型：
   ```bash
   ollama pull qwen3-coder:30b
   ollama pull qwen3-vl:30b-a3b-instruct
   ```
3. 打开软件即可对话；异地使用时电脑上保持 Tailscale 登录，程序自动探路，不需改任何 IP。
4. 验收方式：
   ```bash
   curl --noproxy "*" http://127.0.0.1:18600/api/health
   # 期望 {"ok": true, "version": "1.2.0"}
   ```

### 路径 B：从源码运行（二次开发）

```bash
git clone <本仓库地址>
cd R1-Studio-Agent
pip install -r requirements.txt      # 只需 pywebview==6.2.1
python main.py                       # 自动起本地 HTTP 服务 + 原生窗口
```

修改 `server/` 或 `web/` 下的文件，重启程序即生效（前端零框架、零 CDN，纯 HTML/CSS/JS，断网也能渲染）。

#### 环境变量配置（可选）

所有链路地址与鉴权 Token 均从环境变量读取，源码不含任何内网地址或密钥。默认值 `DGX_LAN_IP=127.0.0.1` 可直接连本机 Ollama；生产环境按需设置：

```bash
export DGX_GW_TOKEN="<你的网关Token>"
export DGX_LAN_IP="192.168.x.x"          # 生产机局域网 IP
export DGX_TS_HOST="spark-a8d2.<你的tailnet>.ts.net"
export DGX_TS_IP="<生产机Tailscale IP>"
export DGX2_TS_HOST="spark4.<你的tailnet>.ts.net"   # 空闲机，专跑 VLM
export DGX2_IP="<空闲机IP>"
```

Windows PowerShell 用 `$env:DGX_LAN_IP="192.168.x.x"`，或写入系统环境变量后重启程序。

### 路径 C：重新打包成 exe

```bash
pip install pyinstaller==6.22.3
python -m PyInstaller DGX-R1-Agent-Studio.spec --noconfirm --clean
```

完整步骤、版本号需同步的三处位置、常见坑见 [`docs/构建说明.md`](docs/构建说明.md)；Tailscale 全设备接入与 VLM 部署细节见 [`docs/交付_Tailscale设备与VLM部署_v1.2.0.md`](docs/交付_Tailscale设备与VLM部署_v1.2.0.md)；详细操作见 [`docs/使用说明.txt`](docs/使用说明.txt)。

---

## 五、目录结构

```
R1-Studio-Agent/
├── README.md                  # 本文档：产品说明 + 性能证据 + 部署教程
├── main.py                    # 程序入口：本地 HTTP 服务 + pywebview 窗口
├── installer.py               # 安装程序构建脚本
├── DGX-R1-Agent-Studio.spec   # PyInstaller 打包配置
├── server/                    # 后端完整源码
│   ├── app.py                 # HTTP API / SSE / 选路与看门狗
│   ├── agent.py               # ReAct 循环 / 工具级并行
│   ├── llm.py                 # 多链路探测 / 流式推理
│   └── tools.py               # 文件、检索、Python/命令执行工具
├── web/                       # 前端完整源码（零框架、零 CDN）
│   ├── index.html  app.css  app.js  seed_sessions.json
├── docs/                      # 部署教程、架构设计、验收记录、依赖清单
├── assets/charts/             # 10 张 seaborn 性能可视化图
├── assets/screenshots/        # 真实界面与实测证据截图
└── (Releases v1.2.0)          # 安装版 exe / 免安装版 exe / 2 分钟演示视频
```

## 六、复跑测试

```bash
python docs/_e2e_vlm.py        # 视觉 / 断 LAN 换线 / 线路接口三维度
python docs/vlm_probe.py       # 单模型看图连通性
python docs/_vlm_compare.py    # 多节点多模型速度对照
```

> 测试脚本位于 `_pack/4_测试与验收/`，需要可访问的 Ollama 服务；验收记录见 [`docs/验收记录.md`](docs/验收记录.md)。

---

## 七、诚实说明（已知边界）

- 算力依赖自有 DGX（GB10）与 Ollama 服务；本仓库提供完整客户端与服务端源码，**不含模型权重文件**（需按上述命令 `ollama pull`）。
- 并发上限当前固定 4 槽；DGX 端 Ollama 单模型实际为排队进推理，本地并发主要解决"界面被占住"，真并发推理需 DGX 端多副本部署。
- 会话数据存于本机 `sessions.json`，暂无多端同步；浏览器刷新后运行中的 SSE 流会断，后续可加断点续看。
- Tailscale 设备台账中部分节点账号仍为占位符、处于离线状态，不影响主链路（生产机 + 空闲机）运行。

---

**作者**：李梓鹏（lzp） · **联系**：用于 AI Ping 共创社区 Agent 发布与算力金审核
