# 固件

三个 APP 可以并存于 Flash，长按 KEY 约 2 秒后松开，按槽位顺序切换。上电时按住 KEY 进入 IAP，可在其中选择启动槽或烧写镜像。

## 文件

| 文件 | 槽位 | 烧录地址 | 版本 | 说明 |
|---|---|---|---|---|
| `SLOT0_CH32H417_Logic_Analyzer_APP_v0.2.bin` | 0 | `0x08006000` | v0.2 | 逻辑分析仪 |
| `SLOT1_CH32H417_USB2UART_DAP_APP_v1.0.2.bin` | 1 | `0x08052000` | v1.0.2 | USB 转串口 + DAP |
| `SLOT2_CH32H417_Example_APP.bin` | 2 | `0x0809E000` | — | 教学示例，单路 CDC 打印工程信息 |
| `dll_fix_keil.zip` | — | — | — | Keil MDK 5.36 用的 CMSIS-DAP 驱动 dll，覆盖到 Keil 安装目录的 `ARM\BIN` |

早期镜像存放在 `legacy version/`：逻辑分析仪 v0.1，以及 USB 转串口 + DAP 的 v1.0.0、v1.0.0 `fix_keil5.36` 变体与 v1.0.1，仅供回退使用。

## USB 转串口 + DAP 版本

版本号由 `DAP_Info`（`0x09`）应答给出，2034 报告读取同一值，当前版本 1.0.2。本资料包提供 1.0.2 镜像，1.0.1 与 1.0.0 保留在 `legacy version/` 供回退。

1.0.2 相对 1.0.1 的变化：

- `DAP_SWJ_Pins`：nRESET 上升沿时通过 SWD 写 `AIRCR = VECTKEY | SYSRESETREQ` 模拟一次复位，只接 SWCLK/SWDIO 时 Keil 的 Reset and Run 也能用。默认开启；命令 2038 打开、2039 关闭，状态保存在配置区 `EE_KEY_DAP_RST_EMU`，掉电保持。接了真实 nRESET 线时建议关闭，避免硬件脉冲后再来一次软件复位。
- 命令 2010～2033、2035、2036/2037、2038/2039 在发起命令的同一端口回一行 `[HOST]` 状态；2034 报告同时给出复位模拟的开关状态。
- `DAP_Info` 能力项（`0x01`）在没有第二字节特性时按 DAPLink 的做法只返回 1 字节；`DAP_SWJ_Clock` 保留请求的标称时钟；`SWJ_Sequence` 内部不再因预算到期而中断，避免目标的 SWD 状态机停在复位序列中间。

1.0.1 相对 1.0.0 的变化：

- `DAP_Info`（`0x02`）上报的探针名统一为 `WeAct Studio CMSIS-DAP`，Keil MDK 5.36 可直接识别，不再需要单独的 `fix_keil5.36` 镜像。USB 产品描述符仍为 `USB UART DAP`，`pyocd list` 显示的名称不变。
- 目标返回 WAIT 时，`SWD_Transfer` 让出 50 µs 再重试。Keil 配置的 100 次重试因此覆盖约 5 ms 而不是不足 1 ms，消除了下载过程中偶发的 `Erase Failed`。
- `DAP_Info` 各字符串回调返回的长度包含结尾的 `\0`，符合规范；此前按规范解析的主机会丢掉最后一个字符。
- 固件版本号只有 `Common/version.h` 一处来源，`DAP_Info`（`0x09`）与 2034 报告同时取用。

## 逻辑分析仪版本

版本号由 `0xAC` 应答中的 `sw` 字节给出：`0x01` 为 v0.1，`0x02` 为 v0.2。本资料包提供 v0.2 镜像，v0.1 保留在 `legacy version/` 供回退。

v0.2 相对 v0.1 的变化：

- 指示灯亮度可由上位机设置，分暗 / 默认 / 较亮 / 亮 / 最亮五档。
- 按键短按次数在「读取采集参数」（`0xA4`）的应答中上报，供上位机实现按键开始 / 停止采集。
- 加入 Microsoft OS 1.0 兼容描述符（WCID）。Windows 默认使用 CH375 驱动；需要改用 WinUSB 时，在设备管理器中卸载设备并勾选「删除此设备的驱动程序软件」，重新插拔后固件 0.2 自动绑定 WinUSB。v0.1 没有兼容描述符，改用 WinUSB 仍需 Zadig。

指示灯亮度与按键启停两项需要上位机 0.2.0.0 或更高版本。

## 烧录

在上位机中选择「帮助 → 固件升级」，按提示选取镜像与目标槽。

现场同时接有多块板时，命令行烧录必须用 `-d` 指定目标板的完整 SN。不带该参数时工具会选中匹配到的第一块板。烧录前先用 `--dry-run` 确认写入范围。

## Keil MDK 5.36

MDK 5.36 自带的 CMSIS-DAP 驱动版本较旧，只在探针名包含 `CMSIS-DAP` 时才列出设备。槽 1 固件 1.0.0 上报的名称为 `WeAct Studio USB UART DAP`，因此 µVision 中看不到该调试器。1.0.1 起统一上报 `WeAct Studio CMSIS-DAP`，升级槽 1 固件即可解决，不需要替换任何文件。

仍在使用 1.0.0 的板子有两种处理方式，任选其一：

| 方式 | 做法 |
|---|---|
| 升级槽 1 固件 | 烧写本目录的 `SLOT1_CH32H417_USB2UART_DAP_APP_v1.0.2.bin`。 |
| 替换 DLL | 备份 Keil 安装目录下的 `ARM\BIN`，用 `dll_fix_keil.zip` 中的 `CMSIS_DAP.dll`、`CMSIS_AGDI.dll`、`CMSIS_AGDI_V8M.dll` 覆盖同名文件，然后重启 µVision。这三个 dll 是 Keil 全局的，替换后所有调试器都走新驱动，出现异常时换回备份。 |

随后在工程选项的 Debug 页选择 **CMSIS-DAP Debugger**，Port 选择 **SW**（本调试器不支持 JTAG 与 SWO）。
