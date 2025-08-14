# InfraMind-MCP
InfraMind-MCP 是一个基于 Model Context Protocol (MCP) 的模块化集成平台，用于连接和调度多行业专业工具与协议，当前重点支持 市政工程设计院工具链 与 虚拟电厂协议栈，为工程设计、能源管理和跨领域协同提供智能化支撑。

🚀 项目定位
InfraMind-MCP 旨在构建一个行业无关、可扩展的 MCP 工具生态，通过统一的协议标准，将不同领域的软件、数据源、分析算法封装为可调用的 MCP 工具，让大模型与工程、能源领域的业务系统无缝协作。

一句话介绍：
一个跨行业的 MCP 工具集成平台，打通市政工程设计与虚拟电厂的数字化工作流。

📦 功能模块
1. 市政工程设计工具（Municipal Engineering Tools）
Revit / Civil 3D 构件清单导出与模型校核

AutoCAD 批量出图与图框规范化

结构分析（MIDAS / SAP2000）批处理与结果提取

GIS 制图与空间分析（ArcGIS / SuperMap）

OA / 项目管理系统 数据查询与进度分析

2. 虚拟电厂协议与工具（Virtual Power Plant Protocols）
市场类接口（日前市场、实时市场申报）

调度控制类接口（CPS终端、负荷控制）

数据监测与基线管理

辅助服务与需求响应交易流程

运行日志与性能分析

3. 通用支持模块（Common Utilities）
数据可视化（ECharts / Mapbox / Three.js）

Excel / CSV 批处理

RPA 自动化（GUI工具无API适配）

安全认证、权限与审计

🏗 技术架构
<img width="3840" height="2867" alt="Mermaid Chart - Create complex, visual diagrams with text  A smarter way of creating diagrams -2025-08-14-023807" src="https://github.com/user-attachments/assets/a798534f-02c8-469e-8850-da0a309c1b1e" />

📜 安全与合规
权限分级：支持角色化访问控制

调用审计：记录每次工具调用参数与结果摘要

离线模式：支持内网/无外网环境运行本地插件

数据隔离：敏感信息不出本地或指定安全域

📄 许可证
本项目基于 MIT License 开源。
