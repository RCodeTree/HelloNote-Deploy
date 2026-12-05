``` bash
# 下载 MySQL 认证密钥
# 在 Debian 13 (trixie) 中，APT 默认使用 sqv 进行签名验证，它对密钥文件的格式要求比旧的 gpgv 更严格。同时需要注意，MySQL 的 RPM-GPG-KEY-mysql-2023 密钥已于 2025 年 10 月过期，必须使用新的 2025 版密钥。
# 这一步将 RPM-GPG-KEY-mysql-2025（ASCII 格式）通过管道传给 gpg --dearmor，直接生成 sqv 可识别的二进制 .gpg 文件
wget -qO- https://repo.mysql.com/RPM-GPG-KEY-mysql-2025 | gpg --dearmor -o /etc/apt/keyrings/mysql.gpg

# 配置 MySQL deb源
Types: deb
URIs: https://mirrors.tuna.tsinghua.edu.cn/mysql/apt/debian/
Suites: trixie
Components: mysql-8.4-lts mysql-tools
Architectures: amd64
Signed-By: /etc/apt/keyrings/mysql.gpg

# 安装 MySQL
apt install -y mysql-community-server  mysql-community-client-core  mysql-community-client  mysql-common
```

