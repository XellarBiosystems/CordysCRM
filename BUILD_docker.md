# Cordys CRM 镜像制作与 Docker Compose 部署

在开发机上把 CRM 后端、Web 和移动端打成一个镜像，在 Linux 服务器的 `~/deployment/` 目录用 Docker Compose 启动 `crm`、`mysql`、`redis` 三个服务。CRM 在同一个 Docker 网络内通过 `mysql:3306` 和 `redis:6379` 连接它们。服务器默认只发布 CRM 的 `8081` 端口。[Compose 配置](installer/compose.yaml)

## 1. 在开发机制作 CRM 镜像

开发机需要 JDK 21、Docker 和 Buildx。以下命令在**项目根目录**执行。先在目标服务器运行 `uname -m` 确认架构，`x86_64` 对应 `linux/amd64`，`aarch64` 对应 `linux/arm64`。

```bash
PLATFORM=linux/amd64
CRM_TAG=local-1

./mvnw clean package -DskipTests
```

构建成功后，`backend/app/target/app-main.jar` 包含后端及两端页面。继续在同一个终端执行以下命令，用这个 JAR 制作只启动 CRM 主应用的镜像。MCP 和 Cockpit 属于另行部署的组件。[应用打包配置](backend/app/pom.xml)

```bash
docker buildx build --platform "$PLATFORM" --load \
  --build-arg CRM_VERSION="$CRM_TAG" \
  -t "cordys-crm:$CRM_TAG" -f - backend/app/target <<'DOCKERFILE'
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY app-main.jar /app/cordys-crm.jar
ARG CRM_VERSION
ENV CRM_VERSION=${CRM_VERSION}
EXPOSE 8081
ENTRYPOINT ["java", "-Dfile.encoding=UTF-8", "-Djava.awt.headless=true", "--add-opens=java.base/jdk.internal.loader=ALL-UNNAMED", "--add-opens=java.base/java.util=ALL-UNNAMED", "-jar", "/app/cordys-crm.jar"]
DOCKERFILE

docker image save -o "cordys-crm-${CRM_TAG}.tar" "cordys-crm:$CRM_TAG"
```

## 2. 首次部署时上传镜像和配置

首次部署把 MySQL 和 Redis 镜像也带到服务器，服务器启动时就可以直接使用本地镜像。继续在**开发机**执行，把 `deploy@your-server` 换成实际 SSH 用户和主机。

```bash
# docker pull --platform "$PLATFORM" mysql:8.4
# docker pull --platform "$PLATFORM" redis:7.4-alpine
# docker image save -o cordys-mysql-redis.tar mysql:8.4 redis:7.4-alpine

ssh bzhao@192.170.35.90 'mkdir -p ~/deployment/cordys/conf'
scp installer/compose.yaml "cordys-crm-${CRM_TAG}.tar" \
  bzhao@192.170.35.90:~/deployment/cordys/
scp installer/conf/cordys-crm.properties bzhao@192.170.35.90:~/deployment/cordys/conf/
```

## 3. 在服务器初始化配置

用上一步的 SSH 用户登录服务器。服务器需要 Docker Engine、Docker Compose 插件（`docker compose`）和用于生成密码的 OpenSSL。下面的命令只在**首次部署**时执行，已有 `.env` 时保留其中的密码。示例中的 `CRM_IMAGE` 与第 1 步的镜像标签一致。

```bash
cd ~/deployment/cordys/
(
  umask 077
  set -C
  cat > .env <<EOF
CRM_IMAGE=cordys-crm:local-1
CRM_PORT=8081
MYSQL_DATA_DIR=./mysql-data
MYSQL_ROOT_PASSWORD=$(openssl rand -hex 32)
MYSQL_PASSWORD=$(openssl rand -hex 32)
REDIS_PASSWORD=$(openssl rand -hex 32)
EOF
)
```

- **MySQL 数据目录**默认为 `~/deployment/cordys/mysql-data/`，挂载到容器的 `/var/lib/mysql`。要使用独立数据盘，在首次启动前把 `.env` 中的 `MYSQL_DATA_DIR` 改成绝对路径，例如 `/srv/cordys/mysql`。首次使用空目录时，MySQL 自动创建 `cordys-crm` 库和 `cordys` 账号，CRM 随后通过 Flyway 建表。
- **连接与密码**由 Compose 从 `.env` 注入。应用镜像直接用 `java -jar` 启动，配置模板里的 `*.embedded.enabled` 开关仅供一体化启动脚本使用。其他 CRM 应用参数可以在 `~/deployment/cordys/conf/cordys-crm.properties` 中调整。[配置模板](installer/conf/cordys-crm.properties)
- **访问端口**默认为 `8081`。如果服务器上该端口已被占用，可在启动前修改 `.env` 中的 `CRM_PORT`，例如改为 `18081`。

## 4. 启动并验证

在**服务器**执行以下命令。Compose 会等待 MySQL 和 Redis 健康检查通过后再启动 CRM。

```bash
cd ~/deployment/cordys/
docker image load -i cordys-crm-local-1.tar
docker image load -i cordys-mysql-redis.tar
docker compose config --quiet
docker compose up -d --pull never
docker compose ps
docker compose logs --tail=80 crm
```

首次启动需要执行数据库迁移。等 CRM 日志出现 `Started Application` 后，在服务器检查首页。若修改了 `CRM_PORT`，将命令和浏览器地址中的端口一并替换。

```bash
curl -fsS -o /dev/null -w 'CRM 首页 HTTP %{http_code}\n' http://127.0.0.1:8081/
```

返回 `HTTP 200` 后，在浏览器打开 `http://服务器IP:8081/`。新库的初始用户名为 `admin`，密码为 `CordysCRM`，首次登录后修改密码。[项目登录说明](README.md#访问方式)

### 服务器上的持久化目录

| 宿主机路径（默认） | 内容 |
| --- | --- |
| `~/deployment/cordys/mysql-data/` | MySQL 数据库文件 |
| `~/deployment/cordys/redis-data/` | Redis 持久化数据 |
| `~/deployment/cordys/data/files/` | CRM 上传的附件 |
| `~/deployment/cordys/logs/` | CRM 应用日志 |
| `~/deployment/cordys/conf/` | CRM 配置文件，容器内只读挂载 |

重建容器时会复用这些宿主机目录。已有业务数据的部署应继续使用原来的 `.env` 和数据目录。从另一台 MySQL 迁入时，需要将原库备份恢复到新实例。

## 5. 日常维护与更新

在服务器的 `~/deployment/cordys/` 下执行日常命令。

```bash
docker compose ps                    # 查看三个服务的状态和端口
docker compose logs -f crm           # 跟踪 CRM 启动日志，Ctrl+C 退出查看
docker compose logs --tail=100 mysql redis
docker compose stop                  # 停止整套服务
docker compose start                 # 启动已停止的容器
```

**更新 CRM 镜像**时，在开发机把第 1 步的 `CRM_TAG` 改为新标签（例如 `local-2`），重新执行该步，再上传新镜像包。

```bash
scp cordys-crm-local-2.tar bzhao@192.170.35.90:~/deployment/cordys
```

在服务器备份业务库后，执行以下命令导入新镜像、更新 `.env` 中的镜像标签并重建 CRM 容器。MySQL 和 Redis 继续运行。

```bash
cd ~/deployment/cordys/
docker image load -i cordys-crm-local-2.tar
sed -i 's|^CRM_IMAGE=.*$|CRM_IMAGE=cordys-crm:local-2|' .env
docker compose config --quiet
docker compose up -d --no-deps --pull never crm
docker compose logs --tail=80 crm
```

启动后按第 4 步再次检查首页。
