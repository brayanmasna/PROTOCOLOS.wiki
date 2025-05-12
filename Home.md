>  **CRACION DE VLAN AISLADA 190 MIRAFLORES**
*****
1. Creamos la vlan 190 en el core 
```
   vlan 190
   name VLAN-AISLADA
   tagged B1,D21
   ip address 192.168.190.3 255.255.255.0
   ip access-group "BLOQUEO-PROVEEDOR" vlan-in
   exit
```
2. Debajo del switch core se encuentra en la interface B1 y D21 donde debajo de esos switches esta el host con el servidor
```
   SWCORE-AR5406R-UDEP# show lldp info remote-device
   LLDP Remote Devices Information
   LocalPort | ChassisId          PortId             PortDescr SysName
   --------- + ------------------ ------------------ --------- ------------------
   B1        | 8030e0-86b380      49                 49        SW-DATA
   D21       | 3821c7-f66100      48                 48        DATA2
```

3. Creamos la troncal,en el puerto fisico del core,le agregamos la vlan 190 a la troncal
```  
     interface B1
     tagged vlan 111-116,118-138,147,149,190,250,300,320,340,344,348,901 
     untagged vlan 1
     
     interface D21
     tagged vlan 111-116,118-138,147,149,190,250,300,320,340,344,348,901 
     untagged vlan 1     
```

4. En los switches de acceso tambien tendremos q configurar la troncal
```
     **SW-DATA**
     interface 49
     tagged vlan 112,115-116,118-119,121,123-124,132-133,137,147-149,190,320
     untagged vlan 1

     **DATA2**
     interface 48
     tagged vlan 112,115-116,118-119,121,123-124,132-133,137,147-149,190,320
     untagged vlan 1
```

5. Ahora configurar la vlan 120 en la interface 
```
     **SW-DATA**
     interface 1
     tagged vlan 124
     untagged vlan 120

     **DATA2**
     interface 43
     untagged vlan 190
     name "servidor de pruebas"
```

















