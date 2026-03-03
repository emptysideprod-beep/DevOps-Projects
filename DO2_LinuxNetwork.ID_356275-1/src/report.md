## Part 1. Инструмент ipcalc

### 1.1. Сети и маски
 #### 1.Адрес сети 192.167.38.54/13:
   >Network:   192.160.0.0/13

 #### 2.Перевод масок:
  **Маска 255.255.255.0 в префиксную и двоичную запись:**

   - /24
   - 11111111.11111111.11111111.00000000

  **Маска /15 в обычную и двоичную:**

   - 255.254.0.0
   - 11111111.11111110.00000000.00000000

  **Маска 11111111.11111111.11111111.11110000 в обычную и префиксную:**

   - 255.255.255.240
   - /28

 #### 3.Минимальный и максимальный хост в сети 12.167.38.4 при масках:**

  **Маска /8:**  

   - HostMin:   12.0.0.1
   - HostMax:   12.255.255.254

  **Маска 11111111.11111111.00000000.00000000:**
   - HostMin:   12.167.0.1
   - HostMax:   12.167.255.254

  **Маска 255.255.254.0:**
   - HostMin:   12.167.38.1
   - HostMax:   12.167.39.254

  **Маска /4:**
   - HostMin:   0.0.0.1
   - HostMax:   15.255.255.254

### 1.2. localhost**
 - **Возможность обратиться к приложению по следующим IP через localhost:**
  - 194.34.23.100 — Нет (Публичный IP, не входит в диапазон 127.0.0.0/8)
  - 127.0.0.2 — Да (входит в диапазон 127.0.0.0/8)
  - 127.1.0.1 — Да (входит в диапазон 127.0.0.0/8)
  - 128.0.0.1 — Нет (Публичный IP, не входит в диапазон 127.0.0.0/8)

### 1.3. Диапазоны и сегменты сетей**
- **1.Разделение IP-адресов на публичные и частные:**
  - 10.0.0.45 — Частный (входит в 10.0.0.0/8)
  - 134.43.0.2 — Публичный (не входит в частные диапазоны)
  - 192.168.4.2 — Частный (входит в 192.168.0.0/16)
  - 172.20.250.4 — Частный (входит в 172.16.0.0/12)
  - 172.0.2.1 — Публичный (172.0.0.0 не входит в 172.16.0.0/12)
  - 192.172.0.1 — Публичный (192.172.0.0 не входит в 192.168.0.0/16)
  - 172.68.0.2 — Публичный (172.68.0.0 не входит в 172.16.0.0/12)
  - 172.16.255.255 — Частный (входит в 172.16.0.0/12)
  - 10.10.10.10 — Частный (входит в 10.0.0.0/8)
  - 192.169.168.1 — Публичный (192.169.0.0 не входит в 192.168.0.0/16)
- **2.Определение возможных IP-адресов шлюза у сети 10.10.0.0/18:**
  - 10.0.0.1 — Нет (меньше HostMin)
  - 10.10.0.2 — Да (входит в диапазон)
  - 10.10.10.10 — Да (входит в диапазон)
  - 10.10.100.1 — Нет (больше HostMax)
  - 10.10.1.255 — Да (входит в диапазон)






## Part 2. Статическая маршрутизация между двумя машинами

 - **Вывод существующих интерфейсов ws1 и ws2:**

    ![ws1_ip](../misc/screenshots/ws1_ip.png)
    ![ws2_ip](../misc/screenshots/ws2_ip.png)
 
 - **Описание сетевого интеерфейса ws1 и ws2:**

   ![ws2_netplan](../misc/screenshots/ws1_netplan1.png)
   ![ws2_netplan](../misc/screenshots/ws2_netplan1.png)
 
 - **Команда:** sudo netplan apply

 - **Вывод интерфейсов после выполнеения команды ws1 и ws2:**

   ![ws1_netplan_aplly1](../misc/screenshots/ws1-netplan_apply1.png)
   ![ws2_netplan_aplly1](../misc/screenshots/ws2-netplan_apply1.png)

 ### 2.1. Добавление статического маршрута вручную
  - **Добавление маршрутов вручную командой sudo ip route add и проверка добавления нового ip:**

    ![ws1_ip_add](../misc/screenshots/ws1-ip_add.png)
    ![ws2_ip_add](../misc/screenshots/ws2-ip_add.png)

  - **Ping ws1 на ws2 и в обратную сторону:**

    ![ws1_ping_ws2](../misc/screenshots/ping_ws1_to_ws2.png)
    ![ws2_ping_ws1](../misc/screenshots/ping_ws2_to_ws1.png)

 ### 2.2. Добавление статического маршрута с сохранением
  - **Содержание файла /etc/netplan/00-installer-config.yaml после изменения в ws1 и ws2:**

    ![ws1_netplan_ws2](../misc/screenshots/ws1-netplan-ws2.png)
    ![ws2_netplan_ws1](../misc/screenshots/ws2-netplan-ws1.png)

  - **Ping ws1 на ws2 и в обратную сторону:**
  
    ![ws1_ping_ws2_2](../misc/screenshots/ws1-ping-ws2.png)
    ![ws2_ping_ws1_2](../misc/screenshots/ws2-ping-ws1.png)

## Part 3. Утилита iperf3
 ### 3.1. Скорость соединения
  #### Перевод единиц
   - **8 Mbps в MB/s:**
       8 Mbps ÷ 8 = 1 MB/

   - **s100 MB/s в Kbps:**
       100 MB/s × 8 = 800 Mbps 800 Mbps × 1000 = 800 000 Kbps

   - **1 Gbps в Mbps:**
       1 Gbps × 1000 = 1000 Mbps

  ### 3.2. Утилита iperf3
   #### Установка iperf3:
   > **Команда:** sudo apt install iperf3 -y
    

   #### Измерение скорости команда и вывод команд ws1(server), ws2(client):
   ![ws1-server](../misc/screenshots/speed-ws1-server.png)
   ![ws2-client](../misc/screenshots/speed-ws2-client.png)


   >**Результат скорости:** 10.0 Gbits/sec


   #### Измерение скорости команда и вывод команд ws1(client), ws2(server):
   ![ws1-client](../misc/screenshots/speed-ws1-client.png)
   ![ws2-server](../misc/screenshots/speed-ws2-server.png)

   >**Результат скорости:** 9.83 Gbits/sec

## Part 4. Сетевой экран
 ### 4.1. Утилита iptables
  
  - **Создал файл sudo nano /etc/firewall.sh на ws1 и ws2**
   > - Удаление всех правил в таблице «filter»
   > - Разрешение доступа к порту 22 (SSH) и 80 (HTTP)
   > - Разрешение echo reply(будет пинговаться) и запрет echo reply(не будет пинговаться) - на ws2 в обратном порядке

   ![ws1-filter](../misc/screenshots/ws1-filters.png)
   ![ws2-filter](../misc/screenshots/ws2-filters.png)
  
  - **Выполнил команды:**
   - sudo chmod +x /etc/firewall.sh (сделал файл исполняемым)
   - sudo /etc/firewall.sh (запустил файл)
   - sudo iptables -L -n -v (проверил применились ли правила)
  
  **Команды и вывод на скриншотах:**
   ![ws1-iptables](../misc/screenshots/ws1-iptables.png)
   ![ws2-iptables](../misc/screenshots/ws2-iptables.png)

  > **Разница между двумя стратериями:**
  > - **ws1 (запрет → разрешение):** Более безопасная стратегия. Первое правило DROP блокирует все echo-reply пакеты, второе правило ACCEPT никогда не достигается.
  > - **ws2 (разрешение → запрет):** Более гибкая стратегия. Первое правило ACCEPT разрешает echo-reply, второе правило DROP игнорируется для уже разрешенных пакетов.
 
 ### 4.2. Утилита nmap
  
  - **Ping ws1 -> ws2 и ws2 -> ws1:**

   ![ws1-ping-iptables](../misc/screenshots/ws1-ping-iptables.png)
   ![ws2-ping-iptables](../misc/screenshots/ws2-ping-iptables.png)

   >**Результат:**
     ws1 не пингуется с ws2


  - **nmap ws2 -> ws1:**

   ![ws2-nmap](../misc/screenshots/ws2-nmap.png)
   > **Показывает:** Host is up

## Part 5. Статическая маршрутизация сети

 ### 5.1. Настройка адресов машин

 - **Поднял 5 виртуальных машин:**
   - 3 рабочие станции: ws11, ws21, ws22
   - 2 маршрутизатора: r1, r2

 - **Настроил статические IP-адреса на всех машинах в файле `/etc/netplan/01-static.yaml` согласно схеме сети**

   ![ws11-netplan](../misc/screenshots/ws11_netplan.png)
   ![ws21-netplan](../misc/screenshots/ws21_netplan.png)
   ![ws22-netplan](../misc/screenshots/ws22_netplan.png)
   ![r1-netplan](../misc/screenshots/r1_netplan.png)
   ![r2-netplan](../misc/screenshots/r2_netplan.png)

 - **Применил конфигурацию сети:**
   - sudo netplan apply

 - **Проверил, что IP-адреса заданы корректно:**
   - ip -4 a

   ![ip-a-ws11](../misc/screenshots/ws11_ipa.png)
   ![ip-a-ws21](../misc/screenshots/ws21_ipa.png)
   ![ip-a-ws22](../misc/screenshots/ws22_ipa.png)
   ![ip-a-r1](../misc/screenshots/r1_ipa.png)
   ![ip-a-r2](../misc/screenshots/r2_ipa.png)

 - **Проверил сетевую связность:**
   - ping ws22 с ws21
   - ping r1 с ws11

   ![ws21-ping-ws22](../misc/screenshots/ws21-ping-ws22.png)
   ![ws11-ping-r1](../misc/screenshots/ws11-ping-r1.png)

---

 ### 5.2. Включение переадресации IP-адресов

  - **Включил IP forwarding на маршрутизаторах r1 и r2 (временно):**
   - sysctl -w net.ipv4.ip_forward=1

   ![ip-forward-temp](../misc/screenshots/r1_sys_ip_fwd.png)
   ![ip-forward-temp2](../misc/screenshots/r2_sys_ip_fwd.png)

  - **Включил IP forwarding на постоянной основе:**
   - добавил строку `net.ipv4.ip_forward = 1` в файл `/etc/sysctl.conf`
  
   **sysctl.conf в r1**

   ![sysctl-conf](../misc/screenshots/r1_sysconf.png)

   **Результат применения r1:**

   ![sysctl-conf-p](../misc/screenshots/r1-sysctl.png)

   **sysctl.conf в r1**

   ![sysctl-conf2](../misc/screenshots/r2_sysconf.png)

   **Результат применения r1:**

   ![sysctl-conf2-p](../misc/screenshots/r2_sysctl.png)


 ### 5.3. Установка маршрута по умолчанию

  - **Настроил маршрут по умолчанию на рабочей станции ws11 через маршрутизатор r1**
   - добавил default route в файл `/etc/netplan/01-static.yaml`

   ![ws11-default-route-netplan](../misc/screenshots/ws11_netplan_r1.png)
   ![ws21-default-route-netplan](../misc/screenshots/ws21_netplan_r2.png)
   ![ws22-default-route-netplan](../misc/screenshots/ws22_netplan_r2.png)

  - **Применил конфигурацию сети на ws11, ws21, ws22:**
   - sudo netplan apply

  - **Проверил наличие маршрута по умолчанию:**
   - ip r

   ![ws11-ip-r](../misc/screenshots/ws11_ipr.png)
   ![ws21-ip-r](../misc/screenshots/ws21_ipr.png)
   ![ws22-ip-r](../misc/screenshots/ws22_ipr.png)

  - **Пропинговал маршрутизатор r2 с ws11**
  
   ![ws11_ping_r2](../misc/screenshots/ws11_ping_r2.png)

  - **На маршрутизаторе r2 запустил перехват ICMP-трафика:**
   - sudo tcpdump -tn -i enp0s1 icmp

   ![r2-tcpdump-icmp](../misc/screenshots/r2_tcpdump.png)

   > **Результат:**  
   > В выводе tcpdump зафиксированы ICMP echo-запросы от ws11, что подтверждает корректную работу маршрута по умолчанию.
 
 ### 5.4. Добавление статических маршрутов

  - **Добавил статический маршрут на маршрутизаторе r1**
   - в сеть 10.20.0.0/26 через r2 (10.100.0.12)
   - добавил маршрут в файл `/etc/netplan/01-static.yaml` в описание интерфейса, подключённого к сети 10.100.0.0/16

   ![r1-netplan-static](../misc/screenshots/54r1_netplan.png)

  - **Добавил статический маршрут на маршрутизаторе r2**
   - в сеть 10.10.0.0/18 через r1 (10.100.0.11)
   - добавил маршрут в файл `/etc/netplan/01-static.yaml` в описание интерфейса, подключённого к сети 10.100.0.0/16

   ![r2-netplan-static](../misc/screenshots/54r2_netplan.png)

  - **Применил изменения конфигурации сети**
   - sudo netplan apply

  - **Проверил таблицы маршрутизации на r1 и r2**
   - ip r

   ![r1-ip-r](../misc/screenshots/54r1_ipr.png)
   ![r2-ip-r](../misc/screenshots/54r2_ipr.png)

  > **Результат:**  
  > На r1 появился маршрут в сеть 10.20.0.0/26 через 10.100.0.12.  
  > На r2 появился маршрут в сеть 10.10.0.0/18 через 10.100.0.11.

  - **Проверил маршруты на рабочей станции ws11**
   - ip r list 10.10.0.0/18
   - ip r list 0.0.0.0/0

   ![ws11-ip-r-list1](../misc/screenshots/54ws11_ipr_list1.png)
   ![ws11-ip-r-list2](../misc/screenshots/54ws11_ipr_list2.png)

  > **Почему выбран маршрут 10.10.0.0/18, а не 0.0.0.0/0:**  
  > В Linux используется правило Longest Prefix Match.  
  > Маршрут 10.10.0.0/18 является более специфичным (длинный префикс), чем маршрут по умолчанию 0.0.0.0/0.  
  > Поэтому система выбирает именно его, даже несмотря на наличие default-маршрута.

 ### 5.5. Построение списка маршрутизаторов

  - **Запустил перехват сетевого трафика на маршрутизаторе r1**
   - sudo tcpdump -tnv -i enp0s1

   ![r1-tcpdump-5-5](../misc/screenshots/55r1_tcpdump.png)

  - **Выполнил трассировку маршрута с рабочей станции ws11 до ws21**
   - traceroute 10.20.0.10

   ![ws11-traceroute-5-5](../misc/screenshots/55ws11_trace.png)

  > **Результат:**  
  > 1. 10.10.0.1 — маршрутизатор r1  
  > 2. 10.100.0.12 — маршрутизатор r2  
  > 3. 10.20.0.10 — рабочая станция ws21  

 - **Объяснение принципа работы traceroute**

  > Утилита traceroute отправляет UDP-пакеты с постепенно увеличивающимся значением TTL (Time To Live).  
  > Каждый маршрутизатор уменьшает TTL на 1.  
  > Когда TTL становится равным 0, маршрутизатор отбрасывает пакет и отправляет ICMP-сообщение "Time Exceeded".  
  > По этим ICMP-ответам определяется последовательность маршрутизаторов на пути следования пакета.  
  > В выводе tcpdump на r1 видно прохождение UDP-пакетов от 10.10.0.2 к 10.20.0.10 и ответы ICMP, что подтверждает участие r1 в маршрутизации.

 ### 5.6. Использование протокола ICMP при маршрутизации

  - **Запустил перехват ICMP-трафика на маршрутизаторе r1**
   - sudo tcpdump -n -i enp0s1 icmp

   ![r1-tcpdump-5-6](../misc/screenshots/56r1_tcp.png)

  - **Выполнил пинг несуществующего IP-адреса с ws11**
   - ping -c 1 10.30.0.111

   ![ws11-ping-5-6](../misc/screenshots/56ws11_ping.png)

  > **Результат:**  
  > В tcpdump наблюдается отправка ICMP Echo Request от 10.10.0.2  
  > и ICMP-сообщение Destination Unreachable в ответ.  
  > Это подтверждает использование протокола ICMP для уведомления об ошибке маршрутизации.

## Part 6. Динамическая настройка IP с помощью DHCP

 ### 6.1. Настройка DHCP-сервера на r2

  - Установил DHCP-сервер:
    - sudo apt install isc-dhcp-server

  - Настроил файл /etc/dhcp/dhcpd.conf:

```bash
subnet 10.100.0.0 netmask 255.255.0.0 {}

subnet 10.20.0.0 netmask 255.255.255.192 {
  range 10.20.0.2 10.20.0.50;
  option routers 10.20.0.1;
  option domain-name-servers 10.20.0.1;
}
```

 ![r2-dhcpd-conf](../misc/screenshots/6r2-dhcpd.png)

  - Прописал DNS в /etc/resolv.conf:

   nameserver 8.8.8.8

 ![r2-resolv-conf](../misc/screenshots/6r2-resolv.png)

  - Перезапустил службу DHCP:

   - sudo systemctl restart isc-dhcp-server
   - sudo systemctl status isc-dhcp-server --no-pager

 ![r2-dhcp-status](../misc/screenshots/6r2-retart-status-dhcp.png)


 ### 6.2. Получение IP по DHCP на ws21

  - Настроил netplan:

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s1:
     dhcp4: true
```

 - Применил конфигурацию:
   - sudo netplan apply
   - sudo reboot

 - Проверил получение IP:
   - ip a

 ![ws21-ip-dhcp](../misc/screenshots/6ws21-ipa.png)

 - Проверил соединение с ws22:
   - ping 10.20.0.X

 ![ws21-ping-ws22](../misc/screenshots/6ws21-ping-ws22.png)


 ### 6.3. Жёсткая привязка IP по MAC (ws11)

  - Изменил netplan на ws11:

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s1:
      macaddress: 10:10:10:10:10:BA
      dhcp4: true
```

 ![ws11-netplan-mac](../misc/screenshots/6ws11-netplan.png)

  - Настроил DHCP на r1:

  - Настроил DHCP на r1:

```bash
subnet 10.10.0.0 netmask 255.255.192.0 {
    option routers 10.10.0.1;
    option domain-name-servers 10.10.0.1;

    host ws11 {
        hardware ethernet 10:10:10:10:10:BA;
        fixed-address 10.10.0.2;
    }
}
```

 ![r1-dhcp-mac](../misc/screenshots/6r1-dhcpd.png)

  - Обновил IP:
   - sudo dhclient -r enp0s1
   - sudo dhclient enp0s1
   - ip a

 ![ws11-ip-fixed](../misc/screenshots/6ws11-ipa-r1.png)


 ### 6.4. Обновление IP на ws21

  - IP до обновления:
   - ip a

 ![ws21-ip-before](../misc/screenshots/6ws21-ipa-bef.png)

 - Освободил и повторно запросил адрес:
   - sudo dhclient -r enp0s1
   - sudo dhclient enp0s1

  - IP после обновления:
   - ip a

 ![ws21-ip-after](../misc/screenshots/6ws21-ipa-aft.png)

 - Использованные опции DHCP-сервера:
   - range(Определяет диапазон IP-адресов, которые DHCP-сервер может выдавать клиентам автоматически.)
   - option routers(Указывает шлюз по умолчанию (default gateway), который будет передан клиенту.)
   - option domain-name-servers(Определяет DNS-сервер, который будет использовать клиент для разрешения доменных имён.)
   - hardware ethernet(Указывает MAC-адрес конкретного клиента в блоке host.)
   - fixed-address(Закрепляет конкретный IP-адрес за указанным MAC-адресом.)

## Part 7. NAT

 ### 7.1 Настройка Apache

  - Изменил файл `/etc/apache2/ports.conf` на ws22 и r1  
   Заменил строку: Listen 80
   на: Listen 0.0.0.0:80

 ![ws22-ports-conf](../misc/screenshots/7ws22-apache-conf.png)
 ![r1-ports-conf](../misc/screenshots/7r1-apache-conf.png)

  - Запустил Apache на ws22 и r1:
   sudo service apache2 start

 ![ws22-apache-start](../misc/screenshots/7ws22-apache-start.png)
 ![r1-apache-start](../misc/screenshots/7r1-apache-start.png)

 ### 7.2 Базовые правила firewall на r2

 - Создан файл firewall с правилами:
```bash
#!/bin/bash

iptables -F
iptables -F -t nat
iptables --policy FORWARD DROP
``` 
 - Запуск:
   sudo chmod +x firewall.sh
   sudo ./firewall.sh
 
  ![r2-firewall](../misc/screenshots/7r2-firewall.png)
  ![r2-start-firewall](../misc/screenshots/7r2-start-firewall.png)


 - Проверка соединения c r1:
   ping 10.20.0.20(ws22)
  
  > **Результат:**  
  > При политике `FORWARD DROP` маршрутизируемые пакеты блокируются.  
  > ws22 не пингуется с r1.

 ![ping-blocked](../misc/screenshots/7r1-ping-ws22.png)

 ### 7.3 Разрешение ICMP

  - Добавлено правило:

```bash
iptables -A FORWARD -p icmp -j ACCEPT
```

 ![r2-firewall2](../misc/screenshots/7r2-firewall2.png)

 - После запуска firewall проверка с r1:
   ping 10.20.0.20(ws22)

 > **Результат:**  
 > После разрешения ICMP ws22 успешно пингуется с r1.

 ![ping-allowed](../misc/screenshots/7r1-ping-ws22-2.png)

 ### 7.4 Настройка SNAT (маскарадинг)

  - Добавлено правило:

```bash
iptables -t nat -A POSTROUTING -s 10.20.0.0/26 -o enp0s2 -j MASQUERADE
iptables -A FORWARD -s 10.20.0.0/26 -j ACCEPT
iptables -A FORWARD -d 10.20.0.0/26 -m state --state ESTABLISHED,RELATED -j ACCEPT
```

  ![r2-firewall3](../misc/screenshots/7r2-firewall3.png)

  Это правило:
   - Маскирует локальные IP сети 10.20.0.0/26
   - Позволяет машинам за r2 выходить во внешнюю сеть

  - Проверка TCP-соединения (SNAT):
   С ws22:
   telnet 10.10.0.1 80

 ![snat-telnet](../misc/screenshots/7ws22-telnet-snat.png)

  > **Результат:**  
  > TCP-соединение успешно устанавливается.  
  > SNAT работает корректно.

 ### 7.5 Настройка DNAT

  - Добавлено правило:

```bash
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.20.0.20:80
iptables -A FORWARD -p tcp -d 10.20.0.X --dport 80 -j ACCEPT
```

   ![r2-firewall4](../misc/screenshots/7r2-firewall4.png)

   Это правило:
     - Перенаправляет входящие соединения на r2:8080
     - На веб-сервер Apache, запущенный на ws22 (порт 80)

  - Проверка TCP-соединения (DNAT):
   С r1:
   telnet 10.100.0.12 8080

  ![dnat-telnet](../misc/screenshots/7r1-telnet-dnat.png)

  > **Результат:**  
  > TCP-соединение успешно устанавливается.  
  > DNAT корректно перенаправляет трафик на ws22.

## Part 8. Дополнительно. Знакомство с SSH Tunnels

 - запустил firewall.sh на r2

 ![r2-start-firewall](../misc/screenshots/8r2_start_firewall.png)

 - на ws22:

  ```bash
  /etc/apache2/ports.conf
  ``` 
  - заменил Listen 0.0.0.0:80 на Listen 127.0.0.1:80
  - sudo service apache2 restart
  - ss -tulnp | grep 80
  
  >tcp слушает 1270.0.0.1:80 и недоступен напрямую из сети.

  ![r2-apache-ports](../misc/screenshots/8ws22-apache-ports.png)
  
 ### Local TCP forwarding
  
  - С машины ws21 выполненил локальное пробрасывание порта:

  ```bash
  ssh -L 8080:127.0.0.1:80 user@10.20.0.20
  ```

  > **Где:**
  > - 8080 — локальный порт на ws21
  > - 127.0.0.1:80 — Apache на ws22
  > - 10.20.0.20 — IP ws22

 ![ws21-ssh-ws22](../misc/screenshots/8ws21-ssh-ws22.png)

  - Во втором терминале ws21 выполненил проверку:
  
  ```bash
  telnet 127.0.0.1 8080
  ```
  ![ws21-telnet-ws22](../misc/screenshots/8ws21-telnet-ws22.png)

  >TCP-соединение успешно устанавливается.
  >Доступ к Apache на ws22 получен через SSH-туннель.

 ### Remote TCP forwarding

  - С машины ws22 выполненил удалённое пробрасывание порта:

  ```bash
  ssh -R 9090:127.0.0.1:80 user@10.10.0.2
  ```

  > **Где:**
  > - 9090 — порт, открываемый на ws11
  > - 127.0.0.1:80 — Apache на ws22
  > - 10.10.0.2 — IP ws11

 ![ws22-ssh-ws11](../misc/screenshots/8ws22-ssh-ws11.png)

  - Во втором терминале ws11 выполненил проверку:
  
  ```bash
  telnet 127.0.0.1 9090
  ```
  ![ws11-telnet-ws22](../misc/screenshots/8ws11-telnet-ws22.png)

  >TCP-соединение успешно устанавливается.
  >Доступ к Apache на ws22 получен через Remote SSH Tunnel.


