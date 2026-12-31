# Lab 01: Secure a blank switch

## Prediction
With VLAN 1 shut down, PC0 will ping PC1. SSH will not work, because it connects to the switch's VLAN 1 address.

## Test result
- PC0 to PC1 ping with VLAN 1 shut down: ping was successful
- SSH with VLAN 1 shut down: Connection timed out; remote host not responding
- SSH after `no shutdown`: connection was successful

## show ip ssh
```
SW1>en
Password: 
SW1#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 120 secs; Authentication retries: 3
SW1#
```

## Screenshot

<img width="1392" height="1412" alt="image" src="https://github.com/user-attachments/assets/af4b4135-e9ea-4be4-b459-b97f3fb9bc90" />
<img width="1376" height="1320" alt="image" src="https://github.com/user-attachments/assets/69ab1cf2-a8c2-4aeb-a23a-8ad444d49298" />

<img width="686" height="115" alt="Lab 01 screenshot" src="https://github.com/user-attachments/assets/d7d6aa89-3466-4b2f-b9a1-c97d14489bae" />
