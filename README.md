# Kali-Linux-Installation
This project covers my initial hands-on experience with Kali Linux through a structured bootcamp assignment. It documents the complete workflow from setting up the operating system to exploring essential security tools, focusing on Linux administration and tool management.

# About Me
Information Systems graduate, currently transitioning to Cyber Security. 
Previously served as a Technician at Oil and Gas Industry (Pertamina Patra Niaga vendor), where I 
developed a highly disciplined approach to managing critical infrastructure compliance and 24/7 reliability. 
Currently formalizing expertise through an intensive cybersecurity bootcamp at Dibimbing, I am eager to 
apply this technical foundation and structured approach to a security operations role.

# Tools 
- Kali Linux
- VMware Workstation Pro
- Nmap
- Hydra
- Metasploit

# 1. Kali Linux Instalation
<p align="center">
  <img width="500" height="543" alt="Boot Menu" src="https://github.com/user-attachments/assets/eb0657e5-4c80-45ca-a194-a0ebf99de69b"/>
</p>
I chose the Graphical Install method for this setup. As a newcomer to the Linux environment, this interface ensured a clear and guided process, reducing the risk of misconfiguration during the initial partition and system setup phases.
<br>
<br>
<p align="center">
  <img width="500" height="485" alt="storage" src="https://github.com/user-attachments/assets/ff8910bc-0e16-4ac0-a41e-6d59fe4ee375" />
  <br>
</p>
For the storage configuration, I selected the "All files in one partition" scheme. As this environment is specifically designed for a controlled learning laboratory, this simplified partition structure was chosen to optimize disk space management and avoid unnecessary complexity during my initial phase of Linux system administration.
<br>
<br>
<p align="center">
  <img width="500" height="455" alt="xfce" src="https://github.com/user-attachments/assets/3fef0191-a629-49fe-a401-02efba80ef18" />
  <br>
</p>
I opted for the XFCE Desktop Environment (Kali's default) for this installation. Since I allocated 4GB of RAM to this virtual machine, XFCE was the most strategic choice due to its lightweight nature. This ensures the system remains responsive while leaving sufficient memory to run resource-heavy security tools like Wireshark or Burp Suite during penetration testing exercises.
<br>
<br>
To finalize the installation, I configured the GRUB bootloader. I chose to install it directly to the primary drive (/dev/sda), which is a crucial step for the system to recognize the Kali Linux kernel and ensure a successful boot process every time the Virtual Machine starts. This completed the OS setup, transitioning from the installation phase to the live environment.
<br>
<br>
<p align="center">
  <img width="500" height="676" alt="image" src="https://github.com/user-attachments/assets/b40054e4-5fc5-4780-8792-149f395cc0e2" />
  <br>
</p>

# 2. Navigation & Management File
In this phase, I practiced essential Linux Command Line Interface (CLI) skills to manage files and directories efficiently.
```bash
# Creating a new directory
mkdir linux_lab

# Listing directory contents to verify
ls
```
<p align="center">
  <img width="500" height="393" alt="storage create" src="https://github.com/user-attachments/assets/4fb64194-54bd-4b8a-9098-6ce53bcc44f9" />
  <br>
</p>
The first task was to create a dedicated workspace. I used the `mkdir` command to create a new directory and `ls` to verify its existence.
<br>
<br>

```bash
# Create 3 files on 1 go
touch target1.txt target2.txt notes.txt

# Verification file existence
ls
```
<p align="center">
  <img width="500" height="398" alt="image" src="https://github.com/user-attachments/assets/3f55631e-d795-44bb-95ae-59892b20d4f9" />
  <br>
</p>
After setting up the workspace, I practiced efficient file management by creating multiple files simultaneously using the touch command. The use of the touch command with multiple arguments demonstrates an efficient workflow for initializing files. This method is faster than creating files individually. By following up with the ls command, I verified that the system successfully allocated the files in the current directory with the correct naming conventions.
<br>
<br>

```bash
# Opening the file for editing
nano notes.txt

# Displaying the content of the file after saving
cat notes.txt
```
<p align="center">
  <img width="500" height="325" alt="image" src="https://github.com/user-attachments/assets/5d3290f5-9bde-42e3-be28-725948be3849" />
  <br>
</p>
After creating the files, I practiced modifying file content using GNU Nano, a powerful and commonly used command-line text editor. The ability to use terminal-based editors like Nano is a fundamental skill for any Linux user, especially when configuring system files or writing scripts in environments without a graphical interface. By executing cat notes.txt, I verified that the text "testing notes" was successfully written and saved to the disk. This confirms the integrity of the file modification process through the CLI.
<br>
<br>

```bash
# Restricting access so only the owner can Read and Write
chmod 600 notes.txt

# Verifying the permission changes
ls -l
```
<p align="center">
  <img width="500" height="406" alt="image" src="https://github.com/user-attachments/assets/6f4a6f9a-8fa3-4ea9-b95a-400497fff641" />
  <br>
</p>
In this step, I practiced securing sensitive data by modifying file permissions using the chmod (change mode) command. I applied the "Least Privilege" principle by executing chmod 600 on notes.txt. This numerical notation grants Read (4) and Write (2) permissions exclusively to the owner, while denying all access to the group and others. Verifying with ls -l confirmed the transition from the default permission state to -rw-------, ensuring that sensitive information within the file is protected from unauthorized users in a multi-user environment.

# 3. NMAP Exploration
I performed a local network scan using Nmap (Network Mapper). This exercise focuses on identifying active services and their respective versions on the local loopback interface.

```bash
# Performing a service version scan on the local machine
nmap -sV 127.0.0.1
```
<p align="center">
  <img width="500" height="348" alt="image" src="https://github.com/user-attachments/assets/a1842205-fbe9-49d8-82c4-68f070bcd372" />
  <br>
</p>
I executed the nmap -sV command targeting the loopback IP address (127.0.0.1). The -sV flag is a critical component of Reconnaissance, as it attempts to determine the specific version of the services running on open ports. Understanding the version is essential for vulnerability research, as it allows a security practitioner to cross-reference identified versions against known CVE (Common Vulnerabilities and Exposures) databases.
<br>
<br>
Beyond identifying services, I practiced OS Fingerprinting using Nmap to determine the underlying operating system of the target.

```bash
# Attempting to detect the Operating System of the target
nmap -O 127.0.0.1
```
<p align="center">
  <img width="500" height="287" alt="image" src="https://github.com/user-attachments/assets/7e862de8-94a2-49ea-8c89-1be02ca1f32b" />
  <br>
</p>
By using the -O flag, I enabled Nmap OS detection engine. This process analyzes responses from the target's network stack to identify unique characteristics of the operating system. In this instance, Nmap correctly identified the target as a Linux environment. For a security professional, knowing the OS is vital as it narrows down the potential attack surface and helps in selecting OS-specific exploits during a penetration testing.
<br>
<br>

To optimize scanning speed and focus on specific attack vectors, I practiced targeted port scanning using the -p flag. This approach is essential during time-sensitive engagements or when auditing specific services. 
```bash
# Scanning specific ports
nmap -p 22,80,100 127.0.0.1
```
<p align="center">
  <img width="500" height="221" alt="image" src="https://github.com/user-attachments/assets/624c2cea-e0b9-4d02-a020-a473f4cedda4" />
  <br>
</p>
By specifying ports with the -p flag, I bypassed the default scan of the top 1000 ports, significantly reducing the execution time. The results identified that Port 22 is currently closed, while Port 80 is open, and port 100 is closed. This differentiation is crucial for prioritizing the next steps in a security assessment, such as focusing on web-based vulnerabilities if only the HTTP service is accessible.
<br>
<br>
For the final Nmap exploration, I performed a Stealth Scan (also known as a SYN Scan). This is the default and most popular scanning technique because of its speed and ability to remain less intrusive than a full TCP connect scan.
```bash
# Executing a stealthy SYN scan
nmap -sS 127.0.0.1
```
<p align="center">
  <img width="500" height="192" alt="image" src="https://github.com/user-attachments/assets/7128e249-ad8e-4761-9bd1-28a0f32e28b1" />
  <br>
</p>
The -sS flag works by sending a SYN packet and waiting for a response, but it never completes the TCP Three-Way Handshake. By sending an RST (Reset) packet instead of the final ACK, the connection is never fully established. This technique makes the scan harder to log on some legacy systems and firewalls compared to a full connect scan. It demonstrates a more advanced understanding of network protocols and reconnaissance discretion.

# 4. Wireshark Exploration
To gain deeper visibility into network communications, I utilized Wireshark, a premier network protocol analyzer. This exercise involved capturing live traffic to observe the interaction between the host and the network.
```bash
# Launching Wireshark with root privileges to capture raw packets
sudo wireshark
```
<p align="center">
  <img width="500" height="302" alt="image" src="https://github.com/user-attachments/assets/e465487b-3e5d-4df9-a08e-22f04c843d40" />
  <br>
</p>
I initiated a packet capture on the eth0 interface. To ensure a significant data sample, I generated network traffic by accessing a web browser during the capture period (30–60 seconds). This process allowed me to capture various protocols such as TCP, HTTP, and DNS. The primary objective was to demonstrate the ability to intercept, log, and save network data for later forensic analysis or troubleshooting, which is a vital skill in identifying malicious network behavior.
<br>
<br>
After capturing the live traffic, I exported the session into a standardized format for further investigation. I then applied specific display filters to isolate relevant protocols.

```bash
File Name: lab_capture_ws.pcapng
Applied Filters: http || dns
```
<p align="center">
  <img width="500" height="380" alt="HTTP" src="https://github.com/user-attachments/assets/318f5b47-c4dc-4b28-8aeb-164bd5e61388" />
  <br>
</p>
I saved the captured packets as a .pcapng file to ensure the data is available for offline forensic analysis. By applying the http and dns display filters, I successfully narrowed down thousands of packets to only show web requests and domain name resolutions. This step is critical in security monitoring, as it allows an analyst to quickly identify which websites were visited and what data was exchanged, effectively reducing the "noise" of background system traffic.

# 5. Metasploit Exploration
To round out my security lab setup, I initialized the Metasploit Framework (MSF), the world’s most used penetration testing software. This step was to verify the framework's readiness and explore its vast library of exploits and modules.
```bash
# Launching the Metasploit Console
msfconsole

# Searching and listing available exploit modules
search exploit
```
<p align="center">
  <img width="500" height="311" alt="image" src="https://github.com/user-attachments/assets/999c968e-32b9-43e1-87cc-15f75b696249" />
  <br>
</p>
By running the search exploit command, I verified that the local Metasploit database is fully populated and functional, showing 6,605+ available modules. This repository includes a wide array of exploits, payloads, and post-exploitation tools. Accessing this framework within my Kali Linux environment ensures that I have the necessary tools to perform vulnerability validation and advanced penetration testing exercises in future laboratory scenarios.

# 6. Hydra Exploration
Before conducting any credential-based security testing, I created a dedicated local user account. This ensures that my testing remains isolated and does not interfere with the primary administrative account.
```bash
# Creating a new system user for testing purposes
sudo adduser testuser2
```
<p align="center">
  <img width="500" height="318" alt="image" src="https://github.com/user-attachments/assets/b5550a74-0c23-4cc7-bbcc-95308338601d" />
  <br>
</p>
To perform a credential-based security audit, I prepared a custom wordlist (dictionary file). This file contains a list of potential passwords that will be used as a payload for the brute-force simulation.
<br>
<br>

```bash
# Creating a wordlist file using Nano
nano password.txt

# Verifying the content of the wordlist
cat password.txt
```
<p align="center">
  <img width="500" height="292" alt="image" src="https://github.com/user-attachments/assets/06995608-ae3c-4e4f-bf12-03c1f363e5ae" />
  <br>
</p>
I manually curated a wordlist named password.txt to simulate a Dictionary Attack scenario. In a real-world penetration test, an analyst might use massive pre existing databases like rockyou.txt, but for this laboratory exercise, I created a targeted list to verify the efficiency of the tool. This step is fundamental in testing Password Strength Policies and ensuring that accounts are not vulnerable to common or easily guessable credentials.
<br>
<br>
To test the security of the local SSH service, I first activated the SSH daemon and then utilized Hydra, a fast network login cracker, to simulate a dictionary attack.

```bash
# Starting the SSH service locally
sudo systemctl start ssh

# Executing Hydra to audit the SSH login
# -l: target login name
# -P: path to the password wordlist
hydra -l usertest2 -P /home/user/password_wordlist ssh://localhost
```
<p align="center">
  <img width="500" height="401" alt="image" src="https://github.com/user-attachments/assets/dc56e109-ef4e-44d2-90b3-35ee1a11d4cf" />
  <br>
</p>
I initialized the SSH service using systemctl to establish a reachable target interface. Subsequently, I employed THC-Hydra to perform a credential auditing exercise. By targeting the loopback address (localhost) and providing a custom wordlist, I simulated how an attacker might attempt to gain unauthorized access via the SSH protocol. This exercise emphasizes the critical importance of SSH Hardening, such as disabling password-based authentication or implementing Fail2Ban to mitigate automated brute force attempts.

# Clean Up
A critical final step in any technical exercise is the cleanup process. This ensures that the system environment remains organized and free of temporary test files, simulating professional post-engagement procedure
```bash
# Starting the SSH service locally
# Navigating back to the workspace
cd linux_lab

# Removing the generated test files
rm notes.txt target1.txt target2.txt

# Verifying the deletion
ls
```
<p align="center">
  <img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/00b60e7f-db12-4a5e-bdff-9ed4caa9ac10" />
  <br>
</p>
I performed a manual cleanup of the linux_lab directory by utilizing the rm (remove) command. By deleting the test files notes.txt, target1.txt, and target2.txt, I ensured that no sensitive data or temporary artifacts were left behind.
<br>
<br>
As the final part of the cleanup phase, I removed the test user account to ensure system security and prevent unauthorized access through unused credentials.

```bash
# Removing the test user account
sudo userdel testuser

# Verifying the user no longer exists (attempting to switch user)
su testuser
```
<p align="center">
  <img width="500" height="138" alt="image" src="https://github.com/user-attachments/assets/c9eeba11-6e19-4a64-8832-32849172604a" />
  <br>
</p>
I executed the userdel command to decommission the testuser2 account. This is a critical security step, leaving inactive or temporary accounts on a system increases the attack surface. By attempting to access the account after deletion and receiving a "user does not exist" or "authentication failure" message, I verified that the account was successfully purged from the system's /etc/passwd database.
