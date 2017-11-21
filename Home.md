Welcome to the centos7 worklog wiki!

# create build machine
### install postgres
https://www.postgresql.org/download/linux/redhat/
### dump postgres 
pg_dump dbname > file.sql
pg_dumpall --roles-only > file.sql
### change alternatives
https://stackoverflow.com/questions/34052046/how-do-i-correct-the-mismatch-of-psql-version-and-postgresql-version

### reset db
systemctl stop postgresql-9.5.service 
rm -Rf /var/lib/pgsql/9.5/data/
/usr/pgsql-9.5/bin/postgresql95-setup initdb
cp -f /dbdb/dbbase/pg_hba.conf /var/lib/pgsql/9.5/data/
cp -f /dbdb/dbbase/extention/* /usr/pgsql-9.5/share/extension/
systemctl start postgresql-9.5.service


### git
yum install git


# create deploy machine


# general refs
### forward ports to kvm NAT
https://serverfault.com/questions/170079/forwarding-ports-to-guests-in-libvirt-kvm

https://serverfault.com/questions/233760/port-forwarding-from-host-to-guest-with-libvirt-0-8-3-using-kvm-on-ubuntu

iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to 192.168.100.132:80

iptables -t nat -A PREROUTING -p tcp --dport 22 -j DNAT --to 192.168.100.132:22

iptables -I FORWARD -m state -d 192.168.100.0/32 -p tcp --state NEW,RELATED,ESTABLISHED -j ACCEPT

### ssh
* service https://www.cyberciti.biz/faq/centos-stop-start-restart-sshd-command/
* root login https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/v2v_guide/preparation_before_the_p2v_migration-enable_root_login_over_ssh
### kvm share drive
http://www.linux-kvm.org/page/9p_virtio
