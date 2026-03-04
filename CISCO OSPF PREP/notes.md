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