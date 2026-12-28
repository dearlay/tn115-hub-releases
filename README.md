# TN115 Hub · 公开测试版

TG 频道资源聚合、内置在线播放器与网盘转存管理工具（Docker 部署，自托管）。

> 当前为 **v2.10.3 公开测试版**，仅用于功能体验与问题收集（不公开源码）。

公开测试版，全部功能免费开放体验。

## 核心功能

- **多频道资源聚合**：支持 TG 频道自动增量同步、手动刷新、推广/广告消息过滤与检索。
- **内置在线播放器**：桌面端与手机端自适应，打开详情自动加载，支持 fMP4 HLS 兼容转码（适配 iOS Safari / 移动端）、竖屏全屏与画质增强。
- **网盘转存与批量导入**：支持绑定 115 网盘账号、单条与批量链接入库队列、实时进度心跳与失败重试。
- **安全与隐私**：支持访问密码门禁、API ID / 手机号接口脱敏、凭据加密存储于本地数据卷。
- **光鸭网盘接口**：ED2K / 磁力链接云添加落盘后，经 CD2 秒存进 115。
- **PikPak 秒传链**：存入 PikPak 后秒传 115，不占 115 离线配额。

## 快速部署（Docker Compose）

### 前置说明：网络代理

公开测试版镜像**不内置任何代理内核**。如果你的服务器无法直连 Telegram，请自备外部 SOCKS5 / HTTP 代理，并在 `.env` 中填写 `TG_PROXY_URL`。

### 部署步骤

1. 下载本仓库中的 `docker-compose.yml` 与 `.env.example`：

```bash
mkdir -p tn115-hub && cd tn115-hub
curl -fsSLO https://raw.githubusercontent.com/dearlay/tn115-hub-releases/main/docker-compose.yml
curl -fsSLO https://raw.githubusercontent.com/dearlay/tn115-hub-releases/main/.env.example
cp .env.example .env
```

2. 编辑 `.env`，至少修改 `APP_PASSWORD`（如需代理，填写 `TG_PROXY_URL`）：

```env
APP_PORT=8686
APP_PASSWORD=请替换为强密码
# 如需代理访问 Telegram，示例：
# TG_PROXY_URL=socks5://192.168.1.10:7890
# TG_PROXY_URL=http://192.168.1.10:8080
```

3. 加载镜像并启动（若使用 Release 离线镜像包）：

```bash
# 方式 A：从 GHCR 拉取（若仓库已开放公开镜像）
docker compose pull && docker compose up -d

# 方式 B：从 GitHub Release 下载镜像归档后导入
sha256sum -c tn115-hub-v2.10.3-beta-amd64.tar.gz.sha256
docker load -i tn115-hub-v2.10.3-beta-amd64.tar.gz
docker compose up -d
```

4. 浏览器访问 `http://你的服务器IP:8686`，输入 `APP_PASSWORD` 登录后，在右上角「设置」中完成 Telegram 登录与 115 网盘绑定。

5. 健康检查：

```bash
curl http://127.0.0.1:8686/healthz
```

## 已知限制（v2.10.3-beta）

- 公开测试版仅提供 `linux/amd64` 镜像。
- 镜像不内置代理内核，需通过 `TG_PROXY_URL` 使用外部代理。
- 部分高码率/特殊编码视频在软解环境下首帧可能较慢，依赖宿主机 CPU 性能。
- 测试版接口与数据结构在正式版前仍可能调整，升级前请备份 `./data` 目录。

## 反馈方式与脱敏提醒

请在 [Issues](https://github.com/dearlay/tn115-hub-releases/issues) 中使用对应模板提交 Bug 报告或功能建议。

> **重要提醒**：提交日志、截图或配置前，请务必移除或打码以下敏感信息：
> `APP_PASSWORD`、115 Cookie、Telegram `API_ID` / `API_HASH` / `Session`、手机号、代理地址中的用户名密码与公网域名。

## 贡献者

<table>
<tr>
<td align="center" width="50%">
<img src="muse-avatar.webp" width="80" alt="Muse"><br>
<strong>Muse</strong><br>
软件开发主管与 bug 负责人：需求与验收、脱敏审计、发布把关
</td>
<td align="center" width="50%">
<img src="antigravity-avatar.svg" width="80" alt="反重力（Google Antigravity）"><br>
<strong>反重力（Google Antigravity）</strong><br>
主力开发：功能实现、编译去痕、构建与发布
</td>
</tr>
</table>
