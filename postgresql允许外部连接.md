1. 修改 postgresql.conf 文件
listen_addresses = '*'
2. 修改 pg_hba.conf 文件
host    all             all             0.0.0.0/0               md5