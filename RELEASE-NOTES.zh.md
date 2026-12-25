# VRAM GPU Desk 2.0

## 2.0 更新 — Turbo 仪表板

**Turbo** 将显存占用率、GPU 负载和温度的仪表与迷你趋势图并排显示。每个风扇都有独立的图标和转速读数（RPM）。

**支持一张或两张 NVIDIA 显卡。** 可以在同一窗口中查看当前读数和近期变化，并调整散热设置。每张显卡都有独立的仪表和设置。整机的内存、CPU 和可选的电源监测数据只显示一次。

**电源接口电流。** 对于 MSI MPG Ai1300TS 等受支持的电源，面板显示各针脚电流中的最大值。没有单个针脚的数据时，显示该接口的总电流。电流为 **12 A** 时会出现橙色火焰图标，超过 **12 A** 时，火焰和数字都变为红色。这项视觉提示不会更改硬件限值或保护设置。

_截图采用模拟数据。_

![一张 NVIDIA 显卡 · Graphite](images/turbo-2.0-graphite.png)

[一张 NVIDIA 显卡 · System](images/turbo-2.0-system.png)

![两张 NVIDIA 显卡 · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## 1.29.1 更新 — 使用真实 Windows 进程日期计算运行时间

**修复真实进程的运行时间。** 时间解析器现支持 Windows 辅助程序返回的 Microsoft/.NET 日期格式以及 ISO 时间戳。此前，有效的 Windows 创建时间可能在运行时间列中显示为 **—**。

计时规则保持不变：VRAM 启动前已运行的进程从 VRAM 启动时计时，之后启动的进程从自身创建时计时。保留小时和分钟显示、数值排序及刷新时不重置计时。原生进程身份格式和进程操作保持不变。

修正后运行时间列的合成演示，已启用电源功率和接口电流显示。

**比较同一应用的多个实例。** 对于在当前 VRAM 会话中启动的实例，较长的运行时间有助于识别哪个启动得更早。如果两者在 VRAM 启动前就已运行，显示时间相同，无法据此确定其实际启动顺序。

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## 1.29 新功能 — GPU 进程列表中的运行时间

**每个进程的小时和分钟。** 独立的运行时间列显示每个应用或服务宿主进程在本次 VRAM 会话中的运行时长。启动 VRAM 前已运行的进程从 VRAM 启动时开始计时；之后启动的进程从自身创建时开始计时。

**进程身份与数值排序。** 刷新、筛选和排序不会重置计时器。通过进程身份区分重复使用的 PID；同一进程在多个 GPU 上的行共享相同运行时间。重启 VRAM 后重新计时；创建时间不可用或无效时显示 **—**。

对于服务，该值属于宿主进程，并非共享宿主内部重启服务的独立计时器。保留 1.28 的统一控制器、多行强制释放及可配置快捷按钮。强制关闭可能丢失未保存的工作。

合成演示：运行时间列，以及显示功率和两个接口电流的已启用电源卡片。

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## 1.28 新功能 — 统一控制器与更少的进程

**统一控制进程。** `VRAM-Desk-Control.exe` 现在负责 GPU 温度、风扇、PSU 遥测和本地许可状态。原来的四个独立客户端辅助进程已移入现有的 Probe，并使用独立通信通道。界面也通过 `win.norestart=true` 以单个 JVM 进程启动。

**在各模块启用的已安装单 GPU 系统上，已确认进程数从 15 减少到 4。** 四个进程分别是界面、Probe、Control 和 ControlTask。这表示控制器已统一，并非整个应用只有一个进程。四个 Windows 任务迁移为一个 Control 任务，同时保留路径、身份、哈希、访问权限检查及控制恢复功能。

**启动与生命周期验证。** 已在本机确认安装、活动控制遥测和四进程布局。并发连接、通信中断及两个 GPU 会话通过模型和隔离管道测试，尚未验证第二块实体 GPU。第二块 GPU 的控制仍为实验性功能。1.27 的进程列表操作和可配置快捷按钮继续可用。

当前 Graphite 和 System 主题界面，读数为合成演示数据。上述 Windows 进程数量已在安装后的应用上单独验证。

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## 1.27 新增 — 从右键菜单释放选定进程的内存

使用 **Ctrl / Shift** 选择一行或多行，然后右键选择 **强制释放内存**。批量操作立即开始，不显示确认对话框。**强制关闭可能导致未保存的工作丢失。**

应用根据所选的精确进程身份被强制终止。支持的独立服务通过 Windows 服务控制停止，只有确认原进程退出后才报告完成。受保护的系统进程及共享服务宿主不在操作范围内。同一进程在多个 GPU 上的重复行只处理一次；身份已变更或已消失的项目会跳过。进程退出后，Windows 和驱动程序可能仍需时间释放 VRAM。

移除了表格下方原有的四个操作按钮；可配置的一键快捷按钮继续保留。右键菜单可查看批量摘要及每行结果。

合成演示：Graphite 与 System 主题中的多选及右键菜单操作。

![Graphite — 1.27](images/process-release-1.27-graphite.png)

[System — 1.27](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## 1.26 新增 — 负载功率上限与更快的温度反馈

独立的 GPU 负载功率上限：0 表示 Auto，在连接控制时将当前读取的功率上限的 80% 作为上限，并遵守硬件最小值；原有更低的上限会保留。也可输入瓦数，在下一次连接控制时应用。原生温度反馈每 500 毫秒运行一次，更快降低功率并更早调节频率，恢复则较慢。仅因界面遥测过期，不会重新创建控制器。

界面 RPC 超时为 3 秒，界面宽限期为 4 次检查，原生心跳期限为 20 秒。心跳到期后保留保护上限；这不表示无限期主动控制，也不能保证应对驱动卡死或电源瞬态。

MSI MPG Ai1300TS 提供一次性静音当前警报操作，复用 MSI PSU 的 MUTE 命令。操作后复选框会复位；这不是永久静音，不提供已验证的取消静音，也不会在结果不确定时自动重试。需要已安装且通过固定哈希验证的 MSI Center DLL；硬件保护保持不变。未声称进行实际蜂鸣器测试。

阶跃模拟中 10 秒与 40 秒达到 400 W 的比较仅为模型示例。已安装的 1.26 在真实空闲状态下读回 460 W（原为 575 W），保留 73 °C 目标；这不是负载温控效果证明。第二块 GPU 的控制仍属实验性功能。以下截图为自有合成演示。

![Graphite — 1.26](images/control-1.26-graphite.png)

![System — 1.26](images/control-1.26-system.png)

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

# VRAM GPU Desk 1.25

## 1.25 新增 — 悬浮窗中的 CPU 与 RAM

透明悬浮窗现在包含五个指示杯：VRAM、GPU、TEMP，以及留有小间隔的 CPU 和 RAM。CPU 与 RAM 上方居中显示 COMP。CPU 使用海绿色，RAM 使用黄绿色；GPU 的字体和指示杯尺寸保持不变。

CPU 与 RAM 显示与主面板相同的已验证系统利用率百分比，不显示 CPU 温度。缺失或过期的读数显示 —，不会当作 0%。两块 NVIDIA GPU 时，共享的 COMP 组仅在第一块 GPU 旁显示一次；第二块 GPU 保留独立的三个指示杯，其控制仍属实验性功能。

以下图片使用合成演示值，不代表硬件测试结果。

| 深色背景 | 浅色背景 |
| --- | --- |
| ![深色背景](images/overlay-cpu-ram-dark.png) | ![浅色背景](images/overlay-cpu-ram-light.png) |

![两块 GPU](images/overlay-two-gpus-1.25.png)

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

# VRAM GPU Desk 1.24

## 1.24 新增内容 — GPU 控制启动

修复受保护数据路径和权限问题：该问题可能导致在最小环境下通过 Windows 任务计划程序启动时，原生 GPU 控制无法启动。所有权、访问权限和恢复检查仍然启用。

Windows x64 EXE (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP (`VRAM-GPU-Desk-1.26-Installer.zip`)

# VRAM GPU Desk 1.23

## 1.23 新增：统一的紧凑输入控件与温度设定值颜色

**统一的紧凑控件。** 七个数值输入框均使用 −/+ 按钮、框内 °C 或 % 等单位标识及细彩色边线：温度目标、过热警告阈值、空闲散热温度、最低风扇转速百分比、GPU 应急负载百分比、刷新间隔和悬浮窗缩放。键盘操作与硬件动态报告的上下限保持不变。语言、主题和 GPU 下拉框，以及搜索框和快捷按钮编辑器，也采用相同的彩色强调风格。

**与主题一致的对比度。** System 主题采用白色输入框和深色文字；Graphite 主题采用深色输入框和浅色文字。禁用、焦点、选中内容及下拉弹出菜单同样匹配主题。

**红色表示温度设定值。** 配置的温度目标 **高于 80 °C（81 °C 起）** 时，数值文字变红；配置的过热警告阈值 **达到 86 °C** 时，数值文字变红。这是对设置值的视觉提示，不是实时 GPU 温度告警。控制算法、默认目标 **78 °C**、默认警告阈值 **85 °C** 和已保存的偏好不变；1.22 的控制恢复、日志和电源电流功能均保留。

![浅色主题中的温度输入框](images/temperature-fields-light.png)

![深色主题中的温度输入框](images/temperature-fields-dark.png)

Windows x64 EXE · ZIP

# VRAM GPU Desk 1.22

## 1.22 新增：持续恢复控制、应用日志和明确的电流类型

**持续恢复控制。** 启用“强制恢复控制”时，先按 5、10、30 秒间隔重试，此后每 60 秒继续尝试，不限制次数。已保存的关闭选择保持不变。只有收到新的有效遥测并确认控制恢复后，非模态警告窗口才会自动关闭。停止和重新启动期间会保留用户最后一次勾选或取消勾选的意图。旧控制器必须确认完成退出，才可创建新控制器；硬件身份、所有权和安全检查仍然有效。这不能阻止 MSI Afterburner 或其他控制软件访问显卡。

**应用日志。** 新增日志按钮。日志按 GPU 记录控制丢失、恢复、重试、所有控制相关复选框的状态，以及从 **78 °C** 起每次整数温度变化和返回 78 °C 以下的事件。每条记录含 UTC 与本地时间戳。日志以 UTF-8 保存在 `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`；单文件上限 2 MiB，保留五个轮转归档。查看器显示当前会话最近 500 条事件，日志文件夹按钮可打开包含此前会话日志的目录。

**电源电流：最大值或总值。** 每个实际 GPU 供电接口只要有至少一个有效触点读数，就显示所有可用触点中的最大电流，即使其他触点的数据缺失。没有触点明细时，才使用实测接口总电流。标签明确写出“最大”或“总计”；缺失值显示横线，真实零值仍为有效读数。提示信息保留可用的各触点读数及接口总值，供电轨电流不会冒充接口电流。

**从旧版 1.9 升级。** 即使 1.22 已正确安装到 Program Files，LocalAppData 中的旧版 1.9 仍可能继续运行，使托盘和界面显示旧版本及较少设置。安装前先在旧版托盘菜单中选择“退出”，随后安装，并使用当前“开始”菜单快捷方式启动。检查主窗口显示 **v1.22**；不建议强制终止进程。

Windows x64 EXE · ZIP

# VRAM GPU Desk 1.21

## 1.21 新增：可选电源监测与悬浮窗自动对比度

**可选布局。** 电源监测关闭或未检测到兼容电源时，电源卡片隐藏，其他卡片使用可用宽度，不保留空白占位。检测到电源后，如果读数暂时不可用，保留卡片并以横线显示。

**更紧凑的仪表板。** 单显卡和双显卡布局均已移除“显存占用超过 50% 的时间”卡片。保留 30 天应用排行榜和已保存的历史记录。

**电源监测默认关闭。** 勾选独立设置项后，现有指标旁会增加电源卡片，显示可用的输出功率及最多两个实际 GPU 供电接口的电流。缺失或过期数据显示 —；不会把供电轨电流当作单独接口电流。只读电源查询使用单独的受保护组件，与应用的一次性 UAC 安装一起配置，不获取 GPU 控制权。

**兼容性按具体型号确定。** 已在 MSI MPG Ai1300TS 上验证只读传感器数据。Ai1600TS 已完成协议确认。部分 Corsair HXi/RMi、Thermaltake DPS G/iRGB PLUS 以及额外支持的 NZXT E 已通过合成协议测试，实机验证仍待完成。Corsair 提供实测输出瓦数；Thermaltake 的供电轨合计明确标为计算值；NZXT 只提供供电轨数据，不虚构总功率。已研究 be quiet! Dark Power Pro 14 IO；本版本尚无经过确认的 Seasonic OptiGuard 或 ASUS 读取模块，并不宣称全面支持六大品牌。参见[电源兼容性](docs/psu-compatibility.md)。

**悬浮窗文字自动对比度默认开启。** 文字随背景调整；关闭后可手动选择浅色或深色文字。保留透明背景、紧凑仪表、双 NVIDIA 显卡独立悬浮窗、双击打开主窗口、保存位置及温度颜色和声音设置。

下方石墨主题截图使用合成演示数据，包括电源数值。GPU 设置、进程操作、紧急模式和已保存选择保持原有行为。

Windows x64 EXE · Installer ZIP
