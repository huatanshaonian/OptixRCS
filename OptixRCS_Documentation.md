# OptixRCS 项目使用与部署文档

## 一、 项目概述与使用范围 (Project Overview & Usage Scope)
**OptixRCS** 是一款基于 NVIDIA OptiX 框架和 SBR（弹跳射线，Shooting and Bouncing Rays）方法开发的高速雷达散射截面 (RCS, Radar Cross Section) 计算器。

**主要使用范围与优势：**
1. **超高速计算**：其计算速度极快，据称比开源 RCS 软件 RaytrAMP 快至少 50 倍。
2. **AI 合成数据生成**：特别适合为人工智能（如目标识别、雷达信号处理机器学习模型）快速且大批量地生成合成 RCS 训练数据。
3. **电磁散射仿真**：适用于需要评估复杂目标在不同姿态和频段下的高频电磁散射特性的研究与工程应用。

## 二、 部署需求 (Deployment Requirements)

由于该项目深度依赖 NVIDIA 的 OptiX 光线追踪引擎以及 CUDA 框架，其运行和编译对软硬件环境有明确的要求：

### 1. 硬件需求 (Hardware Requirements)
* **GPU**: 必须配备支持 **NVIDIA OptiX** 的显卡 (如 RTX 系列)。源码中注释提到 RTX 3060 6GB 级别的显存可处理的 max dimension 约为 20000。
* **CPU & 内存**: 无特殊极高要求，但为匹配 GPU 处理速度，建议配备主流配置。

### 2. 软件与编译需求 (Software & Compilation Requirements)
* **操作系统**: Windows (项目中包含大量 Windows 环境路径硬编码如 `C://development//...` ) 或 Linux。
* **CUDA Toolkit**: 必须安装 **CUDA 10.0** (`find_package(CUDA 10.0 REQUIRED)`) 及对应版本的驱动程序。
* **NVIDIA OptiX SDK**: 需要安装配套的 OptiX SDK 并在 CMake 中配置其路径。
* **CMake**: 版本需大于等于 **3.7**。
* **C++ 编译器**: 需要支持 **C++11** 标准的编译器（如 MSVC 对于 Windows，或 GCC/Clang 对于 Linux）。

### 3. 第三方依赖 (Third-Party Dependencies)
* **nlohmann/json**: 用于解析 JSON 格式的配置文件。
* **GLFW / ImGui**: （在自带的第三方库中），用于图形化界面的可视化和展示。
* **sutil**: OptiX SDK 附带的示例工具库。

---

## 三、 输入格式与运行方式 (Input Formats & Execution)

程序的入口支持通过命令行参数传入配置文件（JSON格式）的路径。如果未指定，默认使用代码中硬编码的路径。

### 1. 命令行运行方式
编译后会生成可执行文件（例如 `ExtremeSpeedBranch.exe` 或 `RcsSpeedBranch.exe`）。
运行示例：
```bash
ExtremeSpeedBranch.exe path/to/your/config.json
```

### 2. 配置文件格式 (JSON Configuration)
程序使用 JSON 文件（如 `config.json`）作为主要输入配置，典型的配置字段及其含义如下（基于 `runner.py` 与 `main.cpp` 分析）：

```json
{
    "is_debug": false,               // 是否开启 Debug 模式
    "center_relocate": false,        // 是否将目标模型中心重定位到原点
    "rays_per_wavelength": 10,       // 每个波长的射线密度（直接影响精度和速度）
    "trace_depth": 10,               // 射线最大追踪深度（最大弹射/反射次数）
    "freq": 3000000000.0,            // 雷达频率 (Hz) (示例: 3E9 = 3GHz)
    "reflectance": 1.0,              // 表面反射率

    // 雷达观测角度 (方位角 Phi 和 俯仰角 Theta)
    "phi_start": 0,                  // Phi 起始角度 (度)
    "phi_end": 90,                   // Phi 结束角度 (度)
    "phi_interval": 5,               // Phi 扫描间隔步长 (度)

    "theta_start": 90,               // Theta 起始角度 (度)
    "theta_end": 90,                 // Theta 结束角度 (度)
    "theta_interval": 1,             // Theta 扫描间隔步长 (度)

    "polarization": "HH",            // 极化方式 (如: "HH", "VV")

    "model_file": "path/to/model.obj", // 目标 3D 模型文件路径 (OBJ 格式)
    "csv_file": "path/to/output.csv"   // RCS 计算结果输出文件路径 (CSV 格式)
}
```

### 3. 目标模型格式 (Target Model Format)
* 程序主要读取标准的 **.obj** (Wavefront OBJ) 格式的 3D 模型文件（例如 `corner_reflector.obj`, `a380.obj` 等）作为雷达散射目标。

---

## 四、 输出格式 (Output Formats)

* **CSV 数据文件**: 计算完成后的 RCS 数据会被输出为 `.csv` 文件（通过 `csv_file` 参数指定）。CSV 格式便于导入到 Python (如 Pandas)、MATLAB 等工具中进行后续的图表绘制与分析。
* **日志输出**: 程序在执行过程中会在标准输出（终端）打印进度和状态信息。

## 五、 测试与脚本辅助
项目中包含了丰富的 Python (`.py`) 脚本和 Jupyter Notebook (`.ipynb`) 文件（位于 `test/`, `depth_test/`, `time_test/` 等目录下），这些脚本提供了一个名为 `Runner` 的 Python 类，用于方便地：
1. 使用 Python 代码批量生成 `config.json`。
2. 自动调用编译好的 `.exe` 程序执行仿真计算。
3. 这些脚本大量使用了绝对路径硬编码 (如 `C://development//optix//OptixRCS//...`)，在其他机器上部署使用时，需要修改这些 Python 脚本和 `main.cpp` 中的默认路径。