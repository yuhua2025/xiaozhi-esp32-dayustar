# 时光盒固件发布仓库（TimeBox Firmware）

> 本分支（`firmware`）**仅用于发布已编译好的零售固件、出厂烧录文件、在线升级清单与说明文档**，不包含源代码。
>
> 适用硬件：「时光盒」ESP32-S3 多功能一体机（小智硬件架构定制版，16MB Flash + 8MB OPI PSRAM，ST7789 240×240 彩屏）。

---

## 1. 当前发布版本

| 项目 | 版本与信息 |
| :--- | :--- |
| 固件版本号 | **`1.0.2`**（设备内显示为 `1.0.2-low` 或 `1.0.2-high`） |
| 发布日期 | 2027-01-01 |
| 在线升级主清单（v1.0.2 起内置默认） | `https://timebox-ota.515166.xyz/version.json`（自定义域名 / GitHub Pages） |
| 在线升级备用清单（v1.0.2 起自动兜底） | `https://github.com/yuhua2025/xiaozhi-esp32-dayustar/releases/latest/download/version.json`（GitHub Release 通道） |

## 2. 板型区分（刷机前必读，非常重要！）

本硬件存在 **两种自动关机电路极性相反** 的板子，固件已分别编译，**绝对禁止混刷**：

| 板型 | 自动关机引脚 GPIO21 触发条件 | 平时保持电平 | 设备内版本显示 | 应用固件文件 |
| :--- | :--- | :--- | :--- | :--- |
| **低电平关机板** | 低电平持续 ≥ 3 秒断电 | **高电平（1）** | `1.0.2-low`（`board=low21`） | `firmware/timebox_1.0.2-low21.bin` |
| **高电平关机板** | 高电平持续 ≥ 3 秒断电 | **低电平（0）** | `1.0.2-high`（`board=high21`） | `firmware/timebox_1.0.2-high21.bin` |

- **后果警告**：如果把 `high21` 固件刷进低电平关机板（或反之），开机后 GPIO21 初始电平会与供电保持要求相反，导致机器启动即断电无法运行。
- **在线 OTA 不会刷错**：在线升级清单 `version.json` 中按 `low21` 与 `high21` 分开存放固件地址和校验值，设备只读取自己板型对应的子项；若清单缺少本板型或校验值不全，会拒绝升级。

## 3. 分支目录说明

```text
firmware/                                   # OTA / 日常升级用的 App 应用固件（烧录到 0x10000）
  ├── timebox_1.0.2-low21.bin               # 低电平关机板应用固件（当前最新 1.0.2）
  ├── timebox_1.0.2-high21.bin              # 高电平关机板应用固件（当前最新 1.0.2）
  ├── timebox_1.0.1-low21.bin               # 历史 1.0.1 低电平关机板固件
  ├── timebox_1.0.1-high21.bin              # 历史 1.0.1 高电平关机板固件
  ├── timebox_1.0.0-low21.bin               # 历史 1.0.0 低电平关机板固件（备份归档）
  └── timebox_1.0.0-high21.bin              # 历史 1.0.0 高电平关机板固件（备份归档）
factory/                                    # 首次出厂 / 全新空白板整刷文件（日常升级勿动）
  ├── bootloader.bin                        # Bootloader（0x0）
  ├── partitions.bin                        # 分区表（0x8000）
  ├── boot_app0.bin                         # 初始 OTA 启动数据（0xe000）
  └── srmodels_nihaoxiaozhi.bin             # 「你好小智」本地唤醒模型分区镜像（0xC10000，仅首次刷机需要）
version.json                                # OTA 版本清单（设备在线检查更新的依据）
README.md                                   # 本说明文档
```

### 文件大小与 SHA256 校验

| 文件 | 大小（字节） | SHA256 |
| :--- | ---: | :--- |
| `firmware/timebox_1.0.2-low21.bin` | 5,438,256 | `8bb2d82ee7c8f347f082fca6c388edf352ab45d73ef7e1709b00d2e065de26a5` |
| `firmware/timebox_1.0.2-high21.bin` | 5,438,256 | `91bddccc7b761b5b386b89b3bb6246c11ab838a2425214624ea458f37bfb74f5` |
| `firmware/timebox_1.0.1-low21.bin`（历史） | 5,437,520 | `4ed49c278e76b19ceebe60ba2c23134c5c5edc0585e35fb5d5ef544024533427` |
| `firmware/timebox_1.0.1-high21.bin`（历史） | 5,437,504 | `f8d91dc9bd503a909e7255005fe4dc3ba8d7fbc4ba2dceebc32741eb116ff1c7` |
| `firmware/timebox_1.0.0-low21.bin`（历史） | 5,437,600 | `13bf130c961c00d196dd1424dde74b808edd5dc761e26db7d65d36d7d6c0b296` |
| `firmware/timebox_1.0.0-high21.bin`（历史） | 5,437,600 | `713940995dacf3756a79ca8075da2dc0caa7756976f69c6c48ed3bc5c0c124ae` |
| `factory/bootloader.bin` | 18,720 | `bc046d31a3f9afffe952e2add427e0dc94a16f9344b28a274706bdf5fd8b1036` |
| `factory/partitions.bin` | 3,072 | `6731888b421c3946dac16356659877021e0f46dbd1c55abafa17989eb7265387` |
| `factory/boot_app0.bin` | 8,192 | `f94c5d786a7a8fab06ac5d10e33bf37711a6697636dc037559ea19cc410a17f0` |
| `factory/srmodels_nihaoxiaozhi.bin` | 581,589 | `9a40d0cc875e37107e92e579c782d139e41e2c67c8cb7e8730b28f286e23b311` |

可在电脑端用 `shasum -a 256 <文件>`（macOS）或 `certutil -hashfile <文件> SHA256`（Windows）核对下载完整性。

## 4. 硬件引脚摘要

| 外设 | 引脚定义 |
| :--- | :--- |
| LCD（ST7789，SPI 80MHz） | MOSI=10, CLK=9, DC=8, RST=18, CS=14, BL=13 |
| 麦克风（I2S） | WS=4, SCK=5, DIN=6 |
| 扬声器（I2S） | DOUT=7, BCLK=15, LRCK=16 |
| TF 卡（SPI） | CS=46, MOSI=2, MISO=1, CLK=3 |
| 按键（按下接地） | BOOT=GPIO0, VOL+=GPIO40, VOL-=GPIO39 |
| 电池检测 | 电压 ADC=GPIO17（100k+100k 分压），充电状态检测=GPIO38（高电平充电中） |
| 自动关机控制 | GPIO21（RTC GPIO，按板型保持高或低电平，严禁外部误拉） |
| 板载状态指示灯 | GPIO48（WS2812 RGB） |

### 分区表布局（16MB Flash）

| 分区名 | 类型 | 起始地址 | 大小 | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| `nvs` | data | `0x9000` | `0x5000` | WiFi 配置、系统设置、小智凭据 |
| `otadata` | ota | `0xe000` | `0x2000` | A/B 启动分区选择标志 |
| `app0` (`ota_0`) | app | `0x10000` | `0x600000`（6MB） | 应用固件槽位 0 |
| `app1` (`ota_1`) | app | `0x610000` | `0x600000`（6MB） | 应用固件槽位 1（OTA 写入的另一槽） |
| `spiffs` | data | `0xC10000` | `0x3E0000` | **「你好小智」本地唤醒模型**（`srmodels`） |
| `coredump` | data | `0xFF0000` | `0x10000` | 异常崩溃信息 |

## 5. 刷机指南（esptool）

推荐使用乐鑫官方 `esptool`（可用 `pip install esptool` 安装，或使用 Arduino ESP32 工具链自带版本）。以下命令以 macOS 端口 `/dev/cu.usbmodem212301` 为例；Windows 替换为 `COMx`，Linux 替换为 `/dev/ttyACM0` 或 `/dev/ttyUSB0`。

### 场景 A：日常升级 App（保留 WiFi 配置与唤醒模型）

只刷对应板型的 `0x10000` 分区，**不擦 NVS（`0x9000`）、不碰 `spiffs`（`0xC10000`）**：

```bash
# 低电平关机板示例
esptool --chip esp32s3 --port /dev/cu.usbmodem212301 --baud 460800 write-flash \
  --flash-mode dio --flash-freq 80m --flash-size 16MB \
  0x10000 firmware/timebox_1.0.2-low21.bin
```

> 如果机器之前不在 `app0` 槽位（例如之前做过 OTA 落到了 `app1`），刷 `0x10000` 后如想强制从 `ota_0` 启动，需确保 `otadata` 指向 `ota_0`；一般情况下直接在机器上用「设置 → 版本更新」走在线 OTA 最省心。

### 场景 B：全新空白板 / 恢复出厂整刷

先刷 4 段系统分区（以下可合并为一条 `write-flash` 命令）：

```bash
# 以低电平关机板为例；高电平关机板请把最后一条路径换成 timebox_1.0.2-high21.bin
esptool --chip esp32s3 --port /dev/cu.usbmodem212301 --baud 460800 write-flash \
  --flash-mode dio --flash-freq 80m --flash-size 16MB \
  0x0     factory/bootloader.bin \
  0x8000  factory/partitions.bin \
  0xe000  factory/boot_app0.bin \
  0x10000 firmware/timebox_1.0.2-low21.bin
```

若该板 Flash 从未烧过唤醒模型（或 `spiffs` 被全擦过），还需单独写入唤醒模型：

```bash
esptool --chip esp32s3 --port /dev/cu.usbmodem212301 --baud 460800 write-flash \
  --flash-mode dio --flash-freq 80m --flash-size 16MB \
  0xC10000 factory/srmodels_nihaoxiaozhi.bin
```

**铁律提醒**：
1. **不要**日常刷 16MB 整包 `merged.bin`（会覆盖 NVS 与分区内容）。
2. **不要**在没有备份的情况下执行全片擦除（`erase-flash`），否则 `spiffs` 里的唤醒模型也会丢失。
3. 想清除已保存 WiFi 让机器重新配网：优先在机器「设置 → WiFi 设置」里操作，或由专业人员仅擦除 `0x9000` 的 `0x5000` 字节区间，切勿扩大到相邻分区。

## 6. 在线版本更新（OTA）使用说明

设备内置独立的零售固件 OTA 模块，**不使用也不覆盖小智官方系统的 OTA 固件**。

- **v1.0.2 起内置主备双清单**：主清单默认 `https://timebox-ota.515166.xyz/version.json`（自定义域名，直连快且稳）；备用清单 `https://github.com/yuhua2025/xiaozhi-esp32-dayustar/releases/latest/download/version.json`（GitHub Release 通道）。
- **主备自动切换规则**：检查更新时先拉主清单；遇到 TCP 连接失败、HTTP 非 200、读取超时或清单 JSON/板型字段/哈希校验失败，自动切换备用清单再拉一次，两份都失败才提示错误。若串口 `ou url` 设置了自定义清单地址，该地址作为主清单优先尝试，失败同样自动兜底备用清单。下载固件则直接使用成功那份清单里本板型对应的 `url`（两条通道各自闭环、不交叉）。串口 `ou` 输出的 `used=` 字段显示上次实际成功使用的清单 URL。
- **为什么 OTA 用 Release 附件链接而不用 `raw.githubusercontent.com`？** 实测国内网络直连时 `raw.githubusercontent.com` 常被连接重置，而 `github.com/releases/download/...` 跳转的附件 CDN 直连稳定可达。因此固件默认与 `version.json` 内的固件 `url` 全部使用 Release 附件地址。
- 发布页（供电脑端下载与查看）：`https://github.com/yuhua2025/xiaozhi-esp32-dayustar/releases`（最新版本直达 `.../releases/latest`）。

### 6.1 用户操作流程

1. 机器先通过「设置 → WiFi 设置」连上家庭/店铺 WiFi（成功联网校时后即具备网络）。
2. 进入「设置 → 版本更新」（第 8 项，下载箭头图标）。
3. **每次开机/断电重启后「更新开关」都自动恢复为关闭**（关闭状态下绝不联网检查更新）：
   - 按 **`VOL+`** 打开更新开关，按 **`VOL-`** 关闭更新开关。开关状态**只在本次开机内有效**，掉电不保存、重启必关闭。
4. 开关开启后，按一次 **`BOOT` 短按**手动检查更新（只读取 `version.json` 清单，不会自动下载）：
   - 显示「已是最新版本」：无需操作。
   - 显示「**新版本 x.y.z / 按 BOOT 开始升级**」：再按一次 **`BOOT` 短按**确认开始下载安装。
5. 下载过程中屏幕显示百分比进度条与「请勿断电」，完成后自动重启进入新版本。升级完成重启后，更新开关同样会自动恢复为关闭状态。
6. **从 v1.0.0 通过在线 OTA 升级到 v1.0.1**：机器当前在 `app0`（`0x10000`），OTA 会自动写入另一个空闲槽位 `app1`（`0x610000`）并在校验通过后切换启动分区，WiFi 配置、音量、小智绑定凭据全部保留。

### 6.2 升级安全保护机制

- **板型隔离**：固件只读取清单中匹配自身板型（`low21` 或 `high21`）的下载地址、`size`、`sha256`（或 `md5`）。
- **哈希强校验**：写入 Flash 后必须 `SHA256`/`MD5` 与大小完全吻合才会切换启动分区，否则报错保留原系统。
- **A/B 双分区**：自动写入非当前运行的槽位（`app0` ↔ `app1` 交替），成功重启才生效。
- **防断电与防打断**：升级检查、下载、写入和重启准备期间，自动暂停「闲置自动关机」和「定时关机」，并屏蔽设置页 60 秒无操作返回以及按键误退出；同时自动暂停后台音乐外放防止卡顿。
- **电量保护**：未插 USB 充电且电池电量低于 30% 时拒绝开始刷写。

### 6.3 串口运维命令（波特率 115200）

| 命令 | 作用 |
| :--- | :--- |
| `ou` | 查询当前固件版本、板型、开关状态、运行分区、当前更新状态、清单 URL |
| `ou on` / `ou off` | 开启 / 关闭更新开关（仅本次开机有效，重启自动恢复关闭，不写 NVS） |
| `ou check` | 手动触发一次检查更新（仍需开关已开启；只检查不下载） |
| `ou go` | 在已发现新版本状态下确认开始下载升级（等价于再按一次 BOOT） |
| `ou url <http(s)://...json>` | 修改 OTA 清单地址并存入 NVS（更换服务器无需重刷固件） |
| `ou default` | 清除自定义地址，恢复固件内置默认清单 URL |

其他常用只读调试命令：`s`（屏幕/电量/WiFi 状态）、`k`（按键与 GPIO21 电平）、`diag`（内存与栈水位）、`tasks`（任务列表）。

> 危险命令提醒：串口命令 `PWR` 会立即触发关机，`RB` 会软件重启，`CLR` 会清空 WiFi 配置并重启——非调试人员请勿发送。


### 6.4 GitHub Pages + 自定义域名托管通道（国内直连稳定，推荐零售使用）

实测国内网络裸连 `github.com` 主站（`20.205.243.x`）TCP 443 间歇性超时（设备端报「无法连接更新服务器」`err=0x7002`），而 GitHub Pages 节点（`185.199.108~111.153`）直连稳定。
本固件已绑定 GitHub Pages 自定义域名 **`timebox-ota.515166.xyz`**（HTTPS 证书由 GitHub 自动签发并开启强制 HTTPS），清单与固件包都由该域名直接 200 返回，**全程不访问 `github.com`**：

- **自定义域名清单地址**：`https://timebox-ota.515166.xyz/version.json`（已在真机实测检查更新成功）
- 给已联网设备切换为该地址（写入 NVS 持久保存，OTA 切换分区后依然保留）：
  1. 串口发送 `ou url https://timebox-ota.515166.xyz/version.json`
  2. 进入「设置 → 版本更新」，按 `VOL+` 开启开关 → 按 `BOOT` 检查更新 → 发现新版本后再按 `BOOT` 确认升级
- **恢复 GitHub Release 默认清单**：串口发送 `ou default` 清除 NVS 自定义地址即可。
- 备用 Pages 默认域名（若未绑自定义域名时使用）：`https://yuhua2025.github.io/xiaozhi-esp32-dayustar/version.json`（绑定自定义域名后会自动 301 跳转到 `https://timebox-ota.515166.xyz/...`）。
- **速度预期**：Pages 固件下载实测约 **34 KB/s**（5.4MB 约需 2.5~3 分钟），升级期间进度条持续刷新、不会超时，耐心等进度条走完即可。
- **维护者发布新版本时如何同步自定义域名 OTA**：除更新 GitHub Release 外，还需更新 `firmware` 分支根目录下的 `version.json`（`url` 用 `https://timebox-ota.515166.xyz/firmware/...` 绝对地址，保持 `CNAME` 文件内容为 `timebox-ota.515166.xyz` 不变），并把对应新版 `.bin` 放进分支的 `firmware/` 目录，GitHub Pages 约 30 秒自动发布生效。

## 7. 按键操作速查

| 页面 | `VOL-` | `VOL+` | `BOOT` 短按 | `BOOT` 长按 |
| :--- | :--- | :--- | :--- | :--- |
| 功能轮盘 | 左切页 | 右切页 | 进入当前页 | 回首页（天气） |
| 天气时钟 | 音量 -1 | 音量 +1（按住连发） | 手动刷新天气 | 回轮盘 |
| AI 聊天 | 音量 - | 音量 + | 开始/打断对话 | 退出回轮盘 |
| MP3 / 网络电台 | 上一曲 / 上一台（按住连发调音量） | 下一曲 / 下一台（按住连发调音量） | 播放 / 暂停 | 回轮盘（后台继续播） |
| 设置列表 | 上一项 | 下一项 | 进入子页 | 回轮盘 |
| 设置子页 | 调节数值 / 开关 | 调节数值 / 开关 | 功能项确认（版本更新页为检查/确认升级） | 返回设置列表 |

- **设置页防忘关**：停留在设置列表或任意子页超过 **60 秒无按键操作**，自动回到天气时钟页面（按任意键重新计时 60 秒）。
- **配网保护**：WiFi 配网热点开启期间不会触发 60 秒自动退出，防止手机正在填密码时门户被关闭。

## 8. 后续发布新版本指南（维护者）

设备每次检查只比对 `version` 前三段 `x.y.z` 数字，**只升不降**（远端版本号严格大于当前机器版本才提示新版本）。
因为设备内置默认地址是 `.../releases/latest/download/version.json`（永远指向 GitHub 最新正式 Release 中名为 `version.json` 的附件），所以**发布新版本只需建一个新的 GitHub Release 并上传同名附件**，所有开了更新开关的设备就能检查到新版本，无需改动固件代码或重刷设备。

推荐发布步骤：

1. 编译两个板型的新固件，记得先把两边 `config.h` 的 `FW_VERSION` 分别改为如 `1.0.1-low` / `1.0.1-high`（`FW_BOARD_TAG` 保持 `low21` / `high21` 不变）。
2. 在 GitHub 仓库点 **Releases → Draft a new release**，Tag 填 `v1.0.1`，Target 选 `firmware` 分支，标题如 `时光盒零售固件 v1.0.1`，**保持 Set as the latest release**。
3. 在 Release 附件区上传以下同名文件：
   - `timebox_1.0.1-low21.bin`、`timebox_1.0.1-high21.bin`（也可沿用 `timebox_x.y.z` 命名，与下面 `version.json` 的 `url` 一致即可）
   - `version.json`（内容见下，**`low21.url` 与 `high21.url` 填本次 Release 附件直链** `https://github.com/yuhua2025/xiaozhi-esp32-dayustar/releases/download/v1.0.1/...`）
   - 可选：更新后的 `README.md`、`factory` 整刷 zip 包
4. `version.json` 示例（`size` 与 `sha256` 必须与上传的 bin 完全一致，可用工作区 `tools/make_ota_manifest.py` 自动生成）：

```json
{
  "version": "1.0.1",
  "notes": "更新说明",
  "low21": {
    "url": "https://github.com/yuhua2025/xiaozhi-esp32-dayustar/releases/download/v1.0.1/timebox_1.0.1-low21.bin",
    "size": 5437520,
    "sha256": "4ed49c278e76b19ceebe60ba2c23134c5c5edc0585e35fb5d5ef544024533427"
  },
  "high21": {
    "url": "https://github.com/yuhua2025/xiaozhi-esp32-dayustar/releases/download/v1.0.1/timebox_1.0.1-high21.bin",
    "size": 5437504,
    "sha256": "f8d91dc9bd503a909e7255005fe4dc3ba8d7fbc4ba2dceebc32741eb116ff1c7"
  }
}
```

> 本 `firmware` 分支同时保留各版本固件副本与 `version.json` 备份（方便浏览与归档）；设备实际拉取的是 Release 中的 `version.json` 和附件。

## 9. 更新日志

### v1.0.2（2027-01-01）
- **新增主备双清单自动切换**：检查更新先拉自定义域名主清单 `timebox-ota.515166.xyz/version.json`，失败自动兜底 GitHub Release `latest/download/version.json` 备用清单；串口 `ou` 新增 `used=` 字段显示实际成功的清单来源。
- **编译内置默认更新地址改为自定义域名**：`FW_UPDATE_DEFAULT_URL` 默认即为 `https://timebox-ota.515166.xyz/version.json`，全新出厂设备不插串口配置也默认走自定义域名检查更新（设备串口 `ou default` 清除 NVS 覆盖后即回到该内置默认地址）。
- 版本号升级为 `1.0.2-low` / `1.0.2-high`；保持 v1.0.1 的「更新开关每次开机自动恢复关闭」特性。

### v1.0.1（2027-01-01）
- **更新开关每次断电重启自动恢复关闭**：更新开关改为纯运行时状态，不再写入 NVS 持久化（旧版遗留的 `otaup_en` 忽略），每次开机/重启/OTA 完成后均强制回到关闭状态，用户需手动按 `VOL+` 开启才能检查更新；同时减少 NVS Flash 写入磨损。
- 版本号升级为 `1.0.1-low`（低电平关机板）与 `1.0.1-high`（高电平关机板）；内置默认 OTA 清单地址仍为 GitHub Release `latest/download/version.json`，可直接通过在线 OTA 从 `v1.0.0` 升级。

### v1.0.0

首个零售基线版本，集成并实测通过：

- **五大主界面**：天气时钟（超大立体浮雕时钟、IP 自动定位城市实时天气、每 30 分钟自动刷新、短按 BOOT 手动刷新）、AI 聊天、MP3 音乐、网络电台、设置。
- **小智 AI 语音**：本地「你好小智」唤醒词（模型放 `spiffs` 分区加载）、小智 OTA 激活码大字卡片与后台轮询绑定、激活凭据闭环验证（修复未绑定时误存临时 token 导致绕过激活页的问题）、激活码语音字幕兜底自动跳转激活界面。
- **电源与关机**：
  - 新增「自动关机」（闲置 5/10/30/60 分钟或关闭，音乐播放与 AI 对话期间暂停计时）和「定时关机」（每天指定 HH:MM 关机，支持开关/时分调节持久化）。
  - 关机前 1 分钟 / 10 秒提醒；GPIO21 采用 RTC GPIO 早期构造锁定与深度睡眠 hold 保证极性板可靠断电。
- **稳定性压测与优化（20/20 压测用例通过）**：
  - 电台连续换台风暴优化：延迟合并换台 + 最小间隔节流 + 预热循环非阻塞串口泵与序号取消，连续 40 次换台总耗时与最大延迟大幅下降，修复风暴后卡零音量问题。
  - 串口命令严格参数解析（拒绝非数字与超范围参数误写 NVS）、单拍限流防串口洪峰饿死主循环。
  - 主循环任务栈扩至 16KB（内部 RAM），降低 WiFi 配网/电台拉流/UI 叠加拿栈溢出风险。
- **WiFi 配网与 UI**：热点门户配网（默认热点 `TimeBox-xxxx`），设置页闲置 60 秒自动回天气时钟（配网热点开启时保持），天气时钟页支持 `VOL±` 直接调节全局音量并顶栏提示。
- **版本更新（OTA）**：默认关闭更新开关、手动检查手动确认、双板型隔离、SHA256/MD5 校验、A/B 分区升级及全套防断电防误触保护。

---

如有固件更新或问题反馈，请在本仓库提交 Issue 并注明：**板型（low21 / high21）**、**当前固件版本号**以及复现现象。
