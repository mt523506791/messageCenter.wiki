防火墙 添加端口信任端口 （添加端口地址）
etc/sysconfig/          vim  iptables 文件

-A INPUT -p tcp -m tcp --dport 8150 -j ACCEPT    -- 添加 8150 端口  
-A RH-Firewall-1-INPUT -m state --state NEW -m tcp -p tcp --dport 9055 -j ACCEPT  -- 添加 9055端口  两种方式添加 


重启防火墙配置 
systemctl restart iptables.service
安装  yum install iptables-services  iptables 服务 
systemctl enable iptables
systemctl restart iptables


start_name  批处理文件    （文件赋权限）chmod 777 start_name 文件名称 
如：nohup java -jar micro-flowmart2-pc-1.0-SNAPSHOT.jar --server.port=9055 --spring.profiles.active=test > flowmart2_pc_test.out >&1 &

micro-flowmart2-pc-1.0-SNAPSHOT.jar  -- jar 文件
--server.port=9055    -- 指定服务端口
--spring.profiles.active=test -- 指定环境
> flowmart2_pc_test.out >&1 &  -- 定义日志输出文件






