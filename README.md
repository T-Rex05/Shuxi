「数析」智能数据分析平台
技术栈：Python / LangChain Agent / 通义千问 / Streamlit / Pandas / Matplotlib
项目描述：
基于 LangChain Agent + 通义千问大模型构建的企业级智能数据分析平台。用户上传 CSV 数据后，通过自然语言描述分析需求，系统自动完成数据提取、统计分析、可视化图表生成及分析报告导出，支持多步推理、工具治理和人机协同审核。
核心职责与成果：
• 基于 LangChain Agent 框架设计 ReAct（Reasoning + Acting）推理循环，实现自然语言 → 结构化分析计划 → 多工具链式调用的自动化数据分析流程，支持 schema 检查、指标计算、图表生成等 6 类预定义工具
• 设计三级容错 JSON 解析策略（直接解析 → 正则提取 → 兜底文本）+ Prompt 四重约束（角色定位 / 上下文注入 / 格式约束 / Few-shot 示例），将大模型结构化输出成功率从 ~60% 提升至 ~95%
• 实现工具白名单 + 参数校验 + 输入注入检测机制，拦截 import / exec / os.system 等危险指令，杜绝 LLM 执行任意代码的安全风险
• 引入 Human-in-the-Loop 审核机制，Agent 生成计划后自动评估风险等级，高风险操作（全量导出、敏感字段访问）需人工确认，拒绝后工具链不执行并写入审计日志
• 设计全链路 Trace 机制（trace_id → query → plan → 工具调用链 → 耗时），支持按 trace_id 回放分析过程，线上问题定位效率提升 80%
• 设计统一 JSON Schema 响应协议（answer / table / bar / line / scatter），前端根据字段类型自适应渲染，支持一维 / 二维数据格式自动转换
• 使用 Streamlit 构建数据分析工作台，实现 CSV 上传 → 自然语言交互 → 图表展示 → 报告下载的完整闭环