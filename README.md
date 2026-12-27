# CATIA ToolHub / CATIA 抚星工具箱

<p align="center">
  <a href="#中文">中文</a> · <a href="#english">English</a>
</p>

<a id="中文"></a>
<details open>
<summary><strong>中文 / Chinese</strong></summary>

# CATIA 抚星工具箱 (CatiaToolHub V2)

> 一款面向 CATIA V5 工程师的桌面效率插件，集成十余项实用功能于统一界面，覆盖**建模 → 装配 → 工程图 → 报告导出**全流程。

> 克隆/下载后双击 `CatiaToolHub.exe` 使用，无需安装。支持 CATIA V5 R21（2017）至 R33（2023）的 P3 系列版本。

---

## ✨ 项目简介

CATIA 抚星工具箱是一款运行于 Windows 平台的 WPF 桌面应用，通过 COM 接口与 CATIA V5 深度集成。它将工程师日常工作中高频、重复且容易出错的操作——批量出图、干涉检查、爆炸图生成、物料清单导出等——封装为一键化、可配置的工具，帮助工程师摆脱繁琐的手动操作，专注于设计本身。

### 🎯 核心优势

- **统一入口**：所有功能模块集中在一个界面，无需在 CATIA 工作台之间反复切换命令
- **批量自动化**：支持多文件、多组件批处理，快速完成原本耗时的工作
- **智能且可配置**：一键运行，也可根据项目规范调整参数
- **不侵入原始设计**：通过 CATIA 原生 API 操作，不修改零件历史，不破坏参数化

---

## 🧰 功能一览

### 1. 📐 自动投图 (Auto CATDrawing)

自动为装配体或零件生成二维工程图，支持主视图、左视图、俯视图、剖视图等组合，以及第一角法或第三角法投影。可自动添加尺寸标注和物料清单，并批量保存为 PDF。

**适用场景**：项目交付前快速生成整套工程图。

### 2. 🔄 CAD 属性桥接 (CAD Attribute Bridge)

在 CATIA、SolidWorks 和 Excel 之间桥接零部件自定义属性，如材料、重量、图号和版本号。支持批量读取、批量写入和模板导出。

**适用场景**：多 CAD 软件协作，或使用 Excel 统一管理零部件属性。

### 3. 🎨 材质库管理器 (Material Library)

支持从 Adsklib、Mtl、OBJ、MAX、Blender、SolidWorks、CSV/Excel 等格式导入物理和渲染属性，并一键写入 CATIA 文档。

**适用场景**：企业统一材质数据库或跨 CAD 软件复用材质库。

### 4. 📋 BOM 物料清单导出 (BOM Exporter)

一键提取装配体中每个零部件的 PartNumber、名称、数量、质量和自定义属性，并输出结构化 Excel BOM 表。

**适用场景**：采购清单、成本估算和项目文档归档。

### 5. 📦 包围盒分析 (Bounding Box)

计算选中零部件的三维包围盒尺寸（长、宽、高）和体积，用于包装评估、加工下料估算或装配空间分析。

**适用场景**：物流包装、钣金下料和装配空间校核。

### 6. ⚠️ 一键干涉检查 (Interference Check)

自动检查整个装配体，识别硬干涉和间隙不足，并高亮冲突部位、生成详细报告。

**适用场景**：设计评审前的自动化校核。

### 7. 💥 一键爆炸图 (Explosion Diagram)

流水线式生成爆炸图：计算装配体重心 → 按层壳算法生成布局 → 创建爆炸视图 → 创建球标 → 生成物料清单 → 导出 PDF 和 Excel。支持自定义爆炸间距、球标大小和视图比例。

**适用场景**：产品说明书、装配指导和市场宣传。

### 8. 📁 批量文件重命名 (File Rename)

基于查找替换、正则匹配和编号递增等规则批量重命名 CATPart、CATProduct、CATDrawing 等文件。

**适用场景**：统一交付命名规范或批量更新版本号。

### 9. 🔩 打孔工具 (Hole Drilling)

支持点选打孔、坐标批量导入、穿透孔、孔中孔复制，以及沉头孔、沉孔、锥孔和阶梯孔。支持修改现有孔特征和管理孔颜色。

**适用场景**：钣金件、支架、法兰等需要大量孔特征的零件。

### 10. 📏 自动标注 (Auto Annotation)

支持三维 FTA 标注和二维工程图标注。可自动创建标注集、形位公差、长度、直径、半径和角度标注，并内置去重算法。

**适用场景**：为大量零件或工程图快速添加完整标注。

### 11. 🛠️ 钣金智能展开与排样 (Sheet Metal Nesting)

自动识别钣金零件、计算展开形状（支持弯曲余量补偿）、智能排样，并生成排样图和切割清单。

**适用场景**：批量加工前的排样准备和板材利用率优化。

### 12. 🖼️ 装配批量投图 (Assembly Drawing)

一次选择多个装配文件，为每个装配体生成二维图纸，并批量保存到指定目录。

**适用场景**：大批量装配体出图交付。

### 13. 🖼️ 零件投图 (Part Drawing)

为单个 CATPart 快速生成标准工程图，自动生成三视图或剖视图，并支持比例和图纸格式自定义。

**适用场景**：快速为单个零件创建工程图。

### 14. 🔧 标准件智能装配 (Standard Parts)

内置螺栓、螺母、垫圈、轴承等国标标准件库。选择孔内壁和参考平面后，工具可识别孔的位置和方向，并自动插入、找孔和约束。

**适用场景**：装配体中批量插入标准紧固件。

### 15. ⚙️ 参数化模型生成器 (Model Generator)

支持生成深沟球轴承、L 型钢、U 型钢和齿轮齿条等常用机械零件，并可自定义关键尺寸和参数。

**适用场景**：快速插入标准件库中没有的参数化机械零件。

### 16. 🧪 杂项工具集 (Misc Tools)

- 随机着色：为装配体中的零件自动赋予不同颜色
- 点坐标导出：提取几何元素的空间坐标
- 实体分割：按指定平面分割零件
- 焊接框生成：自动生成焊接框几何结构

---

## 💡 为什么选择 CATIA 抚星工具箱？

| 维度 | 手动操作 | 使用工具箱 |
|------|---------|-----------|
| 出图效率 | 每个装配体需 10~30 分钟 | 批量处理仅需数分钟 |
| 一致性 | 人工疏漏、标准不统一 | 模板和规则统一，结果可预期 |
| 出错率 | 手动约束和标注易出错 | 按算法执行，稳定可靠 |
| 学习成本 | CATIA 命令复杂 | 中文界面，所见即所得 |
| 流程覆盖 | 多工作台切换 | 建模、装配、出图、报告一站式完成 |

---

## 🚀 快速上手

1. 确保已安装 CATIA V5（建议 R21 或更高版本）
2. 运行 `CatiaToolHub.exe`（需 .NET Framework 4.0+）
3. 连接已打开的 CATIA 文档
4. 从左侧导航栏选择功能模块
5. 配置参数，点击执行并查看结果

---

## 📜 版权声明

**Copyright © 2026 CATIA 抚星工具箱 (CatiaToolHub V2)**

本软件及其所有功能模块的知识产权归原作者所有。未经作者书面许可，严禁复制、分发、修改、反编译、展示、表演、出版或出售本软件及其任何部分。

本软件按“现状”提供，不附带任何明示或暗示的担保。作者不对因使用本软件导致的任何直接或间接损失承担责任。

### 联系方式

- 📮 微信：`Reasonfool`
- 💬 欢迎反馈功能建议或 Bug 报告

---

*让工程师把时间花在真正重要的地方 ✨*

</details>

<a id="english"></a>
<details>
<summary><strong>English / 英文</strong></summary>

# CATIA ToolHub (CatiaToolHub V2)

> A desktop productivity toolkit for CATIA V5 engineers that combines more than ten practical tools in one interface, covering **modeling → assembly → drawings → report export**.

> Clone or download the package and double-click `CatiaToolHub.exe` to use it—no installation required. It supports CATIA V5 P3 releases from R21 (2017) through R33 (2023).

---

## ✨ Overview

CATIA ToolHub is a WPF desktop application for Windows that integrates with CATIA V5 through the COM interface. It packages frequent, repetitive, and error-prone engineering tasks—batch drawing creation, interference checks, explosion diagrams, BOM export, and more—into one-click, configurable tools so engineers can spend less time on manual work and more time on design.

### 🎯 Key Benefits

- **Unified entry point**: Keep all tools in one interface instead of switching CATIA workbench commands repeatedly
- **Batch automation**: Process multiple files and components efficiently
- **Smart and configurable**: Run with defaults or adjust parameters for project standards
- **Non-destructive workflow**: Use CATIA's native API without modifying feature history or breaking parametric relationships

---

## 🧰 Features

### 1. 📐 Auto CATDrawing

Automatically generates 2D drawings for assemblies or parts, with top, left, front, and section views. Supports first-angle and third-angle projection, dimensions, bills of materials, and batch PDF export.

**Use case**: Quickly produce complete drawing packages before project delivery.

### 2. 🔄 CAD Attribute Bridge

Reads and writes custom component attributes across CATIA, SolidWorks, and Excel, including material, weight, drawing number, and version.

**Use case**: Multi-CAD collaboration or Excel-based component attribute management.

### 3. 🎨 Material Library

Imports physical and rendering properties from Adsklib, Mtl, OBJ, MAX, Blender, SolidWorks, CSV/Excel, and other formats, then writes the organized library into CATIA.

**Use case**: Enterprise material databases or reuse across CAD applications.

### 4. 📋 BOM Exporter

Extracts PartNumber, name, quantity, mass, and custom attributes for every assembly component, then exports a structured Excel BOM.

**Use case**: Purchasing lists, cost estimates, and project document archiving.

### 5. 📦 Bounding Box

Calculates selected component dimensions (length, width, height) and volume for packaging, stock estimation, or assembly-space analysis.

**Use case**: Logistics packaging, sheet-metal stock estimation, and clearance checks.

### 6. ⚠️ Interference Check

Checks an entire assembly for hard clashes and insufficient clearances, highlights conflicting areas, and generates a detailed report.

**Use case**: Automated verification before design reviews.

### 7. 💥 Explosion Diagram

Provides a pipeline workflow: calculate the assembly center of gravity → generate an exploded layout → create an exploded view → add balloon numbers → generate the BOM → export PDF and Excel. Explosion spacing, balloon size, and view scale are configurable.

**Use case**: Product manuals, assembly instructions, and marketing illustrations.

### 8. 📁 Batch File Rename

Renames CATPart, CATProduct, CATDrawing, and other files in bulk using find-and-replace, regular expressions, or incremental numbering.

**Use case**: Standardize delivery names or update version numbers in bulk.

### 9. 🔩 Hole Drilling

Supports point selection, coordinate-imported batch drilling, through holes, hole replication, countersunk, counterbore, tapered, and step holes. Existing hole features and hole colors can also be modified.

**Use case**: Sheet-metal parts, brackets, flanges, and components requiring many holes.

### 10. 📏 Auto Annotation

Supports 3D FTA and 2D drawing annotations. It can create annotation sets and geometric tolerances, identify dimensions in drawing views, and remove duplicate annotations.

**Use case**: Quickly annotate many parts or drawing views.

### 11. 🛠️ Sheet Metal Nesting

Identifies sheet-metal parts, unfolds them with bend-allowance compensation, nests them intelligently, and generates layout drawings and cutting reports.

**Use case**: Batch preparation and material-utilization optimization.

### 12. 🖼️ Assembly Drawing

Creates 2D drawings for multiple assembly files and saves the batch output to a selected directory.

**Use case**: Large-volume assembly drawing delivery.

### 13. 🖼️ Part Drawing

Creates standard engineering drawings for a single CATPart, with automatic three-view or section-view layouts and configurable scale and drawing format.

**Use case**: Quickly create a drawing for one part.

### 14. 🔧 Standard Parts

Includes a library of Chinese National Standard bolts, nuts, washers, bearings, and other components. Select the hole wall and a reference plane; the tool identifies the position and direction, then inserts and constrains the standard part automatically.

**Use case**: Insert many standard fasteners into an assembly.

### 15. ⚙️ Model Generator

Generates parametric deep-groove ball bearings, L-shaped steel, U-shaped steel, and gear-rack models. Users can configure key dimensions and parameters.

**Use case**: Quickly create standard mechanical parts that are not present in an existing library.

### 16. 🧪 Miscellaneous Tools

- Random coloring for visual differentiation
- Point-coordinate export
- Solid splitting with a reference plane
- Welding-frame geometry generation

---

## 💡 Why CATIA ToolHub?

| Dimension | Manual workflow | With ToolHub |
|-----------|-----------------|--------------|
| Drawing speed | 10–30 minutes per assembly | Batch processing in a few minutes |
| Consistency | Manual omissions and inconsistent standards | Shared templates and rules with predictable results |
| Error risk | Manual constraints and annotations are error-prone | Algorithmic execution with reliable output |
| Learning cost | CATIA commands are complex | Chinese-language interface with a visual workflow |
| Process coverage | Constant workbench switching | Modeling, assembly, drawings, and reports in one place |

---

## 🚀 Quick Start

1. Install CATIA V5 (R21 or later is recommended)
2. Run `CatiaToolHub.exe` (.NET Framework 4.0+ is required)
3. Connect to an open CATIA document
4. Select a tool from the left navigation
5. Configure parameters, execute, and review the result

---

## 📜 Copyright

**Copyright © 2026 CATIA ToolHub (CatiaToolHub V2)**

All intellectual property rights for this software and its functional modules belong to the original author. Copying, distributing, modifying, reverse engineering, displaying, performing, publishing, or selling this software or any portion of it is strictly prohibited without written authorization.

The software is provided "as is," without warranties of any kind. The author is not liable for direct or indirect losses resulting from its use.

### Contact

- 📮 WeChat: `Reasonfool`
- 💬 Feedback and bug reports are welcome

---

*Let engineers spend their time on what matters most ✨*

</details>
