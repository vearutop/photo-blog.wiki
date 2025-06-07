WIP

![telegram-cloud-photo-size-2-5393505491369447468-y](https://github.com/user-attachments/assets/d10c79dc-d0b8-4a93-8f85-7ffa6a400507)

![telegram-cloud-photo-size-2-5393505491369447470-y](https://github.com/user-attachments/assets/64f53334-cfe5-4483-9ab1-6d39c5470430)

```
ssh ubuntu@<public-ip>
```

![telegram-cloud-photo-size-2-5393505491369447486-y](https://github.com/user-attachments/assets/5754914f-5ef8-4af3-ae5a-13874d1e33f1)



Update `iptables`
```
sudo iptables -A INPUT -p tcp -m state --state NEW -m tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -i ens3 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT
sudo iptables -A INPUT -p tcp -m state --state NEW -m tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT 6 -i ens3 -p tcp --dport 443 -m state --state NEW,ESTABLISHED -j ACCEPT
```

```
sudo iptables-save
```