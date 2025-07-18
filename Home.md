Welcome to the cleanSSH-ansible wiki!

## Command to generate key
```shell
ssh-keygen -t rsa -b 2048
```

## Command to copy key
```shell
ssh-copy-id -i ~/.ssh/id_rsa.pub bitroidapps@uat1
ssh-copy-id -i ~/.ssh/id_rsa.pub bitroidapps@uat2
ssh-copy-id -i ~/.ssh/id_rsa.pub bitroidapps@uat3
```

## Command to empty known_hosts
```
cat /dev/null > ~/.ssh/known_hosts
```

## Command for hostname print
```shell
for h in `cat /vagrant/apps/config/release.config | grep -i uat | awk '{ print $1 }'`; do echo $h; done
for h in `cat /vagrant/apps/config/release.config | grep -i uat | awk '{ print $1 }'`; do echo "-----$h-----"; ssh -q $h  'echo $(whoami)@$(hostname) - $(uptime -s) - $(cat /etc/redhat-release)';done
for h in $(grep -i uat /vagrant/apps/config/release.config | awk '{ print $1 }'); do echo "-----$h-----"; ssh -q -o ConnectTimeout=5 $h "timeout 5s echo \$(whoami)@\$(hostname) - \$(uptime -s) - \$(cat /etc/redhat-release)"; done

for ansible shell:

"for h in $(grep -i uat /vagrant/apps/config/release.config | awk '{ print $1 }'); do echo -----$h-----; ssh -q -o ConnectTimeout=5 $h 'timeout 5s echo $(whoami)@$(hostname) - $(uptime -s) - $(cat /etc/redhat-release)'; done"
```

## Manual ansible script
```python
ansible-playbook -i inventory.ini cleanSSH.playbook -l goldenhost
ansible-playbook -vvvvv -i inventory.ini cleanSSH.playbook -l regionalhost
```

## Final UVT check

```
for h in `cat /vagrant/apps/config/release.config | grep -i uat | awk '{ print $1 }'`; do echo "-----$h-----"; ssh -q $h  'ls -ltr /tmp/CHG123456789/uat*_precheck.txt';done

for h in `cat /vagrant/apps/config/release.config | grep -i uat | awk '{ print $1 }'`; do echo "-----server: $h-----"; ssh -q $h  'cat /tmp/CHG123456789/uat*_precheck.txt';done

for h in `cat /vagrant/apps/config/release.config | grep -i uat | awk '{ print $1 }'`; do echo "-----server: $h-----"; ssh -q $h  'cat /tmp/CHG123456789/uat*_precheck.txt';done >> test.txt
```

## Puring

```
for h in `cat /vagrant/apps/config/release.config | grep -i uat | awk '{ print $1 }'`; do echo "-----server: $h-----"; ssh -q $h  'rm -rvf /tmp/CHG123456789/uat*_precheck.txt';done
```