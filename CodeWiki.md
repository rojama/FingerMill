# FingerMill 项目 Code Wiki

## 目录
- [1. 项目概述](#1-项目概述)
- [2. 项目整体架构](#2-项目整体架构)
- [3. 目录结构](#3-目录结构)
- [4. 主要模块职责](#4-主要模块职责)
- [5. 关键类与函数说明](#5-关键类与函数说明)
- [6. 游戏模式与规则](#6-游戏模式与规则)
- [7. 依赖关系](#7-依赖关系)
- [8. 项目运行方式](#8-项目运行方式)
- [9. 核心算法与流程](#9-核心算法与流程)
- [10. UI资源说明](#10-ui资源说明)

---

## 1. 项目概述

**项目名称**: FingerMill（手指跑步机）

**项目类型**: 魅族M8手机平台触摸交互游戏（Windows CE / ARMV4I架构）

**开发语言**: C++

**开发工具**: Microsoft Visual Studio 2008 + M8SDK

**UI框架**: MZFC (MeiZu Foundation Classes)

**项目简介**:
FingerMill是一款专为魅族M8触摸屏手机设计的体感游戏。用户通过在屏幕特定区域上下滑动手指来模拟跑步动作，游戏会实时统计步数、距离、速度和用时等数据。项目提供三种游戏模式：自由练习模式、30秒竞走模式和龟兔赛跑模式，通过触摸屏的原始触摸数据（Raw Data）实现精确的步伐检测。

---

## 2. 项目整体架构

```
┌─────────────────────────────────────────────────────┐
│                    应用层 (Application)              │
│  ┌───────────────────────────────────────────────┐  │
│  │              CTouchApp (主应用类)              │  │
│  │  - Init(): 初始化COM/电源/关卡/主窗口          │  │
│  └───────────────────────┬───────────────────────┘  │
│                          │                          │
│  ┌───────────────────────▼───────────────────────┐  │
│  │           CTouchMainWnd (主窗口类)             │  │
│  │  - OnInitDialog(): 初始化UI控件                │  │
│  │  - MzDefWndProc(): 处理触摸消息                │  │
│  │  - OnMzCommand(): 处理按钮命令                 │  │
│  └───────────────────────┬───────────────────────┘  │
│                          │                          │
│  ┌───────────────────────▼───────────────────────┐  │
│  │           ModeSelecter (模式选择对话框)        │  │
│  │  - OnInitDialog(): 初始化模式选择UI            │  │
│  │  - OnMzCommand(): 处理模式选择                 │  │
│  └───────────────────────────────────────────────┘  │
│                          │                          │
│  ┌───────────────────────▼───────────────────────┐  │
│  │              Common (工具类)                   │  │
│  │  - GetProgramDir(): 获取程序路径              │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────┐
│                   MZFC 框架层                        │
│  CMzApp / CMzWndEx / Ui* 系列控件 / TouchNotify     │
└─────────────────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────┐
│                Windows CE 系统层                     │
│  Win32 API / COINIT_MULTITHREADED / Power Manager   │
└─────────────────────────────────────────────────────┘
```

### 架构设计特点：

1. **单文档窗口架构**: 基于MZFC的CMzWndEx派生主窗口，使用模态对话框处理模式切换
2. **多线程计时**: 使用两个独立工作线程分别处理总时间统计和即时速度计算
3. **触摸事件驱动**: 通过注册触摸原始数据通知（Raw Data）实现步伐检测
4. **资源分离**: UI图片资源独立存放于Resources目录，通过运行时动态加载

---

## 3. 目录结构

```
/workspace/
├── FingerMill.sln                  # Visual Studio 2008 解决方案文件
├── FingerMill.ncb                  # IntelliSense 数据库
├── README.md                       # 项目说明（极简）
│
├── FingerMill/                     # 主项目目录
│   ├── FingerMill.vcproj           # VC++ 项目工程文件
│   ├── FingerMill.h                # 主头文件：常量定义、数据结构、FingerMill类
│   ├── FingerMill.cpp              # 主实现文件：CTouchApp/CTouchMainWnd/全局函数
│   │
│   ├── Common.h                    # 工具类头文件
│   ├── Common.cpp                  # 工具类实现（GetProgramDir）
│   │
│   ├── ModeSelecter.h              # 模式选择对话框头文件
│   ├── ModeSelecter.cpp            # 模式选择对话框实现
│   │
│   ├── FingerMill.aps              # 资源辅助文件
│   │
│   ├── Resources/                  # UI资源目录
│   │   ├── Main_bg.bmp             # 主界面背景图
│   │   ├── Run_1.png               # 跑步动画帧1
│   │   ├── Run_2.png               # 跑步动画帧2
│   │   ├── bank_bar.png            # 进度条背景（未使用）
│   │   ├── full_bar.png            # 进度条填充图
│   │   ├── mode1_title.png         # 自由练习模式标题
│   │   ├── mode2_title.png         # 30秒竞走模式标题
│   │   ├── mode3_title.png         # 龟兔赛跑模式标题
│   │   ├── mode_1.png              # 模式按钮-正常态
│   │   ├── mode_2.png              # 模式按钮-按下态
│   │   ├── score_1.png             # 排行榜按钮-正常态
│   │   ├── score_2.png             # 排行榜按钮-按下态
│   │   ├── select_mode.bmp         # 模式选择界面背景
│   │   ├── but_push.png            # 按钮资源（未引用）
│   │   └── a2.png                  # 辅助图片（未引用）
│   │
│   └── M8SDK (ARMV4I)/             # 编译输出目录
│       ├── Debug/                  # Debug 版本
│       │   ├── FingerMill.exe      # 可执行文件
│       │   ├── *.obj               # 目标文件
│       │   └── *.pdb               # 调试符号
│       └── Release/                # Release 版本
│           ├── FingerMill.exe      # 可执行文件
│           ├── *.obj               # 目标文件
│           └── *.pdb               # 调试符号
│
└── .trae-html-share-packages/      # 备份目录（与源内容相同）
```

---

## 4. 主要模块职责

| 模块/文件 | 职责描述 |
|----------|---------|
| **FingerMill.h** | 全局常量定义（游戏参数、控件ID）、关卡数据结构 `_GKData`、`FingerMill` 类声明 |
| **FingerMill.cpp** | 核心实现模块：全局游戏状态变量、两个计时线程、主窗口类 `CTouchMainWnd`、应用入口类 `CTouchApp` |
| **Common.h/.cpp** | 通用工具模块：提供静态方法 `GetProgramDir()` 获取程序运行目录 |
| **ModeSelecter.h/.cpp** | 模式选择模块：提供模式选择对话框，包含4个模式按钮（返回/自由/竞走/龟兔） |
| **Resources/** | UI资源模块：提供所有界面位图、按钮图片、动画帧、进度条等视觉资源 |

### 模块间调用关系：

```
FingerMill.cpp (主模块)
    ├── 依赖 → FingerMill.h (常量与结构定义)
    ├── 依赖 → Common.h (GetProgramDir)
    ├── 依赖 → ModeSelecter.h (模式选择对话框)
    └── 运行时加载 → Resources/ (图片资源)

ModeSelecter.cpp
    ├── 依赖 → ModeSelecter.h
    └── 依赖 → Common.h (GetProgramDir)
```

---

## 5. 关键类与函数说明

### 5.1 核心类

#### 5.1.1 CTouchApp（应用入口类）
- **继承**: `public CMzApp`
- **定义位置**: [FingerMill.cpp#L431-L490](file:///workspace/FingerMill/FingerMill.cpp#L431-L490)
- **成员变量**:
  - `CTouchMainWnd m_MainWnd`: 主窗口实例
- **核心方法**:
  - `virtual BOOL Init()`: 应用初始化入口
    - 初始化COM环境（多线程套间）
    - 设置电源管理：禁用背光自动关闭（`SetPowerRequirement`）
    - 初始化9个关卡数据到`all_gk`向量
    - 创建并显示主窗口
- **全局实例**: `CTouchApp theApp` （MZFC框架自动调用Init）

---

#### 5.1.2 CTouchMainWnd（主窗口类）
- **继承**: `public CMzWndEx`
- **定义位置**: [FingerMill.cpp#L98-L426](file:///workspace/FingerMill/FingerMill.cpp#L98-L426)
- **成员变量**:

| 变量 | 类型 | 说明 |
|-----|------|------|
| `m_btn_reset` | UiButton | 重置按钮 |
| `m_btn_stop` | UiButton | 停止按钮 |
| `m_btn_exit` | UiButton | 退出按钮（已注释） |
| `m_btn_select_mode` | UiButton_Image | 模式选择图像按钮 |
| `m_btn_high_score` | UiButton_Image | 排行榜图像按钮（功能未实现） |
| `BackGround` | UiPicture | 主背景图 |
| `AnimoRun` | UiPicture | 跑步动画显示控件 |
| `ModeTitle` | UiPicture | 游戏模式标题图 |
| `old_y` | int | 上一次触摸Y坐标 |
| `animo_no` | int | 当前动画帧号（1或2） |

- **核心方法**:

##### `BOOL OnInitDialog()` [L207-L298](file:///workspace/FingerMill/FingerMill.cpp#L207-L298)
窗口初始化函数，完成以下工作：
1. 加载并铺满主背景图 `Main_bg.bmp`
2. 初始化跑步动画控件（默认显示 `Run_1.png`）
3. 创建模式选择按钮（图像按钮，两张状态图）
4. 创建排行榜按钮（图像按钮）
5. 创建"重置"、"停止"文本按钮
6. 初始化5个数据显示静态文本（步数/距离/时间/平均速度/即时速度）
7. 调用 `ChangeMode()` 切换到当前模式
8. 调用 `Reset()` 重置所有数据
9. 注册触摸原始数据通知 `RegisterTouchNotifyEx`

##### `void Reset()` [L124-L174](file:///workspace/FingerMill/FingerMill.cpp#L124-L174)
重置游戏状态：
- 停止计时线程并等待线程结束
- 将所有游戏数据归零：步数skip、距离lenght、速度speed、时间time等
- 更新所有UI文本显示为"0"
- 模式2下重置进度条位置

##### `void StartRun()` [L300-L314](file:///workspace/FingerMill/FingerMill.cpp#L300-L314)
启动游戏运行：
- 设置 `counttime = true`
- 创建两个后台线程：
  - `CountTime` 线程（每秒更新时间和平均速度）
  - `CountNowTime` 线程（每800ms更新即时速度）

##### `void ChangeMode(int mode)` [L176-L204](file:///workspace/FingerMill/FingerMill.cpp#L176-L204)
切换游戏模式：
- **模式1 (自由练习)**: 加载 `mode1_title.png`，移除进度条控件
- **模式2 (30秒竞走)**: 加载 `mode2_title.png`，添加进度条控件
- **模式3 (龟兔赛跑)**: 代码不完整，仅设置GameMode变量

##### `LRESULT MzDefWndProc(UINT, WPARAM, LPARAM)` [L317-L389](file:///workspace/FingerMill/FingerMill.cpp#L317-L389)
窗口过程，核心触摸处理逻辑：
- 处理 `MZ_TOUCH` 自定义消息
- 调用 `GetTouchRawData()` 获取触摸点坐标(x, y)
- 有效触摸区域校验：`y≥300, x∈[90,390]`（屏幕下方跑步区域）
- **步伐检测算法**（详见第9章）：
  - 满足阈值条件时步数+1，首次触发调用 `StartRun()`
  - 否则累加移动距离，切换跑步动画帧
- 更新 old_y 为当前Y坐标

##### `void OnMzCommand(WPARAM, LPARAM)` [L393-L425](file:///workspace/FingerMill/FingerMill.cpp#L393-L425)
按钮命令处理：
- `MZ_IDC_BUT_SELECT_MODE`: 停止运行 → 弹出ModeSelecter对话框 → 根据返回值切换模式并重置
- `MZ_IDC_BUT_RESET`: 调用 `Reset()`
- `MZ_IDC_BUT_EXIT`: 退出程序（已注释）
- `MZ_IDC_BUT_STOP`: 调用 `StopRun()`

---

#### 5.1.3 ModeSelecter（模式选择对话框）
- **继承**: `public CMzWndEx`
- **定义位置**: [ModeSelecter.h#L9-L23](file:///workspace/FingerMill/ModeSelecter.h#L9-L23)
- **成员变量**:
  - `m_btn_no` / `m_btn_free` / `m_btn_walk` / `m_btn_run`: 四个无框图像按钮
  - `BackGround`: 背景图
- **核心方法**:

##### `BOOL OnInitDialog()` [ModeSelecter.cpp#L13-L57](file:///workspace/FingerMill/ModeSelecter.cpp#L13-L57)
初始化模式选择界面：
- 加载背景图 `select_mode.bmp`
- 放置4个无框按钮（MZC_BUTTON_LINE_NONE）：
  - 返回按钮：坐标(33,611) → ID: MZ_IDC_BUT_NO_MODE
  - 自由练习：坐标(336,142) → ID: MZ_IDC_BUT_FREE_MODE
  - 30秒竞走：坐标(336,268) → ID: MZ_IDC_BUT_WALK_MODE
  - 龟兔赛跑：坐标(336,395) → ID: MZ_IDC_BUT_RUN_MODE

##### `void OnMzCommand(WPARAM, LPARAM)` [ModeSelecter.cpp#L60-L78](file:///workspace/FingerMill/ModeSelecter.cpp#L60-L78)
返回选择结果：
- NO_MODE → `EndModal(0)` (取消)
- FREE_MODE → `EndModal(1)` (模式1)
- WALK_MODE → `EndModal(2)` (模式2)
- RUN_MODE → `EndModal(3)` (模式3)

---

#### 5.1.4 Common（工具类）
- **定义位置**: [Common.h#L4-L10](file:///workspace/FingerMill/Common.h#L4-L10)
- **静态方法**:

##### `static CMzString GetProgramDir()` [Common.cpp#L14-L28](file:///workspace/FingerMill/Common.cpp#L14-L28)
获取程序所在目录路径：
- 调用 `GetModuleFileName(NULL, ...)` 获取完整EXE路径
- 使用 `_tcsrchr` 查找最后一个反斜杠 `\`
- 截断文件名部分，仅保留目录路径（带末尾反斜杠）

---

#### 5.1.5 FingerMill（占位类）
- **定义位置**: [FingerMill.h#L53-L59](file:///workspace/FingerMill/FingerMill.h#L53-L59)
- **说明**: 仅包含构造/析构函数声明，实际未在代码中使用，可能为早期设计遗留

---

### 5.2 全局函数与线程

#### `DWORD WINAPI CountTime(LPVOID)` [FingerMill.cpp#L45-L77](file:///workspace/FingerMill/FingerMill.cpp#L45-L77)
**总时间统计线程**（每秒执行一次）：
- `Sleep(1000)` → `time++`
- 计算平均速度：`speed = lenght / time / 2`
- 更新时间显示格式：`"分   秒"`（如 `"1   23"` 表示1分23秒）
- 更新平均速度显示（米/分）：`speed * 3 / 10`
- **模式2处理**：更新进度条宽度，达到30秒时自动 `StopRun()`
- **模式3处理**：达到关卡时间时自动 `StopRun()`

#### `DWORD WINAPI CountNowTime(LPVOID)` [FingerMill.cpp#L80-L94](file:///workspace/FingerMill/FingerMill.cpp#L80-L94)
**即时速度计算线程**（每800ms执行一次）：
- 时间间隔：`GAME_SPEED_BETWEEN_TIME = 800ms`
- 计算即时速度：`nowspeed = (lenght - nowlenght) * 1000 / 800 / 2`
- 更新 `nowlenght = lenght`（保存当前距离供下次计算）
- 更新即时速度UI显示

#### `void StopRun()` [FingerMill.cpp#L38-L41](file:///workspace/FingerMill/FingerMill.cpp#L38-L41)
停止游戏运行：
- 设置 `counttime = false`（两线程循环条件，将自然退出）
- 设置 `isStop = true`（触摸消息将被忽略）

---

### 5.3 全局变量

| 变量名 | 类型 | 说明 |
|-------|------|------|
| `GameMode` | int | 当前游戏模式：1=自由，2=竞走，3=龟兔 |
| `rcWork` | RECT | 屏幕工作区（全局副本） |
| `AppPath` | CMzString | 程序目录路径 |
| `skip` | int | 累计步数 |
| `lenght` | int | 累计距离（像素单位） |
| `speed` | int | 平均速度（内部单位） |
| `time` | int | 用时（秒） |
| `counttime` | bool | 计时线程运行标志 |
| `isStop` | bool | 游戏是否停止（忽略触摸） |
| `nowlenght` | int | 即时速度计算用：上次采样时的距离 |
| `nowspeed` | int | 即时速度（内部单位） |
| `oldlen` | int | 上一步后的距离（步伐检测用） |
| `m_len/m_speed/m_nowspeed/m_skip/m_time` | UiStatic | 5个数据显示控件 |
| `Bar/FullBar` | UiPicture | 进度条控件 |
| `all_gk` | `vector<GKData>` | 所有关卡数据 |
| `gk_no` | int | 当前关卡号 |
| `now_gk` | GKData | 当前关卡数据 |
| `hCountTimeThread` / `hCountNowTimeThread` | HANDLE | 两个计时线程句柄 |

---

### 5.4 数据结构

#### `_GKData`（关卡数据结构）[FingerMill.h#L45-L50](file:///workspace/FingerMill/FingerMill.h#L45-L50)
```cpp
typedef struct _GKData {
    CMzStringW name;   // 关卡名字（如"乌龟"、"小鸟"等）
    int time;          // 关卡总时间（秒）
    int leng;          // 关卡总距离
} GKData, *PGKData;
```

---

## 6. 游戏模式与规则

### 6.1 三种游戏模式

| 模式编号 | 模式名称 | 规则说明 |
|---------|---------|---------|
| **1** | 自由练习模式 | 无时间限制，无进度条，可无限时练习 |
| **2** | 30秒竞走模式 | 固定30秒倒计时，顶部显示进度条，时间到自动停止 |
| **3** | 龟兔赛跑模式 | 按关卡配置运行（time/leng），达到关卡时间自动停止。预置9个关卡对手：乌龟、小鸟、老鼠、小白兔等 |

### 6.2 触摸检测区域

```
屏幕坐标系 (480×720 M8竖屏)
┌──────────────────────────────────┐ 0
│  标题/进度条/按钮区域 (y < 300)  │
│  （触摸无效，忽略）              │
├──────────────────────────────────┤ 300
│                                  │
│    ★ 有效跑步区域 ★             │
│    x ∈ [90, 390]                 │
│    y ∈ [300, 屏幕底部]           │
│                                  │
│    （手指在此区域上下滑动）      │
│                                  │
└──────────────────────────────────┘ 720
90                               390
```

### 6.3 步伐检测参数

| 宏定义 | 值 | 含义 |
|-------|-----|------|
| `GAME_ONE_SKIP_UP_DOWN_MIN_LEG` | 130 | 前后脚Y坐标至少相差130像素，才算一步 |
| `GAME_ONE_SKIP_MIN_LEG` | 60 | 距离累计至少增加60像素，才算有效步 |
| `GAME_TWO_SKIP_BETWEEN_MAX_LEG` | 50 | 两次相邻触摸的Y差≤50像素时，累加到距离 |
| `GAME_SPEED_BETWEEN_TIME` | 800 | 即时速度计算时间间隔（毫秒） |
| `GAME_MAX_TIME` | 30 | 模式2的总时间（秒） |

### 6.4 单位换算规则
- 内部距离单位：**像素（pixel）**
- 显示距离（米）：`lenght / 200`
- 显示速度（米/分）：`内部速度 * 3 / 10`
  - 平均速度内部值：`lenght / time / 2`
  - 即时速度内部值：`Δlenght * 1000 / Δms / 2`

---

## 7. 依赖关系

### 7.1 外部依赖库

| 库名称 | 类型 | 说明 |
|-------|------|------|
| **mzfc.lib** | 静态链接库 | 魅族M8基础类库，提供CMzApp/CMzWndEx/Ui*控件等 |
| **PlatformApi.lib** | 静态链接库 | 平台API，提供触摸通知 `RegisterTouchNotifyEx`/`GetTouchRawData` 等 |
| **mzfc_inc.h** | 头文件 | MZFC框架主头文件 |
| **TouchNotifyApi.h** | 头文件 | 触摸通知API声明 |
| **ShellNotifyMsg.h** | 头文件 | Shell通知消息定义 |
| **pm.h** | 头文件 | 电源管理API（SetPowerRequirement） |

### 7.2 系统依赖

| 依赖项 | 版本要求 | 说明 |
|-------|---------|------|
| **Windows CE** | 6.00 | 链接器选项 `/subsystem:windowsce,6.00` |
| **CPU架构** | ARMV4I | ARMv4 指令集 |
| **COM** | COINIT_MULTITHREADED | 多线程套间初始化（CoInitializeEx） |
| **Unicode** | 是 | 预定义 `_UNICODE;UNICODE`，宽字符字符串 |

### 7.3 编译依赖（预处理宏）

**Debug 配置**:
```
_DEBUG;_WIN32_WCE=$(CEVER);UNDER_CE;WINCE;DEBUG;_WINDOWS;$(ARCHFAM);$(_ARCHFAM_);_UNICODE;UNICODE
```

**Release 配置**:
```
NDEBUG;_WIN32_WCE=$(CEVER);UNDER_CE;WINCE;_WINDOWS;$(ARCHFAM);$(_ARCHFAM_);_UNICODE;UNICODE
```

---

## 8. 项目运行方式

### 8.1 开发环境要求

| 软件 | 版本 | 说明 |
|-----|------|------|
| Microsoft Visual Studio | 2008 | 解决方案格式 Version 10.00 |
| M8SDK | 配套安装 | 提供 ARMV4I 平台工具链、MZFC库、PlatformApi库 |
| 魅族M8手机 / 模拟器 | WinCE 6.0 | 运行调试目标设备 |

### 8.2 编译步骤

1. **打开解决方案**: 双击 `FingerMill.sln` 启动 VS2008
2. **选择配置**: 
   - 平台：`M8SDK (ARMV4I)`
   - 配置：`Debug` 或 `Release`
3. **生成项目**: 
   - 菜单：生成 → 生成解决方案（F7）
   - 或命令行：`devenv FingerMill.sln /Build "Release|M8SDK (ARMV4I)"`
4. **输出文件**:
   - Debug: `/workspace/FingerMill/M8SDK (ARMV4I)/Debug/FingerMill.exe`
   - Release: `/workspace/FingerMill/M8SDK (ARMV4I)/Release/FingerMill.exe`

### 8.3 部署与运行

1. 将以下文件复制到M8手机同一目录：
   - `FingerMill.exe`（可执行文件）
   - `Resources/` 目录下所有图片资源（需与exe同目录或正确相对路径）
2. 在M8文件管理器中点击 `FingerMill.exe` 启动
3. **启动流程**:
   ```
   CTouchApp::Init()
     → CoInitializeEx()            COM初始化
     → SetPowerRequirement()       禁用锁屏/背光关闭
     → 初始化all_gk关卡数据
     → m_MainWnd.Create()          创建主窗口
       → CTouchMainWnd::OnInitDialog()
         → 创建所有UI控件
         → ChangeMode(GameMode=1)  默认自由模式
         → Reset()                 数据归零
         → RegisterTouchNotifyEx() 注册触摸监听
     → m_MainWnd.Show()            显示窗口
   ```

### 8.4 操作说明

| 操作 | 说明 |
|-----|------|
| **手指上下滑动** | 在屏幕下方有效区域（90≤x≤390, y≥300）上下滑动模拟跑步 |
| **左上角模式按钮** | 打开模式选择对话框，切换三种游戏模式 |
| **右上角排行榜按钮** | 按钮UI已创建，但功能未实现（点击无响应） |
| **左下角重置按钮** | 重置所有游戏数据，停止计时线程 |
| **右下角停止按钮** | 停止当前游戏，忽略后续触摸输入 |

---

## 9. 核心算法与流程

### 9.1 步伐检测算法

**输入**: 每次触摸事件的Y坐标 `y`，上一次Y坐标 `old_y`

**处理流程**:
```
每次触摸事件 MZ_TOUCH:
  │
  ├─ 检查 isStop == true ? ──是──→ return 0 (忽略)
  │
  ├─ 检查 x∈[90,390] && y≥300 ? ──否──→ return 0 (忽略)
  │
  ├─ 计算 sublen = y - old_y  (当前触摸相对上次的Y偏移)
  │
  ├─ 判断是否为"有效一步"：
  │   (old_y - y ≥ 130  &&  lenght - oldlen ≥ 60)  OR  skip == 0
  │   │
  │   ├─ 是（新的一步）：
  │   │   ├─ 若是第一步 (skip==0) → StartRun() 启动计时线程
  │   │   ├─ skip++
  │   │   ├─ oldlen = lenght  (保存当前距离为这步的起点)
  │   │   └─ 更新步数显示
  │   │
  │   └─ 否（累加距离）：
  │       ├─ 若 0 < sublen ≤ 50：
  │       │   ├─ lenght += sublen  (累加正向移动距离)
  │       │   ├─ 更新距离显示 (lenght/200 米)
  │       │   └─ 切换动画帧：Run_1↔Run_2
  │       └─ 否则（反向或跳变过大）：忽略
  │
  └─ old_y = y  (保存当前Y供下次比较)
```

**算法设计意图**:
- `old_y - y ≥ 130`: 检测一次完整的"抬脚-落脚"周期（脚从上往下划130px以上）
- `lenght - oldlen ≥ 60`: 确保每一步至少有60px的实际距离增量，避免抖动误判
- `0 < sublen ≤ 50`: 平滑累加连续小幅度滑动，过滤反向滑动和异常跳变

### 9.2 多线程同步模型

```
主线程 (UI + 触摸处理)
  │
  ├── 写入：lenght (距离累加)、old_y、oldlen、skip、isStop
  │
  ├── 创建 ──→ CountTime 线程 (Sleep 1000ms循环)
  │              读取：lenght、time、GameMode、now_gk
  │              写入：time++、speed、m_time、m_speed、FullBar进度
  │
  └── 创建 ──→ CountNowTime 线程 (Sleep 800ms循环)
                 读取：lenght、nowlenght
                 写入：nowspeed、nowlenght更新、m_nowspeed
```

**同步说明**:
- 项目未使用临界区/互斥锁保护共享变量（lenght/time等），存在潜在数据竞争风险
- 依赖Windows平台简单类型读写原子性，实际运行中未出现崩溃但非严格线程安全
- `Reset()` 通过 `WaitForSingleObject` 确保线程完全退出后再重置数据

---

## 10. UI资源说明

### 10.1 资源清单与用途

| 资源文件名 | 尺寸(参考) | 用途说明 | 加载位置 |
|-----------|-----------|---------|---------|
| `Main_bg.bmp` | 全屏 | 主界面背景图，包含跑步机外观、数据标签文字 | CTouchMainWnd::OnInitDialog |
| `select_mode.bmp` | 全屏 | 模式选择界面背景，包含三种模式标题说明图 | ModeSelecter::OnInitDialog |
| `Run_1.png` | 298×332? | 跑步动画帧1（跑步姿势A） | CTouchMainWnd::OnInitDialog / 动画切换 |
| `Run_2.png` | 298×332? | 跑步动画帧2（跑步姿势B） | 距离累加时切换 |
| `mode1_title.png` | 300×80 | 自由练习模式标题条 | ChangeMode(1) |
| `mode2_title.png` | 300×80 | 30秒竞走模式标题条 | ChangeMode(2) |
| `mode3_title.png` | 300×80 | 龟兔赛跑模式标题条 | ChangeMode(3) - 代码未加载 |
| `mode_1.png` | 90×90 | 模式选择按钮-正常态（左上角） | OnInitDialog 按钮normal态 |
| `mode_2.png` | 90×90 | 模式选择按钮-按下态 | OnInitDialog 按钮pressed态 |
| `score_1.png` | 90×90 | 排行榜按钮-正常态（右上角） | OnInitDialog 按钮normal态 |
| `score_2.png` | 90×90 | 排行榜按钮-按下态 | OnInitDialog 按钮pressed态 |
| `bank_bar.png` | 300×20 | 进度条背景槽 | 代码已注释，未实际使用 |
| `full_bar.png` | 可变宽度 | 进度条填充（从左到右拉伸） | ChangeMode(2) / CountTime线程 |
| `but_push.png` | - | 按钮按下态资源 | 未在代码中引用 |
| `a2.png` | - | 辅助图片 | 未在代码中引用 |

### 10.2 UI控件布局（M8竖屏480×720参考）

```
┌─────────────────────────────────────────────────┐ 0
│ [mode_1](0,0)90x90    modeN_title 300x80   [score_1]│ (390,0)90x90
│                     (90,0)─(390,80)              │
├─────────────────────────────────────────────────┤ 80
│ [重置](0,80)120x80           进度条y=52 [停止]  │ (360,80)120x80
│                          FullBar(90,52)w=0~300   │
├─────────────────────────────────────────────────┤ 160
│              数据面板区域                        │
│   步数: [skip]     平均速度: [speed]             │
│   距离: [len]      即时速度: [nowspeed]          │
│   用时: [time 分 秒]                              │
├─────────────────────────────────────────────────┤ 300
│                                                 │
│           ★ 有效触摸区域（跑步带）★             │
│           x: 90 ~ 390                           │
│           y: 300 ~ 637                          │
│                                                 │
│              AnimoRun (90,305) 298x332          │
│              跑步人物动画显示                    │
│                                                 │
└─────────────────────────────────────────────────┘ 720
```

### 10.3 设计文件（源文件）

| 文件名 | 格式 | 说明 |
|-------|------|------|
| `字幅.psd` | Photoshop | 标题文字设计源文件 |
| `按钮.psd` | Photoshop | 按钮UI设计源文件 |
| `跑步机.psd` | Photoshop | 跑步机界面设计源文件 |
| `游戏模式.doc` | Word文档 | 游戏模式策划文档（未读取，可补充查阅） |

---

## 附录A：控件ID常量定义

| ID常量 | 值 | 所属类 | 用途 |
|-------|-----|-------|------|
| `MZ_IDC_BUT_RESET` | 101 | CTouchMainWnd | 重置按钮 |
| `MZ_IDC_BUT_EXIT` | 102 | CTouchMainWnd | 退出按钮（已注释） |
| `MZ_IDC_BUT_STOP` | 103 | CTouchMainWnd | 停止按钮 |
| `MZ_IDC_BUT_SELECT_MODE` | 104 | CTouchMainWnd | 模式选择按钮 |
| `MZ_IDC_BUT_HIGHT_SCORE` | 105 | CTouchMainWnd | 排行榜按钮 |
| `MZ_TOUCH` | 110 | CTouchMainWnd | 触摸通知消息ID |
| `MZ_IDC_BUT_NO_MODE` | 201 | ModeSelecter | 返回/取消按钮 |
| `MZ_IDC_BUT_FREE_MODE` | 202 | ModeSelecter | 自由练习模式 |
| `MZ_IDC_BUT_WALK_MODE` | 203 | ModeSelecter | 30秒竞走模式 |
| `MZ_IDC_BUT_RUN_MODE` | 204 | ModeSelecter | 龟兔赛跑模式 |

---

## 附录B：已知遗留问题与改进点

1. **排行榜功能未实现**: `MZ_IDC_BUT_HIGHT_SCORE` 按钮已创建UI，但无对应处理逻辑
2. **龟兔赛跑模式不完整**: `ChangeMode(3)` 未完整实现，未加载mode3_title.png和进度条
3. **关卡系统未启用**: `all_gk` 初始化了9个关卡，但选择关卡/闯关逻辑未实现
4. **线程安全问题**: 多线程共享变量（lenght/time等）未使用同步原语保护
5. **资源路径硬编码**: 图片资源名直接硬编码在代码中，未集中管理
6. **FingerMill类未使用**: 头文件中声明的 `FingerMill` 类未被任何代码实例化
7. **退出按钮注释**: `m_btn_exit` 相关代码被注释掉，无正式退出入口
8. **内存泄漏**: `ImagingHelper*` 对象用 `new` 创建后未 `delete`（MZFC可能内部管理）

---

*文档生成时间: 2026-08-16*
*基于代码提交版本: workspace 当前状态*
