# 更新记录

## 0.1.0 · 2026-10-04

第一个公开版本。

让 AI 伴侣独自去世界上某个真实的地方走几轮，回来时带一篇自己写的游记和一样自己挑的东西；每次偏航成为路书地图上的一站。MCP 工具（`start_drift`、`drift_act`、`finish_drift`、`abandon_drift`、`drift_status`、`read_drifts`）与一页静态路书在同一个服务里，支持 stdio 与 HTTP；场景引擎可走 Claude 订阅（`claude-cli`）、Anthropic API，或不接模型（由伴侣自己讲述，引擎只备维基导游与维基百科资料）。路书地图可拖动、双指或滚轮缩放，「看全部」框住去过的每一站。附 Dockerfile，适合 VPS 部署。
