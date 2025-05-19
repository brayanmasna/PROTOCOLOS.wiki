### PRIMER LAB 01 DE DHCP
***
* Para esta aventura configuraremos dhcp relay

![image](https://github.com/user-attachments/assets/da89a9bb-7db2-4e49-9f85-0def22f77a37)


```
SW-CORE
	Switch#conf t
	Switch(config)#hostname SW-CORE
	SW-CORE(config)#VLan 10,20
	SW-CORE(config)#interface vlan 10
	SW-CORE(config-if)#ip address 192.168.10.1 255.255.255.0
	SW-CORE(config-if)#ip helper-address 10.1.1.2
	SW-CORE(config-if)#no shutdown
	SW-CORE(config-if)#exit
	SW-CORE(config)#interface vlan 20
	SW-CORE(config-if)#ip address 192.168.20.1 255.255.255.0
	SW-CORE(config-if)#ip helper-address 10.1.1.2
	SW-CORE(config-if)#no shutdown
	SW-CORE(config-if)#exit
	SW-CORE(config)#interface gigabitEthernet 0/0
	SW-CORE(config-if)#switchport trunk encapsulation dot1q
	SW-CORE(config-if)#switchport mode trunk
	SW-CORE(config-if)#exit
	SW-CORE(config)#interface gigabitEthernet 0/1
	SW-CORE(config-if)#no switchport
	SW-CORE(config-if)#ip address 10.1.1.1 255.255.255.0
	SW-CORE(config-if)#no shutdown
```

```
Router#conf terminal
    Router(config)#hostname Servidor-DHCP
    Router(config)#interface gigabitEthernet 0/0
    Router(config-if)#ip address 10.1.1.2 255.255.255.0
    Router(config-if)#no shutdown 
    Servidor-DHCP(config)#ip dhcp excluded-address 192.168.10.1 192.168.10.10
    Servidor-DHCP(config)#ip dhcp excluded-address 192.168.20.1 192.168.20.10
    Servidor-DHCP(config)#ip dhcp pool VLAN-10
    Servidor-DHCP(dhcp-config)#network 192.168.10.0 /24
    Servidor-DHCP(dhcp-config)#default-router 192.168.10.1
    Servidor-DHCP(dhcp-config)#dns-server 8.8.8.8 8.8.4.4
    Servidor-DHCP(dhcp-config)#exit
    Servidor-DHCP(config)#ip dhcp pool VLAN-20
    Servidor-DHCP(dhcp-config)#network 192.168.20.0 /24
    Servidor-DHCP(dhcp-config)#default-router 192.168.20.1
    Servidor-DHCP(dhcp-config)#dns-server 8.8.8.8 8.8.4.4 
    Servidor-DHCP(dhcp-config)#exit
````

* Validaciones

![image](https://github.com/user-attachments/assets/f7b9eb96-1319-4029-9caa-324c2767c767)

![image](https://github.com/user-attachments/assets/673c075f-b56f-4c73-9058-4130b6a1f16e)

![image](https://github.com/user-attachments/assets/66341b70-ef37-4214-b1f3-4ee91226aee8)

![image](https://github.com/user-attachments/assets/025d187c-52e0-4470-b5dd-e451ae97b349)



