# Linux IP Routing Quick Guide

## 1. Check Interfaces

``` bash
ip link
ip addr
```

## 2. Enable Interface

``` bash
sudo ip link set eth0 up
```

## 3. Assign IP Address

``` bash
sudo ip addr add 192.168.1.10/24 dev eth0
```

Verify:

``` bash
ip addr show dev eth0
```

## 4. Add Loopback IP

``` bash
sudo ip addr add 10.10.10.10/32 dev lo
```

Verify:

``` bash
ip addr show dev lo
```

## 5. Add Static Route

Example: reach friend's loopback through friend's physical IP

``` bash
sudo ip route add 20.20.20.20/32 via 192.168.1.20 dev eth0
```

Check routing table:

``` bash
ip route
```

Check which route will be used:

``` bash
ip route get 20.20.20.20
```

## 6. Connectivity Test

Ping another machine:

``` bash
ping -c 5 192.168.1.20
```

Ping loopback of friend:

``` bash
ping -c 5 20.20.20.20
```

## 7. Check ARP Table

``` bash
ip neigh
ip neigh show dev eth0
```

## 8. Packet Capture (Verification)

``` bash
sudo tcpdump -n -i eth0 icmp
sudo tcpdump -n -i lo icmp
```

------------------------------------------------------------------------

# Multi‑Person Routing (3 or More Systems)

If there are **three or more machines acting as routers**, packet
forwarding must be enabled.

## Enable IPv4 Forwarding

Check current status:

``` bash
sysctl net.ipv4.ip_forward
```

Enable temporarily:

``` bash
sudo sysctl -w net.ipv4.ip_forward=1
```

## Enable NAT (Masquerading)

Example if outgoing interface is `eno2`:

``` bash
sudo iptables -t nat -A POSTROUTING -o eno2 -j MASQUERADE
```

This allows systems behind the router to access external networks
through that interface.

------------------------------------------------------------------------

# Remove Configuration

Delete route:

``` bash
sudo ip route del 20.20.20.20/32 via 192.168.1.20 dev eth0
```

Remove IP address:

``` bash
sudo ip addr del 10.10.10.10/32 dev lo
```

------------------------------------------------------------------------

# Useful Debug Commands

``` bash
ip addr
ip route
ip neigh
ip link
ping <ip>
tcpdump -n -i <interface>
```

------------------------------------------------------------------------

Author: IP Routing Lab Notes
