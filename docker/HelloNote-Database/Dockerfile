# Hello!Note MySQL 基础镜像
# 用途：把 mysql:8.4.11 重新打 tag 并推送到 GHCR，
#       让云服务器从 GHCR 拉取，规避直接拉取 Docker Hub 的 mysql:8.4.11 过慢的问题。
# 说明：不做任何自定义改动；数据库初始化脚本（init.sql）仍由 docker-compose 卷挂载注入。
FROM mysql:8.4.11
