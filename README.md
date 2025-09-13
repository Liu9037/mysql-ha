# MySQL 主主复制实验记录

# ========================

# 实验时间：2025-09-13

# 实验人：刘子楷

# 

# 一、环境

# Node1 : 192.168.220.131

# Node2 : 192.168.220.130

# 无 VIP（未部署 keepalived）

# 

# 二、今天完成的步骤

# 1 修改 server-id（my.cnf）

# &nbsp;  Node1: server-id = 1

# &nbsp;  Node2: server-id = 2

# 2 创建复制账号

# &nbsp;  CREATE USER 'repl'@'192.168.220.%' IDENTIFIED BY 'Repl@123456';

# &nbsp;  GRANT REPLICATION SLAVE ON \*.\* TO 'repl'@'192.168.220.%';

# 3 互相指向对方

# &nbsp;  CHANGE MASTER TO MASTER\_HOST='对方IP',MASTER\_USER='repl',MASTER\_PASSWORD='Repl@123456',MASTER\_AUTO\_POSITION=1;

# 4 启动复制

# &nbsp;  START SLAVE;

# 5 验证

# &nbsp;  SHOW SLAVE STATUS\\G   → 双 Yes 截图见 slave\_status.png

# 

# 三、文件说明

# slave\_status.png : 双向 Slave\_IO\_Running: Yes 证据

# topo.png         : 手工拓扑，无 VIP

# 

