# 部署变更记录

## 2026-12-23：限制容器 CPU 与内存

- 影响机器：`chat-home-server`，Compose 项目 `chat-web-service`。
- 关联版本：仅部署配置变更，业务镜像和 `package.json` 版本不变。
- 变更内容：`deploy/compose.yml` 为 `chat-web-auth-service` 增加 `mem_limit: 512m`、`memswap_limit: 512m`、`cpus: '0.50'`，限制容器 CPU 和内存峰值，并将交换空间上限与物理内存上限设为一致。
- 机器侧操作：已同步 `/opt/chat-web-auth-service/compose.yml`，并通过 `docker update` 将相同限制即时应用到运行中的容器，无需重启或重建。
- GitHub Actions 同步：更新 `.github/workflows/deployment-files.b64` 中的 `compose.yml` 快照，确保流水线发布同一组资源限制。
- 验证命令：`docker inspect chat-web-auth-service` 的 `HostConfig.NanoCpus`、`Memory`、`MemorySwap` 与 Compose 一致；容器健康状态为 `healthy`，`/health/live` 返回 200。
- 回滚方法：删除上述三项资源限制并同步部署目录，执行 `docker compose -f /opt/chat-web-auth-service/compose.yml up -d --no-deps` 重建容器。

## 2026-11-15：客户身份接口返回完整资料

- 影响机器：`chat-home-server`。
- 变更内容：CRM、SRM 客户的 `GET /api/auth/token/resolve` 和登录响应返回客户表字段，包括头像，不返回密码哈希。
- 依赖：`tb_crm_user.avatar`、`tb_srm_user.avatar` 已存在。
- 验证命令：客户登录后 `GET /api/auth/token/resolve` 包含 `avatar`、`phone`、`status` 等字段。
- 回滚方法：回退 Auth 镜像。

## 2026-11-08：CRM 与 SRM 客户登录

- 影响机器：`chat-home-server`。
- 依赖：`@wlisfes/chat-web-base-schema@1.7.37`；CRM、SRM 先完成部署，以便 `tb_crm_user.password`、`tb_srm_user.password` 已存在。
- 变更内容：新增客户邮箱密码登录，以及 CRM 自助注册。Auth 额外读取 `database.chat-web-crm` 与 `database.chat-web-srm`。
- 机器侧操作：在 Nacos `chat-web-auth-service.yaml` 增加上述两个数据库节点，主机、账号与 CRM、SRM 服务生产配置一致。不修改 JWT issuer 与会话前缀，存量管理端令牌不受影响。
- 验证命令：`yarn format:check`、`yarn test`；部署后 `GET /api/auth/health` 为 UP。
- 回滚方法：回退 Auth 镜像。新增的数据库配置可保留，旧版本不会读取。

## 2026-10-12：认证命名切换为 Auth，所有用户重新登录

- 影响机器：`chat-home-server`。
- 变更内容：验证码 Cookie 由 `chat-web-account-captcha` 改为 `chat-web-auth-captcha`，验证码 Redis 前缀由 `chat-web:account:captcha` 改为 `chat-web:auth:captcha`；当前用户响应 DTO 更名为 `AuthUserResponseDto`。
- 机器侧操作：部署前在 Nacos `chat-web-auth-service.yaml` 与 `chat-web-auth-service-development.yaml` 中将 `security.jwt.issuer` 改为 `chat-web-auth-service`，`security.session.prefix` 改为 `chat-web:auth:session`。存量令牌与会话全部失效，所有用户需要重新登录；旧 `chat-web:account:*` Redis 键已清理。
- 验证命令：`yarn format:check`、`yarn test`；部署后检查 `https://chat.lisfes.cn/api/auth/health` 为 UP，`/api/auth/codex/write` 下发 `chat-web-auth-captcha` Cookie，旧令牌返回 401。
- 回滚方法：恢复上一完整 Git SHA 镜像，并将 Nacos issuer 与 session.prefix 改回 `chat-web-account-service`、`chat-web:account:session`。

## 2026-10-12：账号与权限数据源切换到 Skyline

- 影响机器：`chat-home-server`。
- 关联版本：`@wlisfes/chat-web-base-schema@1.6.84`。
- 变更内容：登录与权限计算改为读取 `chat-web-skyline` 库的 `tb_skyline_*` 表，Nacos 配置键改为 `database.chat-web-skyline`；唯一写入字段为 `tb_skyline_user.last_login_time`。验证码 Cookie、Redis 键前缀与 JWT issuer 保持不变，存量会话不受影响。
- 机器侧操作：部署前已在 Nacos `chat-web-auth-service.yaml` 与 `chat-web-auth-service-development.yaml` 写入 `database.chat-web-skyline`（复制 Skyline 服务连接）；旧 `database.chat-web-account` 节点暂留用于回滚。
- 验证命令：`yarn format:check`、`yarn test`；部署后检查 `https://chat.lisfes.cn/api/auth/health` 为 UP，并完成一次登录与授权身份查询。
- 回滚方法：恢复上一完整 Git SHA 镜像，旧版本继续读取 `database.chat-web-account`。

## 2026-09-17：P0 事故记录，同机禁止注册 WireGuard 地址

- 影响机器：`chat-home-server`。
- 事故级别：P0。强制 `NACOS_REGISTER_IP=10.66.0.2` 后，`10.66.0.2:5050` 超时，同机 Gateway `/api/auth/health` 与 `/api/auth/codex/write` 失败。
- 根因：同机 Gateway 不能把 WireGuard 地址当上游；Docker Desktop 对 WG 网卡端口映射不通。
- 正确处置：生产不设置 `NACOS_REGISTER_IP`，注册容器网卡 IP；公网走 Nginx `80/443` → Gateway。
- 禁止项：不要把 `10.66.0.2` 写回 Auth；不要改 CRM。
- 验证命令：Gateway 与公网 `GET /api/auth/health` 业务 UP，`GET /api/auth/codex/write` HTTP 200。
- 跨服务主记录：Gateway `deploy/RUNBOOK.md`。

## 2026-09-17：停止强制注册不可达的 Nacos 地址

- 影响机器：`chat-home-server`。
- 变更内容：部署不再默认写入 `NACOS_REGISTER_IP=10.66.0.2`。未显式配置 GitHub variable 时从 `.env` 删除该项，服务自动探测容器网卡 IP，供同机 Gateway 访问。若设置了 `NACOS_REGISTER_IP`，`deploy.sh` 会从 Gateway 探测该地址:5050。
- 机器侧操作：生产 `.env` 已删除 `NACOS_REGISTER_IP` 并重建容器。跨主机 `10.66.0.2:5050` 仍受 Docker Desktop 对 WireGuard 网卡端口映射限制。
- 验证命令：Gateway `GET /api/auth/health` 返回业务 `status=UP`。
- 回滚方法：若必须跨主机访问，需先让 Gateway 能访问该地址后再配置 `NACOS_REGISTER_IP`。

## 2026-09-16：统一跨主机 Nacos 注册地址和服务端口

- 影响机器：`chat-home-server`、本地 WireGuard Gateway。
- 变更内容：部署时强制维护 `NACOS_REGISTER_IP`，默认使用 `10.66.0.2`；Auth 容器发布 `5050` 到宿主机，使云端和本地 Gateway 都能访问 Nacos 注册实例。
- 机器侧操作：部署后确认 Nacos 中 Auth 实例为 `10.66.0.2:5050`，并以管理员运行 Gateway 仓库的 WireGuard 防火墙脚本。
- 验证命令：检查 `docker ps` 端口、`Test-NetConnection 10.66.0.2 -Port 5050` 和 Gateway `/api/auth/health/live`。
- 回滚方法：回退本次镜像和部署文件，恢复原有 Nacos 注册地址及 Compose 端口映射。

## 2026-09-16：发布 v1.0.0，内省接口返回工号和姓名

- 影响机器：`chat-home-server`。
- 关联版本：Auth `v1.0.0`；`@wlisfes/chat-web-base-schema@1.6.31`。
- 变更内容：内部令牌内省接口返回不可变字段 `number`、`name`，与 `uid`、`sessionId` 一并作为网关身份主体。升级共享包到 `1.6.31`。无需修改 `.env`、Nacos、端口或健康检查。
- 机器侧操作：按现有流水线切换 SHA 镜像即可。必须先于 Gateway 部署，否则新网关会拒绝缺少工号/姓名的内省结果。
- 验证命令：`yarn typecheck`、`yarn test`；部署后检查容器健康，并用服务凭据调用 `/internal/auth/token/introspect` 确认返回 `uid/number/name/sessionId`。
- 回滚方法：恢复上一完整 Git SHA。

## 2026-09-09：生产 Nacos 切换为云端域名

- 影响机器：`chat-home-server`。
- 关联版本：当前部署配置变更。
- 变更内容：生产服务使用 `chat-web-nacos.lisfes.cn:8848` 访问云端 Nacos，绕过不稳定的 WireGuard 地址 `10.66.0.1:8848`；Nacos 配置内容和命名空间不变。
- 机器侧操作：更新部署目录 `.env` 的 `NACOS_SERVER`，重建 Auth 容器并确认健康检查通过。
- 验证命令：检查 `/health`、Nacos 配置加载日志和 `docker ps` 健康状态。
- 回滚方法：将 `NACOS_SERVER` 恢复为原生产地址并使用当前镜像重新执行 `docker compose up -d`。

## 2026-09-07：清理 Auth 未使用的 Feign Gateway 配置

- 影响机器：Home（`chat-server-home`）。
- 关联版本：Auth 当前完整 Git SHA。
- 变更内容：Auth Nacos 删除未使用的 `feign.gateway`，仅保留内部鉴权所需的 `feign.service_token`。
- 机器侧操作：更新 Nacos `chat-web-auth-service.yaml`，确认 Gateway 继续使用内部鉴权路径和相同服务凭据。
- 验证命令：`yarn format:check && yarn typecheck && yarn test`；部署后验证登录、验证码和 `/internal/auth/token/introspect`。
- 回滚方法：恢复上一完整 Git SHA，并按备份恢复 `feign.gateway` 节点。

## 2026-09-05 统一网关入口认证职责

- 影响机器：`chat-home-server`。
- 关联版本：Auth 当前 `developer` 分支改动。
- 变更内容：Auth 仅通过内部 `POST /internal/auth/token/introspect` 接收 Gateway 的用户令牌校验请求；该协议使用 `X-Service-Token` 校验调用方，不属于业务 Feign 路由。Auth 不配置 `feign.gateway` 或任何逐服务地址。
- 机器侧操作：在 `chat-web-auth-service.yaml` 保留数据库、Redis、JWT、会话配置和 `feign.service_token`；确认该凭据与 Gateway 一致。内部内省路径不得加入公开 `gateway.routes`。
- 验证命令：`yarn format:check && yarn typecheck && yarn test`；部署后分别验证登录、验证码和内部令牌内省。
- 回滚方法：恢复上一完整 Git SHA；不要把 Auth 的认证配置复制回业务服务。

## 2026-09-05 初始化鉴权服务

- 影响机器：`chat-home-server`
- 关联版本：仓库首个版本，依赖 `@wlisfes/chat-web-base-schema@1.5.0`
- 变更内容：
    - 新建 `chat-web-auth-service`，从账号服务迁出登录、图形验证码、令牌签发与轮换、登录会话和访问令牌内省。
    - 容器端口 `5050`，部署目录 `/opt/chat-web-auth-service`，Compose 项目名 `chat-web-service`，接入 `chat-web-infrastructure` 外部网络。
    - 与账号服务共享 MySQL 数据库 `chat_web_account`，只读取 `tb_account_user`，唯一写入字段为 `last_login_time`。
    - 接管 Redis index `0`；会话键前缀沿用账号服务原值，存量登录会话不失效。
    - 健康检查使用 `/health/live`，就绪检查使用 `/health/ready`。
- 机器侧操作：
    1. 创建部署目录 `/opt/chat-web-auth-service` 并授予 Runner 写权限。
    2. 依据 `deploy/.env.example` 创建 `/opt/chat-web-auth-service/.env`，填写真实 Nacos 命名空间与凭据。
    3. 注册本仓库专用 Self-hosted Runner，标签包含 `self-hosted`、`linux`、`chat-home-server`。
    4. 在 Nacos 创建 Data ID `chat-web-auth-service.yaml`，从 `chat-web-account-service.yaml` 原样复制 `security.jwt.*` 与 `security.session.prefix`，两者的值必须完全一致，否则存量令牌和会话全部失效。
    5. 在各调用方 Nacos 配置中追加 `feign.chat-web-auth.url` 与 `feign.chat-web-auth.timeout`。
- 验证命令：
    ```bash
    docker inspect --format '{{.State.Health.Status}}' chat-web-auth-service
    docker exec chat-web-auth-service node -e "require('http').get('http://127.0.0.1:5050/health/ready', r => process.exit(r.statusCode === 200 ? 0 : 1))"
    curl -s -X POST http://127.0.0.1:5050/internal/auth/token/introspect \
      -H 'x-service-token: <service-token>' -H 'content-type: application/json' \
      -d '{"token":"<access-token>"}'
    ```
- 回滚方法：
    1. 将 Nacos `gateway.auth.accountServiceName` 改回 `chat-web-account-service`，配置热更新即刻生效。
    2. 将各服务 Nacos 的 `feign.chat-web-auth.url` 指回账号服务，或回退共享包依赖版本。
    3. 如需完全下线，执行 `docker compose -f /opt/chat-web-auth-service/compose.yml down`，禁止使用 `--remove-orphans`。

### 本机部署网络边界

- GitHub 托管任务负责源码检出、验证、镜像构建和部署文件编码，构建状态保留在 GitHub Actions。
- `chat-home-server` 自托管部署任务禁止使用 `actions/checkout`，也不得从 `codeload.github.com` 下载源码或 Action。
- 本机部署任务只接收 GitHub 构建任务输出的镜像引用和部署文件内容，然后从 GHCR 拉取镜像并执行本机 Docker 部署。
- 本机任务权限固定为 `contents: none`、`packages: read`，避免 Actions 为读取仓库隐式准备源码。
