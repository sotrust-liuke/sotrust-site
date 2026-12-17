# SOTRUST S68 键程验证工具 — 使用说明

用你自己电脑验证 S68 磁轴键盘的核心参数：**键程精度、回报率、键程曲线**。跨平台，Windows / macOS / Linux 通用。

---

## 一、你需要什么

| 项 | 要求 |
|---|---|
| 键盘 | SOTRUST S68（或同协议磁轴键盘），USB 连接 |
| 系统 | Windows 10+ / macOS 11+ / Linux |
| 运行环境 | Python 3.8 或更高 |
| 依赖库 | `hidapi`（跨平台 HID 通信） |

---

## 二、安装（各系统一步到位）

### Windows
```bat
:: 1. 安装 Python（若已装可跳过）
::    从 python.org 下载安装，勾选 "Add Python to PATH"

:: 2. 安装依赖
pip install hidapi

:: 3. 运行
python s68_verifier.py
```

### macOS
```bash
# 1. 安装 hidapi 的系统库
brew install hidapi

# 2. 安装 Python 依赖
pip3 install hidapi

# 3. 运行
python3 s68_verifier.py
```

> macOS 提示：若系统弹出「辅助功能/输入监控」授权，允许即可。键程读取走厂商 HID 接口，无需额外驱动。

### Linux
```bash
# 安装 hidapi 系统库（Debian/Ubuntu 示例）
sudo apt install libhidapi-hidraw0 libhidapi-dev

# 安装 Python 依赖
pip3 install hidapi

# 运行（可能需要 USB 权限，可用 sudo 或 udev 规则）
python3 s68_verifier.py
```

---

## 三、用法

| 命令 | 功能 |
|---|---|
| `python s68_verifier.py` | 交互式实时键程 + 回报率（默认） |
| `python s68_verifier.py --rate` | 仅测回报率档位 |
| `python s68_verifier.py --curve` | 记录 A 键的按下→触底→抬起曲线 |
| `python s68_verifier.py --raw` | 诊断模式（抓原始键程包字节） |

### 交互式模式说明
运行后按任意键，实时显示：

```
A:██████████████████░░░░░░░░░░ 1.84mm
```

- **进度条**：`█` 表示按下的深度，满格 = 触底
- **mm 值**：当前键帽按下的深度（毫米）

### 判定参考
| 指标 | 正常值 |
|---|---|
| 回报率档位 | **1000Hz**（S68 主打档位） |
| 键程分辨率 | 20µm/单位（0.02mm） |
| 触发行程精度 | **0.01mm** |
| 键程曲线 | 按下段单调递减、抬起段单调递增（方向正确） |

---

## 四、参数解读（对应官网规格）

| 官网规格 | 本工具如何验证 |
|---|---|
| **0.01mm 触发行程精度** | 键程以 0.02mm 分辨率上报，触发细分至 0.01mm |
| **1000Hz 回报率** | `--rate` 直接读出当前档位 |
| **1ms 响应** | 1000Hz 回报率 = 每 1ms 上报一次 |
| **磁极方向正确** | `--curve` 曲线单调性（按深递减/抬起递增） |

---

## 五、常见问题

**Q：提示「未检测到键盘」？**
A：确认键盘 USB 已连接，且未运行其他占用键盘接口的驱动软件（如 S68 Setup）。

**Q：macOS 上打不开设备？**
A：先关闭 S68 驱动软件（它会独占键盘 vendor 接口），再运行本工具。

**Q：回报率显示不是 1000Hz？**
A：可在 S68 驱动软件里调整回报率档位，或用 `--rate` 重新确认。

---

## 六、技术说明

- 键程通过厂商 HID 接口（Usage Page `0xFFA0`）读取，16bit 键程值，4 包拼一帧。
- 键序为行优先（ESC=bin0 … 空格=bin61），与官方 LX68_RT.dll 键位表一致。
- 键程值 `0` = 触底，约 `3600` = 完全抬起；换算 `1 单位 = 0.02mm`。

© 2026 SOTRUST™ (pending trademark) — 数据仅在本机读取，不会上传。
