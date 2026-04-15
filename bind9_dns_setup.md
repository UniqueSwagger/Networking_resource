# BIND9 DNS Setup Guide (Kali Linux)

## Example

-   Domain: **s39.zhjlab.bd**
-   DNS Server: **ns1.s39.zhjlab.bd**
-   IP: **172.17.100.39**

------------------------------------------------------------------------

# 1. Install BIND9

``` bash
sudo apt update
sudo apt install bind9 bind9utils dnsutils
```

Check installation:

``` bash
named -v
```

------------------------------------------------------------------------

# 2. Check Network Interface

``` bash
ip a
```

Example interface:

    eth0

------------------------------------------------------------------------

# 3. Add IP Address with /24 Mask

``` bash
sudo ip addr add 172.17.100.39/24 dev eth0
```

Verify:

``` bash
ip a
```

------------------------------------------------------------------------

# 4. Go to BIND Configuration Directory

``` bash
cd /etc/bind
ls
```

Example files:

    named.conf
    named.conf.local
    named.conf.options
    named.conf.root-hints
    rndc.key

------------------------------------------------------------------------

# 5. Create Zone File

``` bash
sudo nano /etc/bind/db.s39.zhjlab.bd
```

Paste:

``` bash
$TTL 60
@       IN      SOA     ns1.s39.zhjlab.bd. admin.s39.zhjlab.bd. (
                        1
                        604800
                        86400
                        2419200
                        604800 )

@       IN      NS      ns1.s39.zhjlab.bd.
@       IN      A       172.17.100.39
ns1     IN      A       172.17.100.39
```

Save:

    CTRL + O
    ENTER
    CTRL + X

------------------------------------------------------------------------

# 6. Configure named.conf.local

``` bash
sudo nano /etc/bind/named.conf.local
```

Add:

``` bash
zone "s39.zhjlab.bd" {
        type master;
        file "/etc/bind/db.s39.zhjlab.bd";
};
```

------------------------------------------------------------------------

# 7. Check Configuration

``` bash
sudo named-checkconf
```

Check zone:

``` bash
sudo named-checkzone s39.zhjlab.bd /etc/bind/db.s39.zhjlab.bd
```

Expected:

    zone s39.zhjlab.bd/IN: loaded serial 1
    OK

------------------------------------------------------------------------

# 8. Restart DNS Server

``` bash
sudo systemctl restart bind9
sudo systemctl restart named.service
```

Check status:

``` bash
sudo systemctl status bind9
```

------------------------------------------------------------------------

# 9. Monitor Logs

``` bash
sudo tail -f /var/log/syslog
```

------------------------------------------------------------------------

# 10. Test DNS Using DIG

Check SOA:

``` bash
dig s39.zhjlab.bd SOA @172.17.100.39
```

Check A record:

``` bash
dig s39.zhjlab.bd A @172.17.100.39
```

Check NS:

``` bash
dig s39.zhjlab.bd NS @172.17.100.39
```

Check nameserver:

``` bash
dig ns1.s39.zhjlab.bd A @172.17.100.39
```

Short output:

``` bash
dig s39.zhjlab.bd @172.17.100.39 +short
```

Expected:

    172.17.100.39

------------------------------------------------------------------------

# Final DNS Structure

    Domain: s39.zhjlab.bd
    Nameserver: ns1.s39.zhjlab.bd
    IP: 172.17.100.39

Records:

    SOA  s39.zhjlab.bd → ns1.s39.zhjlab.bd
    NS   s39.zhjlab.bd → ns1.s39.zhjlab.bd
    A    s39.zhjlab.bd → 172.17.100.39
    A    ns1.s39.zhjlab.bd → 172.17.100.39
