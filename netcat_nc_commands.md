# Netcat (nc) Terminal Communication Guide

Netcat (`nc`) allows two or more users to communicate directly through
the terminal over a network connection.

------------------------------------------------------------------------

# 1. Basic Terminal Chat

## Friend PC (Listener)

Start a listener on port **5000**:

``` bash
nc -l 5000
```

This command waits for someone to connect.

## Your PC (Client)

Connect to your friend's machine:

``` bash
nc 192.168.1.20 5000
```

Now both terminals are connected.

Anything typed in one terminal will appear in the other terminal.

Example:

Friend PC:

    Hello

Your PC sees:

    Hello

Your PC:

    Hi there!

Friend PC sees:

    Hi there!

------------------------------------------------------------------------

# 2. Reverse Chat (Your PC Listener)

## Your PC

``` bash
nc -l 5000
```

## Friend PC connects

``` bash
nc 192.168.1.10 5000
```

------------------------------------------------------------------------

# 3. File Transfer Using Netcat

## Friend PC (Receiver)

``` bash
nc -l 6000 > received_file.txt
```

## Your PC (Sender)

``` bash
nc 192.168.1.20 6000 < file.txt
```

This sends **file.txt** from your PC to your friend.

------------------------------------------------------------------------

# 4. Send a Message Without Interactive Chat

Send one message:

``` bash
echo "Hello friend" | nc 192.168.1.20 5000
```

Listener:

``` bash
nc -l 5000
```

------------------------------------------------------------------------

# 5. Continuous Listener Mode

Some systems require:

``` bash
nc -lvnp 5000
```

Options: - `-l` listen - `-v` verbose - `-n` no DNS lookup - `-p`
specify port

------------------------------------------------------------------------

# 6. Test Connection

You can check if a port is open:

``` bash
nc -zv 192.168.1.20 5000
```

------------------------------------------------------------------------

# 7. Simple Broadcast Example

Send message to listener:

Listener:

``` bash
nc -l 5000
```

Sender:

``` bash
echo "Test message" | nc 192.168.1.20 5000
```

------------------------------------------------------------------------

# 8. Stop Netcat

Press:

    CTRL + C

------------------------------------------------------------------------

# Useful Netcat Commands Summary

Start listener

``` bash
nc -l 5000
```

Connect to listener

``` bash
nc <IP> 5000
```

Send file

``` bash
nc <IP> 6000 < file.txt
```

Receive file

``` bash
nc -l 6000 > received.txt
```

Send message

``` bash
echo "message" | nc <IP> 5000
```

Check port

``` bash
nc -zv <IP> <PORT>
```

------------------------------------------------------------------------

Author: Netcat Communication Notes
