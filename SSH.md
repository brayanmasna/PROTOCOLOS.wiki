**configuracion de ssh**

```
hostname RouterSSH
ip domain-name ejemplo.local
crypto key generate rsa
username admin privilege 15 secret MiClaveSegura123

line vty 0 4
login local
transport input ssh
exit

ip ssh version 2
ip ssh time-out 60

wr me
```

`
interface GigabitEthernet0/0
ip address 172.30.12.1 255.255.255.0
no shutdown
`