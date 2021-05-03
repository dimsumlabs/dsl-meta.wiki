```
# Network layout:
#
# igb0,igb1 -> lagg0 -> trunk to switch
#     \_ vlan9 -> PCCW uplink
#     .
#     \_ vlan100 -> Service network     (172.31.0.0/24)
#     \_ vlan102 -> Wired/wlan users    (172.31.2.0/23)
#     .
#     \_ vlan115 -> Management network  (172.31.15.0/24)
#
# igb3 -> emergency backdoor 192.168.88.1/24
# gif0 -> IPv6 tunnel to he.net
#
# Notes:
#  - IPv4: 172.31.0.0/20
#          172.31.X.0/24           X = VLAN ID - 100
#  - IPv6: 2001:470:fbdc::/48
#          2001:470:fbdc:6X::/64   X = 0x0VLANID
#
```