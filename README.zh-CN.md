# BirdNET-Go

[English](README.md) | **简体中文**

<p align="center">
  <img src="doc/BirdNET-Go-logo.webp" alt="BirdNET-Go" />
</p>

**全天候自托管 AI 声音监测工具，可识别鸟类、蝙蝠及其他野生动物。**

BirdNET-Go 持续监听本地麦克风或网络音频流，使用 BirdNET、Google Perch 和蝙蝠识别模型在本地识别物种，并通过网页仪表板展示识别记录、声谱图和录音。可运行于树莓派、迷你电脑或家庭服务器。

本文对应本仓库的英文 README。软件功能及版本信息随上游更新，完整英文说明见 [README.md](README.md)。

## 基于 BirdNET 模型

BirdNET-Go 是独立项目。所使用的 [BirdNET 模型](https://birdnet.cornell.edu/)由康奈尔大学鸟类学实验室 K. Lisa Yang 保护生物声学中心与德国开姆尼茨工业大学合作的 [BirdNET 团队](https://github.com/birdnet-team)开发。

## 主要特点

- **内置模型库**。通过网页界面浏览和安装鸟类、蝙蝠及其他野生动物的声音分类模型。
- **多模型、多音源**。并行分析本地声卡与 RTSP 音频流，查看每个模型的识别分数，并可要求多个模型一致确认。
- **识别复核与录音处理**。在同一页面纠正物种、查看其他候选结果，使用快捷键和内置降噪功能。
- **录音与实时声谱图**。保存声音片段、生成声谱图，查看浏览器中的实时声谱图和识别热力图。
- **通知与智能家居集成**。支持 Discord、Slack、Telegram、ntfy、Pushover、Gotify、Matrix、Webhook、浏览器推送、MQTT、Shell 脚本和 BirdWeather。
- **适合全天候运行**。支持 PWA 安装、40 多种语言的物种名称、首次配置向导、OIDC/SSO、持久浏览器会话、系统诊断和数据库诊断。Sentry 遥测需主动启用。

## 快速安装

### Debian、Ubuntu 与 Raspberry Pi OS

下载并运行官方安装脚本。

```bash
curl -fsSL https://github.com/tphakala/birdnet-go/raw/main/install.sh -o install.sh
bash ./install.sh
```

更新现有安装时再次执行上述命令。脚本会检测安装方式，并提供更新、回退和重新配置选项，保留配置与数据。

### Docker、Portainer 与 Unraid

提供 `linux/amd64` 和 `linux/arm64` 镜像，推荐使用主机网络模式。参见[安装指南](https://github.com/tphakala/birdnet-go/wiki/installation)、[Docker Compose 指南](https://github.com/tphakala/birdnet-go/wiki/docker_compose_guide)及 [Unraid 说明](Unraid/README.md)。

Compose 配置可参考 `Docker/docker-compose.host.yml`。Unraid 主机网络模板尚未在真实 Unraid 环境验证，桥接模式仍受支持。

### Linux、Windows 与 macOS 预编译版本

官方发布页提供各平台的独立压缩包。Windows 解压后应将随附 DLL 与可执行文件放在同一目录。详细步骤见压缩包中的 README。 [下载官方版本](https://github.com/tphakala/birdnet-go/releases)

部署前可查看[硬件建议](https://github.com/tphakala/birdnet-go/wiki/hardware)。需要在局域网之外访问时，请按[安全指南](https://github.com/tphakala/birdnet-go/wiki/security)配置访问控制。

## 网页仪表板

<img src="doc/BirdNET-Go-dashboard.webp" alt="BirdNET-Go 网页仪表板" />

## 功能

### 声音识别

- BirdNET v2.4 默认内置，支持 6,500 多种鸟类。
- BirdNET+ v3.0 覆盖 11,709 个物种和 16 种非动物声音，提供全球模型及 44 个区域模型。
- Google Perch v2 覆盖鸟类、昆虫、两栖类和哺乳类等 14,795 个物种，并通过分类学数据解析名称。
- BattyBirdNET 提供 11 个区域蝙蝠模型。
- BSG-BAT 为实验性欧洲蝙蝠分类器，覆盖 21 个物种，需要至少 192 kHz 的采集采样率，推荐 384 kHz。
- BirdNET Geomodel v3.0 支持地理范围筛选，覆盖 12,012 个物种。
- 支持跨模型识别汇总，可通过配置文件中的 `realtime.modelconsensus` 要求多个模型一致确认。
- 支持自定义分类器和标签集。
- 可配置多次确认、逐物种动态阈值、地理范围筛选、语音隐私筛选、犬吠筛选和超声蝙蝠后处理。多次确认默认在 12 秒候选窗口内检查重复命中。
- 支持逐模型、逐音源的置信度阈值。

具体设置见[多次确认说明](https://github.com/tphakala/birdnet-go/wiki/BirdNET-Go-Guide#deep-detection)。

### 音频输入

- 本地声卡与 RTSP/RTSPS 音频流，可同时运行多个音源并独立分配模型。
- 最高支持 384 kHz 采样率，用于超声蝙蝠识别。
- 支持均衡器、保存或播放时降噪、站点播放默认值、逐音源静默时段、日照时段筛选和延长录音模式。

### 界面

- Svelte 5 与 TypeScript 单页应用，可安装为 PWA。
- 识别详情页集中显示各模型结果、置信度、24 小时活动与天气、候选物种和纠正操作。
- 首次运行配置向导、实时声谱图、自定义仪表板布局及配色。
- 提供“正在识别”卡片和可选的浏览器终端。
- 英文 README 列出的上游界面语言包括英语、德语、法语、西班牙语、葡萄牙语、荷兰语、波兰语、意大利语、捷克语、斯洛伐克语、匈牙利语、芬兰语、瑞典语、丹麦语、挪威语（博克马尔语）和拉脱维亚语。
- 物种名称支持 40 多种语言。

### 通知与集成

支持带条件和时间安排的通知规则、[shoutrrr](https://github.com/nicholas-fedor/shoutrrr) 多目标通知、自定义模板 Webhook、Shell 脚本、浏览器推送、MQTT 与 Home Assistant 自动发现、BirdWeather API，以及 Prometheus 指标。可向 OBS 展示实时声谱图和日志。

### 存储与数据

默认使用 SQLite，也支持项目指定的 MySQL/MariaDB 长期支持版本。支持自动备份及进度显示、录音导出和声谱图生成。

普通压缩录音推荐 AAC 或 Opus，超声蝙蝠录音可使用无损 FLAC/WAV。支持 MP3，但上游不推荐。内置 eBird/Clements 分类数据，覆盖 2,374 个属、254 个科和 11,145 个物种，可快速离线查询。 [音频格式说明](https://github.com/tphakala/birdnet-go/wiki/audio-formats)

### 运维

- 系统健康页面检查音频处理、模型推理、网络与数据存储。
- Database Doctor 提供数据库诊断和表结构修复。
- 帮助与支持页面提供问题报告向导及支持报告导出。
- TLS 证书管理支持事务式写入、备份与恢复。

### 平台

支持 Linux、Windows 和 macOS。BirdNET v2.4 模型内嵌于程序中。

BirdNET+ v3.0、Perch v2、BattyBirdNET、BSG-BAT 和 Geomodel v3.0 使用 ONNX Runtime 1.31 或更新版本，官方发布包与 Docker 镜像附带 1.32.0。Linux 和 Windows 支持 Intel CPU/GPU 的 OpenVINO 加速。Docker 支持 amd64 与 arm64，树莓派 4 或同等 64 位设备也可运行。 [ONNX Runtime 安装说明](https://github.com/tphakala/birdnet-go/wiki/ONNX-Runtime-Installation)

## 文档

- [常见问题](https://github.com/tphakala/birdnet-go/wiki/FAQ)
- [用户指南](https://github.com/tphakala/birdnet-go/wiki/BirdNET-Go-Guide)
- [安装](https://github.com/tphakala/birdnet-go/wiki/installation)
- [模型与分类器](https://github.com/tphakala/birdnet-go/wiki/models)
- [硬件建议](https://github.com/tphakala/birdnet-go/wiki/hardware)
- [识别处理流程](https://github.com/tphakala/birdnet-go/wiki/detection-pipeline)
- [Database Doctor](https://github.com/tphakala/birdnet-go/wiki/Database-Doctor)
- [训练自定义分类器](https://github.com/tphakala/birdnet-go/wiki/Training-a-Custom-Classifier)
- [Cloudflare Tunnel](https://github.com/tphakala/birdnet-go/wiki/cloudflare_tunnel_guide)
- [安全](https://github.com/tphakala/birdnet-go/wiki/security)
- [遥测与隐私](https://github.com/tphakala/birdnet-go/wiki/telemetry-privacy)
- [RTSP 故障排查](https://github.com/tphakala/birdnet-go/wiki/rtsp-troubleshooting)

## 开发环境

完整要求见 [CONTRIBUTING.md](CONTRIBUTING.md)。

```bash
git clone https://github.com/tphakala/birdnet-go.git
cd birdnet-go

# 按 Task 官方文档安装 Task 后，初始化开发环境。
task setup-dev
task
task dev_server
```

`task setup-dev` 安装 Go 1.27、Node LTS、构建工具、代码检查工具及 Playwright。`task` 构建项目，`task dev_server` 启动热重载开发服务，也可使用 `air realtime`。

## 社区与相关项目

欢迎加入 [Discord 社区](https://discord.gg/gcSCFGUtsd)。

相关项目包括 BirdNET-Analyzer、BirdNET-Go Classifiers、BattyBirdNET-Analyzer、BSG-BAT，离线分析工具 birda 与 birda-gui、远程麦克风、MCP 查询工具，以及 Home Assistant 集成、电子墨水屏、Cockpit、Kubernetes、ESP32 麦克风和移动端伴侣应用。完整项目名称、介绍和链接见[英文 README 的相关项目列表](README.md#related-projects)。

## 参与贡献

欢迎贡献代码、翻译和问题反馈。开发流程、质量要求、隐私及许可要求见 [CONTRIBUTING.md](CONTRIBUTING.md)。

新增功能请先按贡献指南与维护者讨论范围。贡献需遵守隐私保护设计原则、自动化质量检查和项目许可要求。

## 数据来源

BirdNET-Go 内嵌的分类学数据来自 eBird/Clements Checklist。

- 数据源为 [eBird API v2](https://api.ebird.org/v2/ref/taxonomy/ebird)。
- 版权所有者为康奈尔大学鸟类学实验室。
- 按 eBird API 使用条款用于非商业用途。
- 分类数据由 [eBird.org](https://ebird.org) 提供。
- 覆盖 2,374 个属、254 个科和 11,145 个物种。

更多信息见 [eBird 分类学说明](https://ebird.org/science/use-ebird-data/the-ebird-taxonomy)。

## 许可

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International，中文通常称“知识共享署名—非商业性使用—相同方式共享 4.0 国际许可”。具体条款以仓库 [LICENSE](LICENSE) 及贡献指南为准。

## 作者与致谢

项目由 Tomi P. Hakala 创建和维护，社区贡献者名单见 [GitHub Contributors](https://github.com/tphakala/birdnet-go/graphs/contributors)。

BirdNET 模型由康奈尔大学鸟类学实验室 K. Lisa Yang 保护生物声学中心与开姆尼茨工业大学合作开发，相关作者包括 Stefan Kahl、Connor Wood、Maximilian Eibl 和 Holger Klinck。

BattyBirdNET 蝙蝠分类模型由 Richard D. Zinck 开发。BSG-BAT 欧洲蝙蝠分类器的作者包括 Katarina Meramo、Panu Somervuo、Meeri Rannisto、Patrik Lauha、Adrià López-Baucells、Fabrizio Gili、Tomas Roslin、Thomas M. Lilley 和 Otso Ovaskainen。 [相关论文](https://doi.org/10.1111/2041-210x.70220)

Google Perch v2 的 ONNX 转换由 [Justin Chuby](https://huggingface.co/justinchuby/BirdNET-onnx) 完成。BirdNET 标签翻译由 Patrick Levin 为 Patrick McGuire 的 BirdNET-Pi 项目提供。
