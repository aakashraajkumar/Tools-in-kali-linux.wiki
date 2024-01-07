There are various tools available in kali-Linux for multiple purposes. Some of the tools in each category is explained here.

## 1.INFORMATION GATHERING

As the name suggests, tools under this category are used to collect and extract various information of the system using Ip-address or the hostname.
### 1.nmap
    
       
Nmap is a command -Linux tool for network exploration and security auditing. They are mostly used by security and network professionals to analyze the vulnerabilities.

It is used for the following purposes:
* Real time information of a network
* Detailed information of all the IPs activated on your network
 Number of ports open in a network
* Provide the list of live hosts
* Port, OS and Host scanning

**Scanning the system with hostname.**
here we have used google.com as hostname. 
We got info on:
 * Port numbers.
 *  Protocol it uses.
 *  State of port.
 *  Service provided.

![nmap](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/f6ff8d96-dd5e-41a5-a5e3-4c4c278ba7f4)

The same information can be retrieved by using ip-address with nmap.   **for eg: nmap 10.129.222.41**

Using **nmap** we can scan a specific port or the particular range of ports.

* **for eg: $nmap -p445 -sV ip-address** --> this gives the specific info on port number 445.

* **for eg: $nmap -p- -sV ip-address**   --> This gives the info on all the port numbers which was open and provides some service.

![nmap2](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/edc60f58-f2e4-4c92-8645-953d76ff1e9b)

**nmap --help** will give you the usage of rest of the flags.

### 2.Maltego

Maltego is also a information gathering tool just like nmap.They are used to gather security related information of the system.

It is mostly useful for penetration testing. 

it is 80% faster than anyother traditional method of information gathering.

Unlike other tools..maltego lets  the users to visualize connections within the complex data sets.

We need to register ourself to use the community edition of the maltego.After logging in to the CE type of maltego we can get to the interface below.

![maltego](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/983ee772-8c2a-4a4d-b7a0-db7b0cad8945)

click on **"machines"** 

![maltego 1](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/c82bf41e-182e-4ac6-b068-87f6e081a9ca)

click on **"Run machine"** to start.

![maltego target](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/9509687d-603a-4998-ba27-0bd2013f6b93)

After selecting **"company stalker CE"** enter the target domain in the interface to get the visual result as shown below.

![maltego final](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/73aa0e37-cbf2-40b8-9a3a-a7c460f27f5b)

We can also run this manually if we want.

### 3.Legion

It is also a information gathering tool. It is semi-automated tool and they are more efficient for penetration testing.

**Features:**
* GUI panels ease the pentesters to quickly find vulnerabilities and exploits them.
* It provides Auto-recon and scanning option with Nmap,SMBs,Gobuster,Hydra and so on.
* It also comes with Automation CVE(common vulnerability exposures) and CPE (common platform enumerations).

Once we start legion from terminal we get the below GUI.

![legion](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/3e3ab3e6-27c6-401f-8a13-981cee3ac974)

We have option top add host by single ip-address,multiple ip-address with semicolon at end and the range od ip's that needed to be scoped.

![legion mode sel](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/6f0239dd-5308-4c64-8a96-4672fb5a6ef0)

Then we get the mode selection option..where we can select easy or hard mode.

**Easy mode** ---> gives the nmap scan like staged scanning and host discovery.

**Hard mode** ---> gives the nmap scanning like custom port scanning,OS scanning,Custom host discovery and so on.

It will give the result which is similar to nmap scanning in the terminal.


## Vulnerability analysis

## 1.Nikto

It is an open-source web server scanner.

It can scan on any web server like Apache,nginx etc..

It checks for the server configuration, HTTP server options, identify the installed web server and softwares.

we can scan eighter using Ip-address or by the host/domain name.

$ nikto -h www.google.com

![nikto](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/c6c4d847-6291-492a-b8d8-d00d046727d8)

The network analysis tool like **Maltego** and **nmap** can also be used for vulnerability analysis.

## WEB APPLICATION ANALYSIS

### 1.burpsuite

Burp or Burp Suite is a set of tools used for penetration testing of web applications.
BurpSuite aims to be an all in one set of tools and its capabilities can be enhanced by installing add-ons that are called BApps.

# Tools offered by burpsuite.
1.spider
2.proxy
3.intruder
4.repeater
5.sequencer
6.decoder
7.extender
8.scanner

![burp](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/3c5b91f6-7bad-4aa1-a3d6-4611f8e0865f)

### 2.Sqlmap

This tool used to analyzing and exploiting the web application vulnerability like sql injections.

Here the first step is to identify the target. Then next step is to finding the vulnerable parameters.

We can scan for vulnerabilities with a command---> $ sqlmap -u http://example.com/index.php?id=1

![sqlmap](https://github.com/aakashraajkumar/Tools-in-kali-linux/assets/73184652/1046e2f3-a2bd-4892-ab5c-f3471f6ab538)

## DATABASE MANAGEMENT

The tool sqlmap used for web application analysis can be used for the database management too.

## PASSWORD ATTACKS

### HYDRA

This tool is to crack the password by brute-force with some predefined passwords.

Here we need to mention the text url and the file which have various passwords to be tried.

$ hydra -l <username> -P passlist.txt {target-website url} htttp-post-form "/login:username=^USER^&password=^PASS^F:incorrect" -V

## EXPLOITATION TOOLS

For exploiting a vulnerability we can use the tool which was used for web application vulnerability analysis and Database management.i.e **sqlmap**










