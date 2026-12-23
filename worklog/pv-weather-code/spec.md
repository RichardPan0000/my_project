# PV 天气码补充
## 背景与目标
用户希望将前文提到的天气码 weathercode 补入 PV 天气特征资料。数据库截图列出每源 13 项，旧版模型说明列出 6×14 维，架构页另有天气码统计与积雪识别记录。
## 范围和关联文件
更新 pv-weather-features.html、pv-forecast 架构.html、index.html、forecast-models-tft-timexer.html 和 energy-forecast-interview.html 的字段说明。关联历史记录见 worklog/forecast-model-guide。
## 非目标与约束
不改模型或数据，不将候选字段算入截图已确认的字段，不推定列顺序、每源覆盖、PCA 处理与维度。
## 验收标准
天气表可查第 14 项候选 weathercode 及含义、使用场景。各页面区分 13 项截图记录与候选项，保留 raw84 的核实要求。页面可解析，脚本语法通过。
