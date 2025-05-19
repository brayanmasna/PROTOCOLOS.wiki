CAPA 2 
* creamos las troncales , vlan nativa
* creamos las vlans
* asignamos al SW2 como root bridge
```
spanning-tree vlan 1 priority primary
```

**topologia**

![image](https://github.com/user-attachments/assets/61c7507b-ee0a-4d60-8007-e7c1ba8ee88e)

**ruta de arbol spanning tree para la vlan 1**

![image](https://github.com/user-attachments/assets/41b33664-2c8e-4eb4-90c8-acb7a31eaa8f)

* SWITCH CORE
```
ena
conf terminal 
hostname SW1
lldp run 
interface range ethernet 0/0-2
switchport trunk encapsulation dot1q
switchport mode trunk
!
vlan 7
vlan 10
vlan 20
vlan 30
vlan 40
vlan 50
vlan 60
vlan 70
vlan 80
vlan 90
```

* SWITCH distribucion
```
ena
conf terminal 
hostname SW3
lldp run 
interface range ethernet 0/0-3,eth 1/0
switchport trunk encapsulation dot1q
switchport mode trunk
switchport nonegotiate
switchport trunk native vlan 7
switchport trunk allowed vlan 7,10,20,30,40,50,60,70,80,90
!
vlan 7
vlan 10
vlan 20
vlan 30
vlan 40
vlan 50
vlan 60
vlan 70
vlan 80
vlan 90
```


* SWITCH acceso
```
ena
conf terminal 
hostname SW5
lldp run 
interface range ethernet 0/0-2
switchport trunk encapsulation dot1q
switchport mode trunk
!
vlan 7
vlan 10
vlan 20
vlan 30
vlan 40
vlan 50
vlan 60
vlan 70
vlan 80
vlan 90
```