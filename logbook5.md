# Logbook 5

## Buffer Overflow Setuid

### Task 1: Getting Familiar with Shellcode

Shut off address randomization with
`sudo sysctl -w kernel.randomize_va_space=0`

Changed shell linked to /bin/sh with `sudo ln -sf /bin/zsh /bin/sh`

![1](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/1.png?ref_type=heads)

Compiled the program and ran both 32-bit and 64-bit versions

![2](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/2.png?ref_type=heads)

### Task 2: Understanding the Vulnerable Program

Compiled program with make and checked the permissions of the resulting program

![3](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/3.png?ref_type=heads)

### Task 3: Launching Attack on 32-bit Program 

![4](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/4.png?ref_type=heads)

![5](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/5.png?ref_type=heads)

![6](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/6.png?ref_type=heads)

![7](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/7.png?ref_type=heads)

Based on the values of the $ebp and buffer's address we changed the variables in the python script

![9](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/9.png?ref_type=heads)

![10](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/10.png?ref_type=heads)

![8](https://git.fe.up.pt/fsi/fsi2425/logs/l03g03/-/raw/main/assets/LOGBOOK_5_images/8.png?ref_type=heads)

