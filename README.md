# NASflow · NAS 触控状态屏

把一块微雪 ESP32-S3-Touch-LCD-5B 放在桌上，左右滑动就能看 NAS 的负载、磁盘温度、网络流量和容器状态。NAS 上的 Agent 负责采集，屏幕通过 Wi-Fi 获取数据。改 NAS 地址和刷新间隔用浏览器就行，不需要重新烧录。

**先分清两个地址**：NAS 的 `8088` 端口提供数据接口；开发板的 `80` 端口打开配置页。两者都只应在可信内网中使用。

NASflow displays NAS metrics on a Waveshare ESP32-S3-Touch-LCD-5B. A Docker agent serves metrics on the NAS; the ESP32 hosts its own settings page. See [Quick Start](#setup) for both devices.

> **部署前请确认权限**：[示例 Compose](agent/docker-compose.example.yml) 使用特权容器、宿主机网络和 PID 命名空间，并挂载 Docker socket。采集逻辑以读取为目的，但容器权限不止于读取。`:ro` 不能限制 Docker API 的可用操作。示例默认监听所有网卡且未配置令牌，请限制访问来源，不要转发到公网。

## Target Hardware / 目标硬件

| Item | Value |
| --- | --- |
| Board / 开发板 | Waveshare ESP32-S3-Touch-LCD-5B |
| MCU / 主控 | ESP32-S3-WROOM-1-N16R8 |
| Flash | 16 MB |
| PSRAM | 8 MB |
| Screen / 屏幕 | 5 inch capacitive touch, 1024 x 600 |
| LCD | 16-bit RGB |
| Touch / 触控 | GT911 over I2C |
| Flash port / 烧录端口 | COM6（示例，请换成实际串口） |

References / 参考资料：

- [Waveshare ESP32-S3-Touch-LCD-5](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5)
- [Waveshare ESP-IDF tutorial](https://docs.waveshare.com/ESP32-ESP-IDF-Tutorials/ESP-IDF-Installation)

## System Shape / 系统组成

```text
ESP32-S3-Touch-LCD-5B
  ESP-IDF v6.0.1 + LVGL v8.4
  Wi-Fi station
  HTTP polling (configurable 1-60 second interval)
  Left/right swipe page navigation (7 pages)
  Header page dots for visual page position
  Header power capsule for battery %, charge state, and USB/battery source when optional sense lines are wired
  Embedded single full-resolution background (1024×534 RGB565 from image/1.png)
  ESP Web backend on port 80 for host/domain, port, token, and polling interval
  Colorful hand-drawn desktop ornament dashboard

NAS Docker Agent
  FastAPI service
  Read-only host metrics collectors via nsenter
  Host network and PID namespace, privileged container, Docker socket bind mount
  SMART / NVMe / mdraid / Docker socket adapters
  GET /api/v1/health
  GET /api/v1/status
```

## UI Pages / 界面分页（7 页）

| Page | 中文 | English |
| --- | --- | --- |
| 总览 | NAS 身份、CPU/内存、存储环形图、网络/温度/应用摘要 | NAS identity, CPU/memory, storage ring, network/temp/apps summary |
| 性能 | CPU 环形图 + 负载、内存详情 + Swap、健康标签 | CPU arc + load, memory details + swap, health chips |
| 存储 | 所有存储池合计总容量/已用/剩余、单池健康摘要 | combined total/used/free capacity across all pools, per-pool health summary |
| 硬盘 | HDD/SSD 与 M.2/NVMe 卡片：温度、容量、坏块、通电时间、磨损 | HDD/SSD and M.2/NVMe cards: temperature, capacity, bad sectors, power-on hours, wear |
| 网络 | 上传下载、已接入网口数量、每个网口 IP/速率/错误/丢包 | upload/download, connected NIC count, per-interface IP/speed/errors/drops |
| 服务 | Docker 总览 + 容器列表 | Docker summary + container list |
| 后台 | ESP Web 后台地址、当前 NAS 目标、连接状态 | ESP Web backend URL, current NAS target, connection state |

## Directory Guide / 目录说明

| Path | 中文 | English |
| --- | --- | --- |
| `agent/` | NAS 端 Docker Agent | NAS-side Docker Agent |
| `firmware/` | ESP-IDF + LVGL 固件 | ESP-IDF + LVGL firmware |
| `docs/ARCHITECTURE.md` | 系统架构 | System architecture |
| `docs/API_CONTRACT.md` | 双端 API 契约 | API contract shared by both sides |
| `docs/HARDWARE_FIRMWARE_DEV.md` | 硬件端开发文档 | Firmware development guide |
| `docs/NAS_DOCKER_AGENT_DEV.md` | Docker 端开发文档 | Docker Agent development guide |
| `docs/ZSPACE_TARGET_NOTES.md` | 极空间实机只读探测记录 | Read-only ZSpace target notes |

<a id="setup"></a>
## 快速开始 / Quick Start

### 1. 在 NAS 上启动 Agent

在装有 Docker Compose 的 NAS 上，从仓库根目录执行：

```sh
docker compose -f agent/docker-compose.example.yml up -d
docker compose -f agent/docker-compose.example.yml ps
```

在同一局域网打开 `http://NAS的IP:8088/api/v1/health`。能收到健康检查响应后，再看 `/api/v1/status` 是否返回状态数据。若无法访问，先检查 NAS 防火墙和端口占用。

### 2. 给开发板烧录固件

在安装并激活 ESP-IDF 的电脑上，从仓库根目录进入固件目录。参考环境为 ESP-IDF v6.0.1 和 LVGL v8.4。下面的 `COM6` 只是示例。

```sh
cd firmware
idf.py menuconfig
```

填好 Wi-Fi 名称和密码，保存退出，再执行：

```sh
idf.py -p COM6 build flash
```

### 3. 让屏幕连接 NAS

在屏幕「后台」页找到开发板的 IP，用浏览器打开 `http://开发板的IP/`。填入 NAS 主机名或 IP、端口（默认 `8088`）和轮询间隔（1–60 秒）。Agent 若启用了令牌，两端要保持一致。点击「测试连接」，确认开发板本身能访问健康检查接口，再左右滑动查看数据。

**English:** Review the privileged Compose configuration before starting the agent. It uses host networking, host PID access and a Docker socket mount. Keep both endpoints on a trusted LAN. Run the commands above on the NAS and your ESP-IDF workstation respectively. Set Wi-Fi credentials in menuconfig and replace COM6 with the actual port. Open the ESP address shown on the Backend page, enter the NAS address, port and optional token, then test the connection.

## Power Telemetry / 电源检测

中文：右上角已经加入电源状态胶囊，可显示电量百分比、充电状态和当前供电来源。Waveshare ESP32-S3-Touch-LCD-5B 默认原理图没有把 VBAT、CHG/DONE、VBUS 检测信号接到 ESP32-S3 的 ADC/GPIO，因此未加硬件采样线时会显示“电量 -- 未知”，不会伪造数值。若后续把 VBAT 分压、CHG、DONE 或 VBUS 检测线接到空闲 GPIO，可在 `idf.py menuconfig > NASflow > Power telemetry` 填入引脚和分压比例启用真实读取。

English: A power capsule has been added to the top-right header to show battery percentage, charge state, and USB/battery power source. The default Waveshare ESP32-S3-Touch-LCD-5B schematic does not route VBAT, CHG/DONE, or VBUS sense signals to ESP32-S3 ADC/GPIO pins, so without extra sense wiring it shows `电量 -- 未知` instead of fabricating values. If VBAT divider, CHG, DONE, or VBUS detect lines are later wired to spare GPIOs, configure them in `idf.py menuconfig > NASflow > Power telemetry` to enable real readings.

## 📄 许可证 / License

本项目采用 [AGPL-3.0](LICENSE) 开源协议。

---

## Support | 支持

如果这个项目对你有帮助，欢迎赞赏支持！

<p align="center">
  <img src=".github/赞赏码.png" width="200" alt="赞赏码">
  <br>
  <sub>赞赏码</sub>
</p>
