###  **Базовая настройка коммутатора**

###  *Цель*:
создать сеть и настроить основные параметры устройства.

###  *Задачи*:
  1. Проверка конфигурации коммутатора по умолчанию;
  2. Базовая настройка основных параметров устройств:
       - настройка базовых параметров коммутатора;
       - настройка IP-адреса для ПК;
  3. Проверка сетевых подключений:
       - отобразить конфигурацию устройств;
       - протестировать сквозное соединение, отправив эхо-запрос;
       - протестировать возможности удаленного управления с помощью Telnet.
  
###  *Решение*:
  1. [Создание сети](#1-создание-сети)
  2. [Конфигурация по умолчанию](#2-конфигурация-по-умолчанию)



###   1. Создание сети
Данная лабораторная работа выполняется на основе следующей схемы, выполненная в Cisco Packet Tracer:

![](topology_lab1.png)
  
Адресный план лабораторного стенда:

| Устройство | Интерфейс| IP-адрес / префикс |
| -----------|:--------:| ------------------:|
| S1         | VLAN 1   | 192.168.1.2 /24    |
| PC-A       | NIC      | 192.168.1.10 /24   |


###   2. Конфигурация по умолчанию

```
Switch>en  
Switch#sh run  
Building configuration...  
Current configuration : 1080 bytes  
!  
version 15.0  
no service timestamps log datetime msec  
no service timestamps debug datetime msec  
no service password-encryption  
!  
hostname Switch  
!  
!  
!  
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
no ip address  
shutdown  
!  
!  
!  
!  
line con 0  
!  
line vty 0 4  
login  
line vty 5 15  
login  
!  
!  
!  
!  
end  
```
