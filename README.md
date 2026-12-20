# DA_DA_DA_DA_DA
1. ISP (isp.au-team.irpo)
bash
hostnamectl set-hostname isp.au-team.irpo
timedatectl set-timezone Asia/Vladivostok
mkdir -p /etc/net/ifaces/{ens32,ens192,ens224}
printf 'TYPE=eth\nDISABLED=no\nBOOTPROTO=dhcp\n' >
/etc/net/ifaces/ens32/options
printf 'TYPE=eth\nDISABLED=no\nBOOTPROTO=static\n' | tee
/etc/net/ifaces/{ens192,ens224}/options >/dev/null
echo '172.16.1.1/28' > /etc/net/ifaces/ens192/ipv4address
echo '172.16.2.1/28' > /etc/net/ifaces/ens224/ipv4address
systemctl restart network
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/90-forward.conf && sysctl --
system
iptables -F && iptables -t nat -F && iptables -P INPUT ACCEPT && iptables
-P FORWARD ACCEPT && iptables -P OUTPUT ACCEPT
iptables -t nat -A POSTROUTING -o ens32 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables && systemctl enable --now iptables
&& systemctl restart iptables
Используйте код с осторожностью.

3. BR-RTR (br-rtr.au-team.irpo)
(Если ты уже донастроил DNS на BR-RTR и ya.ru пингуется, пропусти этот
блок и переходи сразу к пункту 3 HQ-RTR).
bash
hostnamectl set-hostname br-rtr.au-team.irpo
timedatectl set-timezone Asia/Vladivostok
useradd -m -s /bin/bash net_admin && echo 'net_admin:P@ssw0rd' | chpasswd
&& echo 'net_admin ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/net_admin
echo 'ip_gre' >> /etc/modules && modprobe ip_gre
mkdir -p /etc/net/ifaces/{ens192,ens224,gre1}
printf 'TYPE=eth\nDISABLED=no\nBOOTPROTO=static\n' | tee
/etc/net/ifaces/{ens192,ens224}/options >/dev/null
printf '172.16.2.2/28\n' > /etc/net/ifaces/ens192/ipv4address && printf
'default via 172.16.2.1\n' > /etc/net/ifaces/ens192/ipv4route && printf
'nameserver 8.8.8.8\n' > /etc/net/ifaces/ens192/resolv.conf
echo '192.168.10.1/28' > /etc/net/ifaces/ens224/ipv4address
printf
'TYPE=iptun\nTUNTYPE=gre\nTUNLOCAL=172.16.2.2\nTUNREMOTE=172.16.1.2\nTUNOP
TIONS="ttl 64"\n' > /etc/net/ifaces/gre1/options && echo '10.0.0.2/30' >
/etc/net/ifaces/gre1/ipv4address
systemctl restart network
systemctl disable --now systemd-resolved 2>/dev/null; chattr -i
/etc/resolv.conf
2>/dev/null; rm -f /etc/resolv.conf && echo 'nameserver 8.8.8.8' >
/etc/resolv.conf && chattr +i /etc/resolv.conf
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/90-forward.conf && sysctl --
system
iptables -F && iptables -t nat -F && iptables -P INPUT ACCEPT && iptables
-P FORWARD ACCEPT && iptables -P OUTPUT ACCEPT
iptables -t nat -A POSTROUTING -o ens192 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables && systemctl enable --now iptables
&& systemctl restart iptables
apt-get update && apt-get install -y frr && sed -i 's/ospfd=no/ospfd=yes/'
/etc/frr/daemons
printf 'interface gre1\n ip ospf authentication message-digest\n ip ospf
message-digest-key 1 md5 P@ssw0rd\n!\nrouter ospf\n ospf router-id
2.2.2.2\n passive-interface default\n no passive-interface gre1\n network
10.0.0.0/30 area 0\n network 192.168.10.0/28 area 0\n!\n' >
/etc/frr/frr.conf
ifdown gre1; ifup gre1 && systemctl enable --now frr && systemctl restart
frr
Используйте код с осторожностью.


4. HQ-RTR (hq-rtr.au-team.irpo)
bash
hostnamectl set-hostname hq-rtr.au-team.irpo
timedatectl set-timezone Asia/Vladivostok
useradd -m -s /bin/bash net_admin && echo 'net_admin:P@ssw0rd' | chpasswd
&& echo 'net_admin ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/net_admin
printf '8021q\nip_gre\n' >> /etc/modules && modprobe -a 8021q ip_gre
mkdir -p
/etc/net/ifaces/{ens192,ens224,ens224.100,ens224.200,ens224.999,gre1}
printf 'TYPE=eth\nDISABLED=no\nBOOTPROTO=static\n' | tee
/etc/net/ifaces/{ens192,ens224}/options >/dev/null
printf '172.16.1.2/28\n' > /etc/net/ifaces/ens192/ipv4address && printf
'default via 172.16.1.1\n' > /etc/net/ifaces/ens192/ipv4route && printf
'nameserver 8.8.8.8\n' > /etc/net/ifaces/ens192/resolv.conf
printf 'TYPE=vlan\nHOST=ens224\nVID=100\nDISABLED=no\nBOOTPROTO=static\n'
> /etc/net/ifaces/ens224.100/options && echo '192.168.100.1/27' >
/etc/net/ifaces/ens224.100/ipv4address
printf 'TYPE=vlan\nHOST=ens224\nVID=200\nDISABLED=no\nBOOTPROTO=static\n'
> /etc/net/ifaces/ens224.200/options && echo '192.168.200.1/27' >
/etc/net/ifaces/ens224.200/ipv4address
printf 'TYPE=vlan\nHOST=ens224\nVID=999\nDISABLED=no\nBOOTPROTO=static\n'
> /etc/net/ifaces/ens224.999/options && echo '192.168.99.1/29' >
/etc/net/ifaces/ens224.999/ipv4address
printf
'TYPE=iptun\nTUNTYPE=gre\nTUNLOCAL=172.16.1.2\nTUNREMOTE=172.16.2.2\nTUNOP
TIONS="ttl 64"\n' > /etc/net/ifaces/gre1/options && echo '10.0.0.1/30' >
/etc/net/ifaces/gre1/ipv4address
systemctl restart network
systemctl disable --now systemd-resolved 2>/dev/null; chattr -i
/etc/resolv.conf 2>/dev/null; rm -f /etc/resolv.conf && echo 'nameserver
8.8.8.8' > /etc/resolv.conf && chattr +i /etc/resolv.conf
echo 'net.ipv4.ip_forward=1' > /etc/sysctl.d/90-forward.conf && sysctl --
system
iptables -F && iptables -t nat -F && iptables -P INPUT ACCEPT && iptables
-P FORWARD ACCEPT && iptables -P OUTPUT ACCEPT
iptables -t nat -A POSTROUTING -o ens192 -j MASQUERADE
iptables-save > /etc/sysconfig/iptables && systemctl enable --now iptables
&& systemctl restart iptables
apt-get update && apt-get install -y frr dhcp-server && sed -i
's/ospfd=no/ospfd=yes/' /etc/frr/daemons
printf 'interface gre1\n ip ospf authentication message-digest\n ip ospf
message-digest-key 1 md5 P@ssw0rd\n!\nrouter ospf\n ospf router-id
1.1.1.1\n passive-interface default\n no passive-interface gre1\n network
10.0.0.0/30 area 0\n network 192.168.100.0/27 area 0\n network
192.168.200.0/27 area 0\n network 192.168.99.0/29 area 0\n!\n' >
/etc/frr/frr.conf
echo 'DHCPDARGS="ens224.200"' > /etc/sysconfig/dhcpd
printf 'ddns-update-style none;\nsubnet 192.168.200.0 netmask
255.255.255.224 {\n range 192.168.200.2 192.168.200.30;\n option routers
192.168.200.1;\n option domain-name-servers 192.168.100.2;\n option
domain-name "au-team.irpo";\n}\n' > /etc/dhcp/dhcpd.conf
ifdown gre1; ifup gre1 && systemctl enable --now frr dhcpd && systemctl
restart frr dhcpd
Используйте код с осторожностью.

5. HQ-SRV (hq-srv.au-team.irpo)
bash
hostnamectl set-hostname hq-srv.au-team.irpo
timedatectl set-timezone Asia/Vladivostok
mkdir -p /etc/net/ifaces/ens192 && printf
'TYPE=eth\nDISABLED=no\nBOOTPROTO=static\n' >
/etc/net/ifaces/ens192/options
echo '192.168.100.2/27' > /etc/net/ifaces/ens192/ipv4address && echo
'default via 192.168.100.1' > /etc/net/ifaces/ens192/ipv4route && echo
'nameserver 8.8.8.8' > /etc/net/ifaces/ens192/resolv.conf
systemctl restart network
systemctl disable --now systemd-resolved 2>/dev/null; chattr -i
/etc/resolv.conf 2>/dev/null; rm -f /etc/resolv.conf && echo 'nameserver
8.8.8.8' > /etc/resolv.conf && chattr +i /etc/resolv.conf
useradd -m -u 2026 -s /bin/bash sshuser && echo 'sshuser:P@ssw0rd' |
chpasswd && echo 'sshuser ALL=(ALL) NOPASSWD: ALL' >
/etc/sudoers.d/sshuser
mkdir -p /etc/openssh && echo 'Authorized access only.' >
/etc/openssh/banner.txt && sed -i -E
'/^(Port|MaxAuthTries|AllowUsers|Banner) /d' /etc/openssh/sshd_config &&
printf 'Port 2026\nMaxAuthTries 2\nAllowUsers sshuser\nBanner
/etc/openssh/banner.txt\n' >> /etc/openssh/sshd_config && systemctl enable
--now sshd && systemctl restart sshd
apt-get update && apt-get install -y bind && mkdir -p /var/lib/bind/zone
&& sed -i 's/^#CHROOT="-t \/"/CHROOT="-t \/"/' /etc/sysconfig/bind
printf 'options {\n directory "/var/lib/bind/zone";\n listen-on { any;
};\n allow-query { any; };\n forwarders { 8.8.8.8; 77.88.8.7; };\n dnssecvalidation no;\n};\nzone "au-team.irpo" { type master; file
"/var/lib/bind/zone/au-team.irpo.zone"; };\nzone "100.168.192.inaddr.arpa" { type master; file "/var/lib/bind/zone/192.168.100.zone";
};\nzone "200.168.192.in-addr.arpa" { type master; file
"/var/lib/bind/zone/192.168.200.zone"; };\n' > /etc/bind/named.conf
printf '$TTL 86400\n@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo.
(2026111301 3600 900 604800 86400)\n IN NS hq-srv.au-team.irpo.\nhq-rtr IN
A 192.168.100.1\nbr-rtr IN A 172.16.2.2\nhq-srv IN A 192.168.100.2\nhq-cli
IN A 192.168.200.2\nbr-srv IN A 192.168.10.2\ndocker IN A 172.16.1.1\nweb
IN A 172.16.2.1\n' > /var/lib/bind/zone/au-team.irpo.zone
printf '$TTL 86400\n@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo.
(2026111301 3600 900 604800 86400)\n IN NS hq-srv.au-team.irpo.\n1 IN PTR
hq-rtr.au-team.irpo.\n2 IN PTR hq-srv.au-team.irpo.\n' >
/var/lib/bind/zone/192.168.100.zone
printf '$TTL 86400\n@ IN SOA hq-srv.au-team.irpo. root.au-team.irpo.
(2026111301 3600 900 604800 86400)\n IN NS hq-srv.au-team.irpo.\n2 IN PTR
hq-cli.au-team.irpo.\n' > /var/lib/bind/zone/192.168.200.zone
chmod 755 /var/lib/bind && chmod 775 /var/lib/bind/zone && chown -R
named:named /var/lib/bind/zone && systemctl enable --now bind && systemctl
restart bind
chattr -i /etc/resolv.conf && rm -f /etc/resolv.conf && echo 'nameserver
192.168.100.2' > /etc/net/ifaces/ens192/resolv.conf && echo 'nameserver
192.168.100.2' > /etc/resolv.conf && chattr +i /etc/resolv.conf
Используйте код с осторожностью.

6. BR-SRV (br-srv.au-team.irpo)
bash
hostnamectl set-hostname br-srv.au-team.irpo
timedatectl set-timezone Asia/Vladivostok
mkdir -p /etc/net/ifaces/ens192 && printf
'TYPE=eth\nDISABLED=no\nBOOTPROTO=static\n' >
/etc/net/ifaces/ens192/options
echo '192.168.10.2/28' > /etc/net/ifaces/ens192/ipv4address && echo
'default via 192.168.10.1' > /etc/net/ifaces/ens192/ipv4route && echo
'nameserver 192.168.100.2' > /etc/net/ifaces/ens192/resolv.conf
systemctl restart network
systemctl disable --now systemd-resolved 2>/dev/null; chattr -i
/etc/resolv.conf 2>/dev/null; rm -f /etc/resolv.conf && echo 'nameserver
192.168.100.2' > /etc/resolv.conf && chattr +i /etc/resolv.conf
useradd -m -u 2026 -s /bin/bash sshuser && echo 'sshuser:P@ssw0rd' |
chpasswd && echo 'sshuser ALL=(ALL) NOPASSWD: ALL' >
/etc/sudoers.d/sshuser
mkdir -p /etc/openssh && echo 'Authorized access only.' >
/etc/openssh/banner.txt && sed -i -E
'/^(Port|MaxAuthTries|AllowUsers|Banner) /d' /etc/openssh/sshd_config &&
printf 'Port 2026\nMaxAuthTries 2\nAllowUsers sshuser\nBanner
/etc/openssh/banner.txt\n' >> /etc/openssh/sshd_config && systemctl enable
--now sshd && systemctl restart sshd
Используйте код с осторожностью.


7. HQ-CLI (hq-cli.au-team.irpo)
bash
hostnamectl set-hostname hq-cli.au-team.irpo
timedatectl set-timezone Asia/Vladivostok
UUID=$(nmcli -t -f UUID,TYPE con show | grep ethernet | head -n1 | cut -d:
-f1)
nmcli con mod "$UUID" ipv4.method auto connection.autoconnect yes && nmcli
con up "$UUID"
Используйте код с осторожностью.


Финальная проверка (после настройки всех 6 машин)
• На HQ-RTR:
bash
vtysh -c "show ip ospf neighbor"
vtysh -c "show ip route ospf"
Используйте код с осторожностью.
(Должен отображаться сосед 2.2.2.2 в состоянии Full и маршрут до сети
192.168.10.0/28).
• На HQ-CLI:
bash
ip -br a
ping -c 2 ya.ru
ping -c 2 br-srv.au-team.irpo
ssh -p 2026 sshuser@hq-srv.au-team.irpo
Используйте код с осторожностью.
Нужна ли помощь с оформлением итогового отчёта (заполнением Таблицы 2 и
списком скриншотов для сдачи Модуля 1) или с переходом к Модулю 2?
