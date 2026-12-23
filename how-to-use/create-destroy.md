### To Create Infrastructure 

#### First Change EC2 machine public IP in vars/gcp.yml file
```bash
curl -4 https://checkip.amazonaws.com
#### Use this command to check EC2 Public IP machine
```

##### Then change the PUBLIC IP of EC2 in vars/gcp.yml file line 34  "ssh_source_ip: "EC2-PUB-IP/32"

```bash
ansible-playbook main.yml
```

### To Destrou Infrastructure 

```bash
ansible-playbook destroy.yml
```