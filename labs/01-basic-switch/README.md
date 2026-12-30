# Lab 01: Secure a blank switch

## Prediction
With VLAN 1 shut down, PC0 will ping PC1. SSH will not work, because it connects to the switch's VLAN 1 address.

## Test result
- PC0 to PC1 ping with VLAN 1 shut down:
- SSH with VLAN 1 shut down:
- SSH after `no shutdown`:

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
<img width="686" height="115" alt="Lab 01 screenshot" src="https://github.com/user-attachments/assets/d7d6aa89-3466-4b2f-b9a1-c97d14489bae" />
