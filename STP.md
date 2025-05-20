CAPA 2 
* creamos las troncales , vlan nativa
* creamos las vlans
* asignamos al SW2 como root bridge
```
spanning-tree vlan 1 priority 4096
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
### hacemos que el SW1 sea root bridge para la vlan 7,10,20,30,40,50  y SW2 sea root bridge para la vlan 60,70,80,90

```
SW1
conf t
spanning-tree vlan 7,10,20,30,40,50 priority 4096
spanning-tree vlan 60,70,80,90 priority 8192
```

```
SW2
spanning-tree vlan 7,10,20,30,40,50 priority 8192
spanning-tree vlan 60,70,80,90 priority 4096
```

### para los switches distribucion SW3 y sw4

```
sw3
spanning-tree vlan 7,10,20,30,40,50,60,70,80,90 priority 12288
```

```
sw4
spanning-tree vlan 7,10,20,30,40,50,60,70,80,90 priority 12288
```

### ahora validamos,supongamos que los puertos eth 0/0-2 lo ponemos en shutdown

```
SW1
conf
interface range eth 0/0-2
shutdown
``` 

**en la imagen se observa que ahora SW2 es el root para la vlan 10,20**

![image](https://github.com/user-attachments/assets/a6cdb2ce-9732-4873-acba-8d9586d7c61f)

### para esta clase vamos hacer que el SW1 sera el root bridge
***

* En la imagen se observa que el sw1 envia un bpdu con costo 0 al sw3 por que el es el switch root bridge y el sw3 envia un bpdu con costo de 100 y el sw5 recibe ese costo 100 por la eth 0/0

![image](https://github.com/user-attachments/assets/849f6a03-b419-4d79-9ddf-c0fad74909be)


* En la siguiente imagen se observa que el costo es 200 esto se debe a que el costo del sw5 para llegar al sw1 es 200 total


![image](https://github.com/user-attachments/assets/11f7a6bc-c48c-4ef0-a4c4-e431bd7c493c)


* Ahora queremos establecer un camino desde el sw5 al sw1  para la vlan 10

```
SW2
interface e0/0
spanning-tree vlan 10 cost 1
```

```
SW4
interface e0/0
spanning-tree vlan 10 cost 1
```

```
SW3
interface e0/2
spanning-tree vlan 10 cost 1
```

```
SW5
interface e0/0
spanning-tree vlan 10 cost 1
```

![image](https://github.com/user-attachments/assets/bae2bbce-964e-4783-9799-9b1132786cfa)

* para la imagen de abajo se observa que el costo para llegar al switch 5 desde el switch 1 es 3

![image](https://github.com/user-attachments/assets/3c5c4643-21b1-4234-93e3-6858b0a37a5f)

* para llegar al switch 1 desde el switch 5 es 4

![image](https://github.com/user-attachments/assets/f7909aa2-a100-4326-a5ee-4eb3072294b2)


* este es otro caso de 2 switches conectados
* si queremos bloquear el puerto 0/0 del switch 8 tendremos que aumentar la prioridad de puerto del sw7  

![image](https://github.com/user-attachments/assets/1fc27d88-2e43-40ba-a30d-eec48e5322ab)

```
SW7
interface e0/1
spanning-tree vlan 1 port-priority 64
```

* en el sw8 podemos ver antes de configurar el port priority

![image](https://github.com/user-attachments/assets/f55d330f-2555-489d-a973-9bd382cef722)

*  despues de configurar se ve q cambio el bloquin

![image](https://github.com/user-attachments/assets/1216e87c-39ab-450f-a23e-32e354c8316e)

* teoria

![image](https://github.com/user-attachments/assets/080719e8-df14-4a96-a09e-53134bf0588c)

![image](https://github.com/user-attachments/assets/87b44ef6-65b4-4c8a-a540-ed279ef296c7)



**RAPID SPANNING-TREE   RSTP 802.1W**
***

![image](https://github.com/user-attachments/assets/9a661579-faa7-4af6-a32e-7f2bdaad7d5f)

![image](https://github.com/user-attachments/assets/75262c3a-1d5d-4bf8-bba3-beb73733d80f)

![image](https://github.com/user-attachments/assets/14014bed-1c8d-4a70-8294-53d4add73ea2)

![image](https://github.com/user-attachments/assets/74f34a1a-c246-40fd-8e33-dbee37a98a54)

![image](https://github.com/user-attachments/assets/9cb8c4bd-1c17-40b8-a4b0-a0e14a566492)

![image](https://github.com/user-attachments/assets/88548680-0513-4489-aa1f-e4e8b946d8fa)

![image](https://github.com/user-attachments/assets/455f174d-172f-4c15-9c0c-19b2c7a2f06a)

![image](https://github.com/user-attachments/assets/f00e7602-45ce-4294-99d3-7ef95c4f1eda)

* LABORATORIO DE ROOT GUARD
la configuracion de root guard se configura en puertos que estan conectados a otros switches desconocidos

![image](https://github.com/user-attachments/assets/252479b0-c419-41a5-9e3c-fcff11815953)


Le solicitamos al cliente que aumente su prioridad en su switch 6 y despues de 20 segundos este se restablece

![image](https://github.com/user-attachments/assets/47bcf4bb-3db1-42bd-a7aa-7b9db6aa0cc3)

![image](https://github.com/user-attachments/assets/8c959831-543e-4307-908f-7a452c7b9bec)

![image](https://github.com/user-attachments/assets/7ba49c94-f512-48af-8938-d8358ab63c2a)

![image](https://github.com/user-attachments/assets/2b60a6c6-6afd-420d-b06f-8e656f726eb7)














* MULTI SPANNING TREE
***


![image](https://github.com/user-attachments/assets/ace82c2b-631f-4483-b7b4-1943cf47324e)

![image](https://github.com/user-attachments/assets/1a54c4ee-932b-4c4c-96c6-50b6b358cabc)


















