<html>
<body>
<!--StartFragment--><header class="entry-header" style="box-sizing: inherit; overflow-wrap: break-word; color: rgb(34, 34, 34); font-family: -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 17px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h1 class="entry-title" itemprop="headline" style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px; font-family: inherit; font-size: 42px; font-style: inherit; font-weight: 400; line-height: 1.2em; text-transform: none;">Решение первого модуля Демоэкзамена СиСА 2025</h1><div class="entry-meta" style="box-sizing: inherit; font-size: 14.45px; margin-top: 0.5em; line-height: 1.5; color: rgb(87, 87, 96);"></div></header><div class="entry-content" itemprop="text" style="box-sizing: inherit; counter-reset: footnotes 0; margin-top: 2em; color: rgb(34, 34, 34); font-family: -apple-system, system-ui, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 17px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Задание:<br style="box-sizing: inherit;">Необходимо разработать и настроить инфраструктуру информационно­коммуникационной системы согласно предложенной топологии (см. Рисунок 1). Задание включает базовую настройку устройств:</p><ul class="wp-block-list" style="box-sizing: border-box; margin: 0px 0px 1.5em 3em; padding: 0px; border: 0px; list-style: disc;"><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">присвоение имен устройствам,</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">расчет IP-адресации,</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">настройку коммутации и маршрутизации.</li></ul><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">В ходе проектирования и настройки сетевой инфраструктуры следует вести отчет о своих действиях, включая таблицы и схемы, предусмотренные в задании. Итоговый отчет должен содержать одну таблицу и пять отчетов о ходе работы. Итоговый отчет по окончании работы следует сохранить на диске рабочего места.</p><div class="wp-block-image" style="box-sizing: inherit;"><figure class="aligncenter size-full" style="margin: 0px auto; box-sizing: inherit; padding: 0px; border: 0px; clear: both; display: table; max-width: 100%; height: auto;"><img fetchpriority="high" decoding="async" width="596" height="831" src="https://friend4all-net.ru/wp-content/uploads/2025/06/image.png" alt="" class="wp-image-78" srcset="https://friend4all-net.ru/wp-content/uploads/2025/06/image.png 596w, https://friend4all-net.ru/wp-content/uploads/2025/06/image-215x300.png 215w" sizes="(max-width: 596px) 100vw, 596px" style="box-sizing: border-box; height: auto; max-width: 100%; vertical-align: bottom;"></figure></div><p class="has-text-align-center" style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px; text-align: center;">Рисунок 1. Топология сети</p><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Что надо сделать для первого модуля<br style="box-sizing: inherit;">Общее:<br style="box-sizing: inherit;">Адресация<br style="box-sizing: inherit;">6 сетей:</p><figure class="wp-block-table" style="margin: 0px; box-sizing: inherit; padding: 0px; border: 0px; overflow-x: auto;">
Название | Адресация | VLAN
-- | -- | --
ISP-HQ | 172.16.4.0/28 | —
ISP-BR | 172.16.5.0/28 | —
HQ-SRV | 192.168.1.0/26 | 100
HQ-CLI | 192.168.2.0/28 | 200
HQ-MGMT | 192.168.3.0/29 | 999
BR | 192.168.4.0/27 | —

</figure><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Все последующие задания разделяются пустой строкой</p><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка ISP</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">hostnamectl hostname ISP.au-team.irpo

cd /etc/net/ifaces
mkdir ens19 ens20
echo "TYPE=eth" &gt;&gt; ens19/options
echo "172.16.4.1/28" &gt;&gt; ens19/ipv4address
echo "TYPE=eth" &gt;&gt; ens20/options
echo "172.16.5.1/28" &gt;&gt; ens20/ipv4address
systemctl restart network

echo "net.ipv4.ip_forwarding=1" &gt;&gt; /etc/sysctl.conf
sysctl -p

apt-get update &amp;&amp; apt-get install firewalld -y
firewall-cmd --zone=external --change-interface=ens18
firewall-cmd --zone=trusted --change-interface=ens19
firewall-cmd --zone=trusted --change-interface=ens20
firewall-cmd --runtime-to-permanent

timedatectl set-timezone Asia/Yekaterinburg</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Данная настройка включает в себя:</p><ol class="wp-block-list" style="box-sizing: border-box; margin: 0px 0px 1.5em 3em; padding: 0px; border: 0px; list-style: decimal;"><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройку доменного имени</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройку сети</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Включение маршрутизации пакетов</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Установку и настройку сетевого экрана для NAT</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройку часового пояса</li></ol><hr class="wp-block-separator has-alpha-channel-opacity" style="box-sizing: inherit; margin: 40px 0px; padding: 0px; border-top: 2px solid; border-right: none; border-bottom: none; border-left: none; border-image: initial; background-color: rgba(0, 0, 0, 0.1); height: 1px;"><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка HQ-RTR</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">hostname HQ-RTR
ip domain-name au-team.irpo

int ISP
ip add 172.16.4.2/28
int SRV
ip add 192.168.1.1/26
int CLI
ip add 192.168.2.1/28
int MGMT
ip add 192.168.3.1/29

port te0
service-instance ISP
encap untagged
connect ip int ISP
port te1
service-instance SRV
encap dot1q 100
rewrite pop 1
connect ip int SRV
port te1
service-instance CLI
encap dot1q 200
rewrite pop 1
connect ip int CLI
port te1
service-instance MGMT
encap dot1q 999
rewrite pop 1
connect ip int MGMT

username net_admin
password P@ssw0rd
role admin
activate

interface tunnel.1
ip address 10.10.10.1/30
ip tunnel 172.16.4.2 172.16.5.2 mode gre

ip route 0.0.0.0/0 172.16.4.1

router ospf 1
network 10.10.10.0 0.0.0.3 area 0.0.0.0
network 192.168.0.0 0.0.255.255 area 0.0.0.0
interface tunnel.1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 Demo2025
ip ospf network point-to-point


ip pool CLI 192.168.2.2-192.168.2.14
dhcp-server 1
pool CLI 1
dns 192.168.0.2
domain-name au-team.irpo
gateway 192.168.2.1
mask 255.255.255.240
interface CLI
dhcp-server 1

ip nat pool HQ 192.168.1.1-192.168.3.254
ip nat source dynamic inside-to-outside pool HQ overload interface ISP
interface ISP
ip nat outside
interface SRV
ip nat inside
interface CLI
ip nat inside
interface MGMT
ip nat inside

ntp timezone utc+5
</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Эти настройки включают в себя:</p><ol class="wp-block-list" style="box-sizing: border-box; margin: 0px 0px 1.5em 3em; padding: 0px; border: 0px; list-style: decimal;"><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройку имени и доменного имени</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Создание сетевых интерфейсов</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Привязка интерфейсов к сетевым портам</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Создание пользователя</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Создание сетевого туннеля</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Создание маршрута по умолчанию</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка OSPF</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка DHCP</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка NAT</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка часового пояса</li></ol><hr class="wp-block-separator has-alpha-channel-opacity" style="box-sizing: inherit; margin: 40px 0px; padding: 0px; border-top: 2px solid; border-right: none; border-bottom: none; border-left: none; border-image: initial; background-color: rgba(0, 0, 0, 0.1); height: 1px;"><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка BR-RTR</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">hostname BR-RTR
ip domain-name au-team.irpo

int ISP
ip add 172.16.5.2/28
int BR
ip add 192.168.4.1/27

port te0
service-instance ISP
encap untagged
connect ip int ISP
port te1
service-instance BR
encap untagged
connect ip int BR

interface tunnel.1
ip mtu 1400
ip address 10.10.10.2/30
ip tunnel 172.16.5.2 172.16.4.2 mode gre

ip route 0.0.0.0/0 172.16.5.1

router ospf 1
network 10.10.10.0 0.0.0.3 area 0.0.0.0
network 192.168.4.0 0.0.0.255 area 0.0.0.0
interface tunnel.1
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 Demo2025
ip ospf network point-to-point

ip nat pool HQ 192.168.4.1-192.168.4.254
ip nat source dynamic inside-to-outside pool HQ overload
interface ISP
ip nat outside
interface BR
ip nat inside

ntp timezone utc+5

username net_admin
password P@ssw0rd
role admin
activate</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка BR-RTR идентична HQ-RTR за исключением отсутствия VLAN на портах и настройки DHCP сервера</p><hr class="wp-block-separator has-alpha-channel-opacity" style="box-sizing: inherit; margin: 40px 0px; padding: 0px; border-top: 2px solid; border-right: none; border-bottom: none; border-left: none; border-image: initial; background-color: rgba(0, 0, 0, 0.1); height: 1px;"><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка HQ-SRV</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">hostnamectl hostname HQ-SRV.au-team.irpo

cd /etc/net/ifaces
mkdir ens18
echo "TYPE=eth" &gt;&gt; ens18/options
echo "192.168.1.2/26" &gt;&gt; ens18/ipv4address
echo "default via 192.168.1.1" &gt;&gt; ens18/ipv4route
echo "nameserver 8.8.8.8" &gt;&gt; ens18/resolv.conf  #так должно быть, иначе на скачаете пакеты для DNS


useradd -m -u 1010 sshuser
passwd sshuser
usermod -aG wheel sshuser

EDITOR=mcedit visudo
раскомментировать (удалить #) на строке WHEEL_USERS ALL=(ALL:ALL) NOPASSWD: ALL

cd /etc/openssh
mcedit sshd_config
Дописать следующие строки
Port 2024
MaxAuthTries 2
Banner /etc/openssh/banner
AllowUsers sshuser
Выполнить команду
echo "Authorized access only" &gt;&gt; /etc/openssh/banner

timedatectl set-timezone Asia/Yekaterinburg</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройки включают:</p><ol class="wp-block-list" style="box-sizing: border-box; margin: 0px 0px 1.5em 3em; padding: 0px; border: 0px; list-style: decimal;"><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройку доменного имени</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройку сети</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Создание пользователя (и добавление прав на sudo)</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка беспарольного sudo</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка SSH</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Настройка часового пояса</li></ol><hr class="wp-block-separator has-alpha-channel-opacity" style="box-sizing: inherit; margin: 40px 0px; padding: 0px; border-top: 2px solid; border-right: none; border-bottom: none; border-left: none; border-image: initial; background-color: rgba(0, 0, 0, 0.1); height: 1px;"><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка BR-SRV</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">hostnamectl hostname BR-SRV.au-team.irpo

cd /etc/net/ifaces
mkdir ens18
echo "TYPE=eth" &gt;&gt; ens18/options
echo "192.168.4.2/26" &gt;&gt; ens18/ipv4address
echo "default via 192.168.4.1" &gt;&gt; ens18/ipv4route
echo "nameserver 192.168.1.2" &gt;&gt; ens18/resolv.conf

useradd -m -u 1010 sshuser
passwd sshuser
usermod -aG wheel sshuser

EDITOR=mcedit visudo
раскомментировать (удалить #) на строке WHEEL_USERS ALL=(ALL:ALL) NOPASSWD: ALL

cd /etc/openssh
mcedit sshd_config
Дописать следующие строки
Port 2024
MaxAuthTries 2
Banner /etc/openssh/banner
AllowUsers sshuser
Выполнить команду
echo "Authorized access only" &gt;&gt; /etc/openssh/banner

timedatectl set-timezone Asia/Yekaterinburg</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка идентична настройке HQ-SRV (только адреса различаются)</p><hr class="wp-block-separator has-alpha-channel-opacity" style="box-sizing: inherit; margin: 40px 0px; padding: 0px; border-top: 2px solid; border-right: none; border-bottom: none; border-left: none; border-image: initial; background-color: rgba(0, 0, 0, 0.1); height: 1px;"><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">Настройка DNS на HQ-SRV</p><ol class="wp-block-list" style="box-sizing: border-box; margin: 0px 0px 1.5em 3em; padding: 0px; border: 0px; list-style: decimal;"><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Установите требуемые пакеты: apt-get update &amp;&amp; apt-get install bind nano bind-utils -y</li><li style="box-sizing: inherit; margin: 0px; padding: 0px; border: 0px;">Отредактируйте следующие параметры в файле /etc/bind/options.conf (не забывайте про «;»)</li></ol><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">listen-on { 127.0.0.1; }; на listen-on { any; };
//forwarders { }; на forwarders { 8.8.8.8;};</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">3. Допишите следующие строки к файлу /etc/bind/local.conf</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">zone "au-team.irpo" {
	type master;
	file "/etc/bind/zone/au.db";
};
zone "168.192.in-addr.arpa" {
	type master;
	file "/etc/bind/zone/rev-au.db";
};</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">4. Создайте файл зоны по пути /etc/bind/zone/au.db со следующим текстом:</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">$TTL    1D
@       IN      SOA     au-team.irpo. root.au-team.irpo. (
                                $DATE      ; serial
                                12H             ; refresh
                                1H              ; retry
                                1W              ; expire
                                1H              ; ncache
                        )
        IN	NS      au-team.irpo.
        IN	A	192.168.1.2
HQ-RTR	IN	A	192.168.1.1
HQ-SRV	IN	A	192.168.1.2
HQ-CLI	IN	A	192.168.2.2
BR-RTR	IN	A	192.168.4.1
BR-SRV	IN	A	192.168.4.2
moodle	IN	CNAME	HQ-RTR
wiki	IN	CNAME	HQ-RTR</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">5. Создайте файл обратной зоны по пути /etc/bind/zone/rev-au.db со следующим текстом:</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">$TTL    1D
@       IN      SOA     au-team.irpo. root.au-team.irpo. (
                                $DATE      ; serial
                                12H             ; refresh
                                1H              ; retry
                                1W              ; expire
                                1H              ; ncache
                        )
        IN      NS      au-team.irpo.
1.1	IN	PTR		HQ-RTR.au-team.irpo.
2.1	IN	PTR		HQ-SRV.au-team.irpo.
2.2	IN	PTR		HQ-CLI.au-team.irpo.</code></pre><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">6. Перезапустите DNS-сервер командой systemctl restart bind</p><p style="box-sizing: inherit; margin: 0px 0px 1.5em; padding: 0px; border: 0px;">7. Замените используемый DNS сервер в настройках сети, и перезапустите ее</p><pre class="wp-block-code" style="box-sizing: border-box; margin: 0px 0px 1.5em; padding: 20px; border: 0px; background: rgba(0, 0, 0, 0.05); font-family: inherit; font-size: inherit; line-height: normal; overflow: auto; max-width: 100%;"><code style="box-sizing: inherit; font-style: normal; font-variant: normal; font-size-adjust: none; font-kerning: auto; font-optical-sizing: auto; font-feature-settings: normal; font-variation-settings: normal; font-weight: normal; font-stretch: normal; font-size: 15px; line-height: normal; font-family: inherit; display: block; overflow-wrap: break-word; white-space: pre-wrap;">echo "nameserver 192.168.1.2" &gt; /etc/net/ifaces/ens18/resolv.conf
systemctl restart network</code></pre></div><!--EndFragment-->
</body>
</html>