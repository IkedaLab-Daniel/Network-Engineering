## 2.2.13: Configure Point-to-Point OSPF

### Enter OSPF, Configure OSPF router id
```cmd
Router(config)# router ospf [process-id]
Router(config-router)# router-id [rid]
```

### Configure Networks for OSPF Routing
#### Using Network IP and Wildcard
```
Router(config)# router ospf [process-id]
Router(config-router)# network network-address wildcard-mask area area-id
```

#### Using interface's IP Address and quad 0
> g0/0/0 ip address = 192.168.20.1
```
Router(config-router)# network 192.168.20.1 0.0.0.0 area area-id
```

#### Using router interfaces
```
R3(config)# interface GigabitEthernet0/0/0
R3(config-if)# ip ospf 10 area 0
```

### Configure Passive Interfaces
```
Router(config)# router ospf [process-id]
Router(config-router)# passive-interface g0/0/0
```

---

## Modify Single Area OSPFv2

### Adjust the hello and dead timers
```
R1(config)# interface s0/0/0
R1(config-if)# ip ospf hello-interval 15
R1(config-if)# ip ospf dead-interval 60
```

### Adjust the bandwidth setting 
```
R1(config)# interface s0/0/0
R1(config-if)# bandwidth 64
```

---

### Configure a default route on Router
```cmd
R2(config)# ip route 0.0.0.0 0.0.0.0 Serial0/1/0
```

### Propagate the route in OSPF
```cmd
R2(config)# router ospf 1
R2(config-router)# default-information originate
```

### Examine the routing tables on R1
```
R1> show ip route
```
---

## Troubleshoot:

### Find OSPF ID
```
show ip protocols
```

### Find Area ID
```
show ip ospf interface
```

### Others
```
show ip interface brief

show ip route

show ip route ospf

show ip ospf neighbor

show ip protocols

show ip ospf

show ip ospf interface


```