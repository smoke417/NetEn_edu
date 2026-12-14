#  **Базовая настройка коммутатора**

##  *Цель*:
создать сеть и настроить основные параметры устройства.

##  *Задачи*:
  1. Проверка конфигурации коммутатора по умолчанию;
  2. Базовая настройка основных параметров устройств:
       - настройка базовых параметров коммутатора;
       - настройка IP-адреса для ПК;
  3. Проверка сетевых подключений:
       - отобразить конфигурацию устройств;
       - протестировать сквозное соединение, отправив эхо-запрос;
       - протестировать возможности удаленного управления с помощью Telnet.
  
##  *Решение*:
  1. [Создание сети](#1-создание-сети).
  2. [Конфигурация по умолчанию](#2-конфигурация-по-умолчанию):
      - [Текущая и стартовая конфигурации](#текущая-и-стартовая-конфигурации);
      - [VLAN1](#vlan1);
      - [Версия ОС](#версия-ос);
      - [Интерфейс FastEthernet 0/6](#интерфейс-fastethernet-06);
      - [Flash-память](#flash-память).
  3. [Базовая настройка](#3-базовая-настройка):
      - [Настройка коммутатора](#настройка-коммутатора);
      - [Настройка PC](#настройка-pc);
  4. [Проверка подключений](#4-проверка-подключений):
      - [PING](#ping);
      - [TELNET](#telnet).
##   1. Создание сети
Данная лабораторная работа выполняется на основе следующей схемы, выполненная в Cisco Packet Tracer:

![](img/topology_lab1.png)  
В роли коммутатора был выбран Cisco Catalyst 2960-24TT.
  
Адресный план лабораторного стенда:

| Устройство | Интерфейс| IP-адрес / префикс |
| -----------|:--------:| ------------------:|
| S1         | VLAN 1   | 192.168.1.2 /24    |
| PC-A       | NIC      | 192.168.1.10 /24   |


##   2. Конфигурация по умолчанию

###   Текущая и стартовая конфигурации  
  Командой `show running-config` в привилегированном режиме просмотрим текущую конфигурацию устройства. На коммутаторе не производилась базовая настройка, поэтому текущая конфигурация будет являться конфигурацией по умолчанию.  
![](img/default_config1.png)
![](img/default_config2.png)

Согласно текущей конфигурации устройства, у коммутатора:
  - 24 интерфейса FastEthernet и 2 интерфейса GigabitEthernet;
  - у интерфейса Vlan1 не задан IP-адрес, а также Vlan1 выключен
    ```
    interface Vlan1  
    no ip address  
    shutdown
    ```
  - не настроена, но есть возможность подключения консольной линии
    ```
    line con 0;
    ```
  - в наличии 16 виртуальных терминальных линий (vty)
    ```
    line vty 0 4  
    login  
    line vty 5 15  
    login  
    ```
Командой `show sturtup-config` в привилегированном режиме просмотрим файл загрузочной конфигурации.
![](img/sturtup_config.png)  
В результате выполнения данной команды выводится сообщение `startup-config is not present`. Это означает, что на коммутаторе нет сохранённого файла загрузочной конфигурации.  

  ###   VLAN1
Командой `show ip  interface vlan 1` в привилегированном режиме можно посмотреть состояние интерфейса Vlan1.  
В результате выполнения получаем следующее:  
  ```
  Switch#sh ip int vlan 1  
  Vlan1 is administratively down, line protocol is down  
  Internet protocol processing disabled
  ```
В конфигурации по умолчания в коммутаторе "из коробки" интерфейс Vlan1 выключен. И включать его необходимо вручную, так как, подключив PC к порту fa0/6 коммутатора, результат был тот же.  

Вручную включение интерфейса Vlan1 производится командой `no shutdown`:
  ```
  S1>en  
  S1#conf t  
  S1(config)#int vlan1  
  S1(config-if)#no shutdown  
  ```

После включения интерфейса Vlan1 вручную, до подключения PC к порту fa0/6 коммутатора результат выполнения команды `show ip  interface vlan 1` был следующим:  

  ```
  Switch#sh ip int vlan 1  
  Vlan1 is up, line protocol is down  
  Internet protocol processing disabled  
  ```
Видно, что интерфейс включён, протокол канального уровня не работает (ни к одному интерфейсу ничего не подключено), и у этого интерфейса нет IP-адреса.  
Однако, после подключения PC к порту fa0/6 коммутатора наблюдаем следующие сообщения.  
  
![](img/fa06.png)  

И если снова посмотреть конфигурацию интерфейса Vlan1, то видно следующее:
  ```
  Switch#sh ip int vlan 1
  Vlan1 is up, line protocol is up
  Internet protocol processing disabled
  ```
Сейчас всё, кроме IP составляющей, находится в состоянии "up".

###   Версия ОС  
Для просмотра информации об операционной системе коммутатора необходимо воспользоваться командой `show version` в привилегированном режиме.  

![](img/version_OS.png)  
Коммутатор находится под управлением Cicso IOS Version 15.0 (2) SE4  

###   Интерфейс FastEthernet 0/6  
К интерфейсу FastEthernet 0/6 планируется подключение PC, посмотрим конфигурацию интерфейса до подключения с помощью команды `show interface fastEthernet 0/6`  в привилегированном режиме.  
![](img/config_fa06.png)  
Сейчас к интерфейсу ничего не подключено, поэтому он выключен. Как только к порту подключается устройство, интерфейс автоматические переходит в состояние "up".  
  
Подключаем PC патчкордом к порту и наблюдаем изменения.  
![](img/config_fa06aft.png)  
По строчке `FastEthernet0/6 is up, line protocol is up (connected)` заметны изменения. Интерфейс включился автоматически после подключения устройства к нему. Также можно заметить, что интерфейс перешёл из `Half-duplex` в `Full-duplex`.

###   Flash-память
Изучим flash-память, использовав команду `show flash`  
![](img/flash-mem.png)  
`2960-lanbasek9-mz.150-2.SE4.bin` - имя образа Cisco IOS.  

##   3. Базовая настройка  
###   Настройка коммутатора  
В базовые настройки коммутатора входит: создание правил авторизации, изменение имени устройства, создание подключения по telnet (подключения протокола telnet к vty, задание IP-адреса интерфейса vlan 1).  
Как пример, приведу настройки IP-адреса vlan 1:
  ```
  interface vlan 1  
  ip address 192.168.1.2 255.255.255.0 
  no shutdown  
  exit  
  ```  
Остальные настройки приведены в файле S1 в [папке](config/).  

Ниже приведена конфигурация коммутатора после базовой настройки:
  ```
  S1>en
  S1#show running-config
  Building configuration...
  
  Current configuration : 1317 bytes
  !
  version 15.0
  no service timestamps log datetime msec
  no service timestamps debug datetime msec
  service password-encryption
  !
  hostname S1
  !
  enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
  !
  !
  !
  no ip domain-lookup
  !
  !
  !
  spanning-tree mode pvst
  spanning-tree extend system-id
  !
  interface FastEthernet0/1
  !
  interface FastEthernet0/2
  !
  interface FastEthernet0/3
  !
  interface FastEthernet0/4
  !
  interface FastEthernet0/5
  !
  interface FastEthernet0/6
  !
  interface FastEthernet0/7
  !
  interface FastEthernet0/8
  !
  interface FastEthernet0/9
  !
  interface FastEthernet0/10
  !
  interface FastEthernet0/11
  !
  interface FastEthernet0/12
  !
  interface FastEthernet0/13
  !
  interface FastEthernet0/14
  !
  interface FastEthernet0/15
  !
  interface FastEthernet0/16
  !
  interface FastEthernet0/17
  !
  interface FastEthernet0/18
  !
  interface FastEthernet0/19
  !
  interface FastEthernet0/20
  !
  interface FastEthernet0/21
  !
  interface FastEthernet0/22
  !
  interface FastEthernet0/23
  !
  interface FastEthernet0/24
  !
  interface GigabitEthernet0/1
  !
  interface GigabitEthernet0/2
  !
  interface Vlan1
  ip address 192.168.1.2 255.255.255.0
  !
  banner motd ^C
  Unauthorized access is strictly prohibited. ^C
  !
  !
  !
  line con 0
   password 7 0822455D0A16
   logging synchronous
   login
  !
  line vty 0 4
   password 7 0822455D0A16
   login
   transport input telnet
  line vty 5 15
   login
  !
  !
  !
  !
  end
  ```  
*Для подключения по telnet или через порт console установлен пароль **cisco***.  
*Для входа в привилегированный режим установлен пароль **class***.  


###   Настройка PC

На PC-A необходимо изменить настройки IP-адреса и маски подсети. По таблице адресного плана для PC-A IP-адрес: 192.168.1.10 с маской подсети 255.255.255.0.  
![](img/IP-addPC.png)

##   4. Проверка подключений  
###   PING

Самая базовая и первостепенная проверка - запуск эхо-запроса через команду `ping`.  

*От PC-A до коммутатора*  
![](img/ping_pc-to-sw.png)  

*От коммутатора до PC-A*  
![](img/ping_sw-to-pc.png)  
Эхо-запросы в одну и обратную стороны показали положительный результат, что подтверждает .  

###   TELNET  
Telnet - протокол для подключения к удалённым устройствам, не является засекреченным соединением. Прописывая команду `telnet` с последующим указанием IP-адреса удалённого устройства в командной строке на PC, получается подключение к устройству, к которому нет физического доступа.  
![](img/telnet.png)  
Как видно, подключение к коммутатору по Telnet произошло успешно. При подключении по Telnet так же, как и через консольный порт, коммутатор запрашивает пароль.
