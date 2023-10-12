# Intro to IT Infrastructure Services  
## Types of IT Infrastructure Services    

- **Infrastructure as a Service (IaaS)** 
  - IaaS providers give you pre-configured virtual machines that you can use just as if you had a physical server. 
    - Some popular IaaS providers are Amazon web services and their elastic compute cloud or EC2 instances, Linode which rents out virtual servers, Windows Azure and Google Compute Engine. 

If your company is large networking is usually taken care of by a dedicated team but in smaller companies you probably be responsible for setting up the network. Network can be integrated in an IaaS provider, but in recent years it's also been branched off into its own cloud service Networking as a Service or NaaS. 
  - **Networking as a Service (Naas)** 
    - NaaS allows companies to offshore their networking services so that they don't have to deal with the expensive networking hardware. 
    - Network as a service, or NaaS, is a business model for delivering enterprise WAN services virtually on a subscription basis. It can be complicated to configure and operate routers and protocols, WAN optimizers and other components, such as firewalls or software-defined WAN (SD-WAN) endpoints. 
      - This is so that the cost of physical machinery isn't necessary and everything can be done online through subscription methods. 

The cloud alternative to maintaining your own software is known as Software as a Service or SaaS.
  - **Software as a Service (SaaS)** 
    -  Instead of installing a word processor on every machine, you can use Microsoft Office 365 or Google G Suite. These are both services that you can purchase that allow you to edit word documents, process spreadsheets, make presentations and more all from a web browser. 

If you want an all in one solution to building and deploying a web application, you can use something called Platform as a Service or PaaS.
  - **Platform as a Service (PaaS)** 
    - This includes an entire platform that allows you to build code, store information in a database and serve the application from a single platform. Popular options for PaaS are Heroku, Windows Azure and Google App Engine. 
      - Literally, everything is set up for you. 

  - **Directory service**
    - Centralizes your organization's users and computers in one location so that you can add, update and remove users and computers. 
      - Directory services can also be deployed in the cloud using Directory as a Service or DaaS providers.  


# Physical Infrastructure Services  
## Server Operating System    

- **Server Operating Systems** 
  - Regular operating systems that optimized for server functionality. 
    - This includes functions like allowing more network connections and more RAM capacity. 
      - Most operating systems have version specifically made for servers. In Windows, you have Windows Server. In Linux, many distributions come with server counterparts like Ubuntu Server, which is optimized for server use.
    - Server operating systems are usually more secure and come with additional services already built in. 

## Virtualization    

Two ways you can run your services: 
  - **Dedicated Hardware** 
    - Performance: Better
      - This is because you only have one service using one machine rather than having many on one. 
    - Cost: Worse 
    - Maintenance: Worse 
    - Points of Failure: Worse
  - **Virtualized Instance**  
    - Performance: Worse
    - Cost: Better
      - This is because you could do everything on one machine rather than purchasing and repeating for every member. 
        - One of the huge benefits to virtualizing your service is that you can have 10 services running on 10 different virtual instances, all on one physical server.
    - Maintenance: Better
      - With virtualized service you can quickly stop your service or migrate them to another physical server. Then take as much time as you need for maintenance. 
    - Points of Failure: Better
      - When you put a service on one physical machine, and that machine has issues, you're entering a world of trouble. With virtualized servers, you can easily move services off a physical machine and spin up the same service on a different machine as a backup.
When you virtualize a server, you're putting lots of virtual instances on one server. Each instance contains a service. 

## Remote Access Revisited    

Remote Access Tool: 
  - **Linux** 
    - OpenSSH 
      - Need to install an SSH client on the machine you're connecting from. 
        - >- EX: sudo apt-get install openssh-client 
        - Then install an SSH server on the machine you're connecting to. 
          >- EX: sudo apt-get install openssh-server 

  - **Windows** 
    - To access the CLI remotely
      - WinRM or Putty 

### Reading: Remote Connections 

- **Secure Shell or Secure Socket Shell (SSH)** 
  - A network protocol and suite of tools that can be used to establish a secure connection between a computer and a private network over the internet. 
    - SSH is included with Linux/Unix and Mac Server OS. 

- **Remote Monitoring and Management (RMM)** 
  - Used to remotely monitor and manage information systems. 
  - Having a RMM agent on each endpoint within a networking sends periodic status reports about the health of each endpoint to support staff. 

- **Remote Desktop Protocol (RDP)** 
  - The protocol that is available for both MAC and Window OS. It allows the user to access their physical computers housed at the office. 
    - RDP works by encrypting and transmitting the user’s desktop, data, keystrokes, and mouse movements over the internet. Users may notice delayed responses to their keystrokes and mouse activity during the transmission process. RDP creates a dedicated network channel and uses network port 3389 to transmit this information using the TCP/IP protocol standard. 

- **Virtual Private Network (VPN)** 
  - VPNs are often described as private tunnels through the public internet. Organizations can use VPNs to create encrypted connections over the internet between remote computers or mobile devices and the organizations’ networks. 
    - VPNs might not be the right solution for organizations that need to provide restricted levels of network access to groups like contractors or vendors.


# Network Services  
## FTP, SFTP, and TFTP    

- File Transfer Service 
  - **File Transfer Protocol (FTP)** 
    - A standard network protocol used for the transfer of files from one host to another over a TCP-based network, such as the Internet. FTP works by opening two connections that link the computers trying to communicate with each other.
      - It's not a super secure way to transfer data because it doesn't handle data encryption. The FTP service works much like our SSH service. 
    - Clients that want to access an FTP server have to install an FTP client.
    - FTP is primarily used today to share web content. If you use a website host provider, you might see that they have an FTP connection already available for use. They can easily copy files to and from your website. 
  - **Secure Transfer Protocol (SFTP)** 
    - During the SFTP process, data is sent through SSH and is encrypted. 
  - **Trivial Transfer Protocol (TFTP)** 
    - Is a simpler way to transfer files than using FTP. TFTP doesn't require user authentication like FTP, so any files that you store here should be generic and not need to be secure. 

A method of booting a computer is:
  - **Pixie Boot/Pre boot Execution (PXE)** 
    - This allows you to boot into a software that's available over the network. 
    - A common use case for organization that wants to install software over a network is to keep operating system installation files, but TFTP server. That way, when you perform a network boot, you can be automatically launched into the installer. 


## NTP    

- **Network time Protocol (NTP)** 
  - It's used to keep the clock synchronized on machines connected to a network. 
    >- EX: Airports utilized synchronized clock systems and many of the systems use NTP. This is because the information that you see on your departure and arrival screen, has to match the time that the air traffic controller team seems for their airplanes. 
  - You can use a Local NTP Server or a public NTP server. 
    - To set up a **local NTP server**, you can install NTP server software on your managed server. Then, you install NTP clients on your machines and tell those computers which NTP servers to sync their time to. 
      - This is a great option, because you can then manage the entire process from end to end.
    - To set up a public NTP server; Public NTP servers are managed by other organizations that your client machines connect to in order to get synchronized time. 
      - This is an awesome way to utilize NTP without having to run a dedicated NTP server. 
        - But if you have a large fleet of thousands of machines, it's a better etiquette to be running your own NTP service.

In the IT world machines need to have accurate time across the network for a lot of reasons. There are some security service like Kerberos, and network authentication protocol that depend on the time being consistent across the network to work. 

## Network Support Services Revisited    

- **Intranet** 
  - An internal network inside a company; accessible if you're on a company's network.  
  - An intranet can be defined as a private network used by an organization. Its primary purpose is to help employees securely communicate with each other, to store information, and to help collaborate. 
    - Intranets are most commonly seen in large enterprises and can be incredibly valuable tool for employee productivity. 

- **Proxy Server** 
  - Acts as an intermediary between a company's network and the Internet. 
  - A proxy server is an intermediary server that retrieves data from an Internet source, such as a webpage, on behalf of a user. They act as additional data security boundaries protecting users from malicious activity on the internet. Proxy servers have many different uses, depending on their configuration and type. 
    - Proxy servers can also be used to monitor and log internal company network activity. They can be configured so certain websites are filtered from being accessed. 


## DNS 

- **Domain Name System (DNS)** 
  - Maps human-understandable names to IP addresses 
  - When you connect to a network, you're using the DNS server address that was provided by the router you connected to. It updates your network setting to use that DNS server address, which is usually your ISP's DNS server. From there, you're able to access pretty much any website. 

Why do you need to set up your own DNS servers? 
  - The DNS just works out of the box. Well, there's two reasons. 
    - First, if you're running a web service like a website, you want to be able to tell the Internet what IP address to reach your website. To do that, you need to set up DNS. 
    - Second reason is that you probably want to work on your server or user machines remotely. 
      - In theory, you could remote access into them through an IP address, but you could also just use an easy to remember host name. To do that, you need DNS to map the IP address to the host name. 


## DNS for Web Servers    

We can use a web server to store and serve content to clients that request our services. We'll probably want to store website content on our web server. If clients want to reach our website, we need to set up DNS so that they can just type a URL to find us. 
How to set up DNS: 
  - Get a domain name by purchasing one. 
    - Any name that is available will work. 
  - Point our website files to the domain name 
    - Our website files can be stored on a cloud hosting provider or we can decide to control this ourselves and store it on our own servers. Typically, domain registrars also provide cloud hosting services but they can charge you a monthly fee to host your web files for you. 
    - There is an option to host the website by ourselves. 
      - To point our new domain name to where our web content is located: 
        - Most domain registrars can provide you with DNS settings and you can give the IP address of where your content is stored. 
        - If you decide not to use your domain registrar to host DNS for you, then you have to set up an authoritative DNS server for your website. 
          - Authoritative DNS Server 
            - The authoritative DNS server is the final holder of the IP of the domain you are looking for. When you write a domain name in your browser, a DNS query is sent to your internet service provider (ISP). The ISP has a recursive server, which might have the needed information cached in its memory. 


## DNS For Internal Networks    

The other reason we might want our own DNS servers is so we can map our internal computers to IP addresses. That way, we can reference a computer by name instead of IP address. 
  - Ways to do this: 
    - Using a local host file that contains static IP addresses to host name mappings. 
      >- NOTE: We learned that host files in networking allow us to map IP addresses to host names manually. 
      - **Local Host** 
        - Just references back to the computer. 
        - Local host is commonly used as a way to access a local web server. If I change this IP address mapping to ww.google.com, then save and open a web browser and type www.google.com, it won't take me there. 
          - This is because a DNS query first checks our local host file, then our local DNS servers. If there's an entry for google.com in my host file, it will go to that IP address instead. It just reads that the IP address is your own computer. 
          - EX: Let's say, I wanted to access Natalie's computer at 192.168.1.5, and her host name is catlady.examplecompany.com. I would have to enter this in my host file for every single computer in my fleet. 
            - We can set up a local DNS server that contains all the organization's computer names mapped to their IP addresses. This is a more central storage location for this information. Then we change our network settings for all our computers to use this DNS server instead of the one given to us by our ISP. 
    - It can be integrated with a directory service, which handles user and machine information in a central location like Active Directory and LDAP. 
      - Once we set up DNS and our directory service, it will automatically populate with machine to IP address mappings. There's no need to enter this information manually.  


## DHCP  

When managing IT infrastructure and you want to connect a computer on a network you have two options. You can grant a static IP address or give it a DHCP assigned IP address. 
  - When you use the static IP address, you have to keep track of every IP address you assigned a computer and manually entered in the network settings. 
  -  If you enable DHCP, your computers will be leased an IP address from a DHCP server. They'll automatically get IP addresses and you don't have to worry about manually setting addresses.
    - If you ever decide you need to expand your IP address range, you don't have to change anything on the client machines either it just happens automatically. 
  - If you want to integrate with DNS you need the address of your local DNS servers what gateway you should assign and the sub net mask that gets used. Once you saw the DHCP server software you have to configure the settings with this information.

## Unable to Resolve a Hostname or Domain Name    
    
The example is used is the user is unable to access Google
  - First, if you are unable to resolve a domain name, check that your network connection is actually working. 
    - Just to check, try to ping a website you know to make sure the website itself isn't down. 
  - Then verify that your DNS server is giving you a correct address for google.com. 
    - Use NS lookup 
      - NS lookup gives the name server of a host or domain name. 
      - From here, we can rule out if DNS is an issue by verifying that the hostname points to a name server. If we copy the IP address or the results and paste it into the web browser, it should resolve the website name if DNS is working. 
> Within the example you find that DNS settings aren't working correctly. When using the IP address it's different form the IP address your received when you pinged google. 
  - This example was not working because the IP address in your Local Files was named www.google.com therefore, it was redirecting you back to your original address. 
