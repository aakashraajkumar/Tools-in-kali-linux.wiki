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

Maltego is also a information gathering tool like nmap.They are used to gather security related information of the system.
It is useful for penetration testing.


