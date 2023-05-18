### flannel

```
# etcd
firewall-cmd --permanent --add-port=2379-2380/tcp

# master
firewall-cmd --permanent --add-port=8443/tcp
firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=10250/tcp
firewall-cmd --permanent --add-port=8472/udp
firewall-cmd --permanent --add-port=53/udp
firewall-cmd --permanent --add-port=53/tcp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --permanent --add-port=30000-32767/tcp
firewall-cmd --reload

# worker
firewall-cmd --permanent --add-port=10250/tcp 
firewall-cmd --permanent --add-port=8472/udp 
firewall-cmd --permanent --add-port=53/udp 
firewall-cmd --permanent --add-port=443/tcp 
firewall-cmd --permanent --add-port=30000-32767/tcp
firewall-cmd --reload
```