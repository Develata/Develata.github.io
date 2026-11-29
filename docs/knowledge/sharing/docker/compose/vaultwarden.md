# vaultwarden

## Github Repo

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) · [Docker 镜像](https://hub.docker.com/r/vaultwarden/server/tags) · [反代示例](https://github.com/dani-garcia/vaultwarden/wiki/Proxy-examples) · [备份](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault)

compose更新日期: 2026-11-29

## docker-compose

```yaml
networks:
  1panel-network:
    external: true

services:
  vaultwarden:
    image: vaultwarden/server:${VW_IMAGE_TAG:-latest}
    container_name: vaultwarden
    restart: unless-stopped
    init: true
    security_opt:
      - no-new-privileges:true
    environment:
      TZ: ${TIME_ZONE:-Asia/Shanghai}
      DOMAIN: ${VW_DOMAIN:?Set VW_DOMAIN in .env}
      SIGNUPS_ALLOWED: "${VW_SIGNUPS_ALLOWED:-false}"
    networks:
      - 1panel-network
    ports:
      - "127.0.0.1:${VW_HOST_PORT:?Set a free host port in .env}:80"
    volumes:
      - ./data:/data
    cpus: ${VW_CPUS:-0.5}
    mem_limit: ${VW_MEMORY:-512M}
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

## env

```dotenv
VW_IMAGE_TAG=latest
TIME_ZONE=Asia/Shanghai
# 必填：填写一个空闲的宿主机端口。
VW_HOST_PORT=
VW_CPUS=0.5
VW_MEMORY=512M

# 正式地址，换成客户端实际访问的 HTTPS 域名。
VW_DOMAIN=https://vault.example.com

# 首次建号：不接公网反代，通过 SSH 转发本机自选端口到服务器的 127.0.0.1:VW_HOST_PORT。
# 临时把 VW_DOMAIN 改为 http://localhost:<本机端口>，并把下项改为 true。
# 建号后改回 false 和正式 HTTPS 地址，运行 docker compose up -d，再接入反代。
VW_SIGNUPS_ALLOWED=false

# 不配置 ADMIN_TOKEN，也不要设置 DISABLE_ADMIN_TOKEN，保持 /admin 关闭。
# 反代在宿主机或使用 host 网络：上游为 http://127.0.0.1:<宿主机端口>，启用 WebSocket。
# 1Panel/OpenResty 与 Vaultwarden 同在 1panel-network 时，上游用 http://vaultwarden:80。
# 共享网络内的容器也能访问服务；临时开放注册前，确保该网络内没有不可信容器。
# ./data 需定期做加密异机备份，导入真实密码前先试一次恢复。
```
