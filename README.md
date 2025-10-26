# Task 4 – Setup and Use a Firewall


## Objective: Configure and test basic firewall rules to allow or block traffic.

Tools: Windows Firewall / UFW (Uncomplicated Firewall) on Linux.

## Let's start 

Linux

Step 1: Check if UFW is installed
```
    sudo apt install ufw -y
```
<img width="871" height="227" alt="image" src="https://github.com/user-attachments/assets/b0b3ff06-0701-46c6-8899-24e02a1d54d3" />


## Step 2: Check UFW status
```
    sudo ufw status
```
<img width="868" height="80" alt="image" src="https://github.com/user-attachments/assets/c04c2116-116d-436e-a110-76fb867bb977" />

If it shows inactive, enable it:
```
    sudo ufw enable
```
Step 3: Allow SSH (port 22)

It's important to keep remote access safe:

```
      sudo ufw allow 22/tcp
```
## Step 4: Block Telnet (port 23)

Telnet is insecure, so we block it:
```
    sudo ufw deny 23/tcp
```
Step 5: Verify rules

```
    sudo ufw status numbered
```

<img width="878" height="290" alt="image" src="https://github.com/user-attachments/assets/a844f031-bf4e-47ab-8e88-d5e5d2f3a3e7" />

## Step 6: Test
Try connecting to port 23 locally:

```
nc -zv localhost 23
```
<img width="800" height="119" alt="image" src="https://github.com/user-attachments/assets/154a4c09-9e6a-44a4-b302-c92643499af8" />

It should say “Connection refused” or “Operation timed out.” Because recently 5 days ago i turned off open ports 

Then check SSH:

```
    nc -zv localhost 22
```
It say's “succeeded!”

<img width="878" height="290" alt="image" src="https://github.com/user-attachments/assets/0315ab66-88f2-416e-82e2-ddd34d72bfed" />

## Step 7: Delete the rule (restore state)

```
    sudo ufw delete 2
```
(don't do mistate to Use the correct number from ufw status numbered.)

<img width="800" height="152" alt="image" src="https://github.com/user-attachments/assets/0e7178d2-e3ed-4548-9dd8-538f086d17f0" />

## Step 8: Disable if done

```
    sudo ufw disable
```

<img width="1376" height="959" alt="image" src="https://github.com/user-attachments/assets/d68ed4d8-6136-4b78-9e07-07deebb8b00a" />


## Steps Performed
1. Installed UFW and enabled it.
2. Allowed SSH (port 22) to permit secure connections.
3. Blocked Telnet (port 23) to prevent insecure access.
4. Tested rules using `nc -zv localhost 22` and `nc -zv localhost 23`.
5. Verified using `sudo ufw status numbered`.
6. Removed test rules and restored original state.
