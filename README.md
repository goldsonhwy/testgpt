# qB-StatsHub

## Introduction
qB-StatsHub 是一个面向多节点 qBittorrent 的流量统计与监控面板，目标是让自建下载集群有一个统一、可追溯、可视化的运营视角。

## Features
- 多服务器管理：Web 界面动态添加/删除 qBitTorrent 节点，支持 IP/端口/用户名/密码/自定义标签配置。
- 节点连通性检测：自动测试连接并显示在线/离线状态，并记录最近一次检测时间。
- 实时监控面板：汇总所有节点的下载/上传速度、种子状态、磁盘使用情况，提供空间余量进度条。
- 统一跳转：点击节点可直接打开对应 qBittorrent Web UI。
- 流量统计与时段分析：支持 1/2/4/12/24 小时窗口以及按日/月累计统计。
- 安全与性能：登录密码保护、敏感信息加密存储、可配置轮询间隔（默认 10 分钟）。
- Docker 化：提供 docker-compose 一键部署。

## Screenshots
> 开发完成后补充界面截图。

## Installation
### Docker Compose (推荐)
> 待实现：提供 `docker-compose.yml` 与环境变量示例。

### 源码运行
> 待实现：提供前后端启动脚本与开发环境说明。

## Roadmap
- 流量超标告警与通知渠道（Webhook / 邮件 / Telegram）
- 自动限速切换策略
- 节点健康度评分与趋势分析
- 数据导出（CSV / JSON）

## Data Collection Logic
1. 每隔 1 小时读取一次 qBittorrent 的 `total_uploaded` / `total_downloaded`。
2. 计算当前值与上一次快照的差值，得到该小时增量。
3. 将增量写入数据库，供历史统计查询与图表展示。
4. 按日/月聚合生成统计报表。

## Security Notes
- 管理后台需启用登录密码或令牌访问。
- 节点密码仅在服务端存储，并通过加密字段或 KMS 保护。
- 所有外部请求建议使用 HTTPS 反向代理。
