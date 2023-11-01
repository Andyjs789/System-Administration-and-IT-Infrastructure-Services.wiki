# Software Services  

**Software Services**
  - Services that employs use that allow them to do their daily job functions. 

**Platform Services**
  - Provides a platform for developers to code, build, and manage software applications. 

## Communication Services    

**Communication Services** 
  - Enables employees in a company to talk to one another. 

**Security Services** 
  - Adds a layer of security protection to our IT infrastructure. 

**Instant communications** 
  - **Internet Channel Relay (IRC)** 
    - A protocol used for instant messages. A client server model used widely in the 1990's as a way to facilitate all kinds of chats, group chats, and more. They are not as widely used today due to all of the social media instant chat messages that are available. 

  - **Paid for Options** 
    - Slack 
    - OpenIM protocols
      - Used and integrated into different communication applications. 
    - Most popular communication protocol is 
      - Extensible Messaging and Presence Protocol (XMPP)
        - It's an open source protocol used in instant messaging applications and social networking services. XMPP is even used in Internet of things applications, among other things. A few popular and free applications that use XMPP are Pidgin and ADM. 

## Email Protocol    

It's important for admins or IT support specialists to be able to configure email services for a company, to do this you need to have a domain name setup for your company. 
There are two ways to set up email for a company. 
  - Run your own managed server. 
    - Using this option, you set up the email server software on a server. Then you create a DNS record for your mail server. 
    - There are different DNS records. Remember that the A record is used for host names, but for email servers, we use MX for the mail exchange record. 
  - Use an email service provider, such as Google Suite.
    - You get to have all your benefits and protection provided by a paid service. 

**Email Protocols**
  - POP3
    - Post Office Protocol 
      - An email protocol that downloads emails from an email server onto your local device and then deletes the email for the email server. If you want to use POP3, you can only view it from one device. 
    - Benefits of using POP3 
      - If you need to keep your email storage under a certain quota, POP3 is a good way to maintain that storage limitation.
      - Another benefit of POP3 is privacy, your email can only be seen from your local device.
  - IMAP 
    - Internet Message Access Protocol 
      - Allows you to download emails from your email server onto multiple devices. It keeps your messages on the email server.  
  - SMTP
    - Simple Mail Transfer Protocol 
      - This is used to send emails and is one of the only protocols that do so. 

## User Productivity Services: Agreements and Licenses    

Depending on the organization you might need to get your users things like software development programs, word processing, graphical editors, finance software, and so on.
  - When using an open source software, the license agreement usually says it's free to use, share, and modify. 
  - When it's used as a consumer, agreements can say that only a specific person can use the software. 
    - In most cases, you can buy ten licenses and any ten people in your company can use it. If someone leaves the company or doesn't need the software anymore, you can take their license and give it to someone else in the company. 

## Web Server Security Protocols 

- **Hypertext transfer protocol (HTTP)**
  - Used to format and transfer web content around the internet
- **Hypertext transfer protocol secure (HTTPS)** 
  - The secure version of HTTP. Makes sure the communication your web browser has with the website is secure thorugh encryption. 
  - HTTPS is also referred to as HTTP/TLS or TTP/SSL. 
    - **Transport Layer Security Protocol (TLS)** 
      - Encrypts data sent over the Internet to ensure that eavesdroppers and hackers are unable to see what you transmit which is particularly useful for private and sensitive information such as passwords, credit card numbers, and personal correspondence. 
      - How to enable TLS
        - You need a digital certificate of trust from *Certificate Authority*
          - This will verify that your website is safe and that you are who you say you are and you're able to install it to your web server and it'll change to HTTPS from HTTP. 
    - ** Secure Socket Layer Protocol (SSL)** 
      - A way of securing communication between a web server and client. 
        - This is old and outdated, simply put, SSL version 3.0 was TLS 1.0. 
    
# File Services    

File storage services allow us to centrally store files and manage access between files in groups. You can set up a file storage server that will let users access a shared directory to modify, or add files.

## Network File Storage    

Fat32 is a file system that's compatible with Windows, Linux, and Mac OS; Fat32 is severely limited on the amount of data that can be stored. 

- **Network File System (NFS)** 
  - A protocol that enables files to be shared over a network. 
    - The file system is compatible on all major operating systems. The easiest way to set up an NFS server is by using a Linux environment. You can install NFS server software, then modify the configuration files for the directories that you want to allow shared access to. 
      - On each client machine that wants to access the server, you just mount the file system the way you would any other file system except, you'd use the host name instead of a physical disk device.
        - From here, you can just access the shared directory like you would any other folder. 

Even though NFS works with all major operating systems, Windows still have some operability issues. 
If your fleet consists mostly Windows machines, you might want to look at using something like Samba. 
  - **Samba** 
    - Similar to NFS. You can centrally share and manage file services.
      - Also, all major operating systems can use a Samba file share. 
    - The only reason you might want to consider Samba over NFS is because it works better with Windows operating systems.
    - Samba and SMB are different. 
      - **SMB** is a protocol Samba implements. 
        - When you create a window shared folder, it's actually using the SMB protocol. Samba itself is a software service suite used for file services. 

An affordable solution for file storage hardware is to use a network attached storage or NAS. 
  - **NAS** 
    - Computers that are optimized for file storage. 
    - They usually come with an operating system that is stripped down to just serve files over network. They come with a lot of storage space.  

## Mobile Synchronization    

With important data, you want to make sure your data is synchronized. 
  - Make sure the data is the same in two or more places. 
    - Cloud, Google storage, etc. 

Most organizations will care about business data like email, calendars, and contact information. You might also have apps that manage documents, photos, videos, and so on. Your challenge is to make sure that if the device is lost, you can still recover the data. The best way to do this in which you might be responsible for in your IT support role is to make sure our business-critical data is synced in at least two places.

# Print Services  
## Configuring Print Services    

When managing printer IT infrastructure, you need to have a place to centrally manage all your printers. You will probably be running commercial printers that also can report diagnostics information like low toner levels. 
There are a few different ways that printers can be managed. Setting them up really depends on how many printers you have and how many people are in your company. 

To set up a print server, all you have to do is install a print service on a server. 
  - Most server operating systems already come with the printer service readily available. 
    - Windows
      - There's a print and document service that can be enabled. All that needs to be done is to add the network printer service and install the drivers for those printers. 
    - Linux
      - Normally are pre installed on machines as CUPS.
        - **Common UNIX Printing System (CUPS)** 
        - Let me show you CUPS allows you to easily manage printers from a simple web URL. When your print server is set up, you need to add the printer to the client machine. Just search by the printer server name and connect to the device and start printing. 

You can also use a cloud service provider. 
  - This allows you to match your printers through a web browser. 
  - It also lets your users print through a web browser so no setup is involved on their machines.

# Platform Services  
## Web Servers Revisited    

  - **Platform Services**
    - Provides a platform for developers to completely build and deploy software applications, without having to deal with OS maintenance, server hardware, networking or other services that are needed to use the platform tools.

A web server stores and serves content to clients through the Internet. You can access web servers using a domain name like google.com. A web server itself stores web bars and runs an HTTP service or HTTP server that processes HTTP requests. Remember that HTTP is how the web formats and transfers web pages.

You can think of the web server as the physical server that stores web files and the HTTP server software.
  - When your web browser makes a request to fetch a web page from a URL, it sends an HTTP request that gets processed by the HTTP server. Then the HTTP server sends out an HTTP response with the content that you requested. 

-  The most used is Apache HTTP Server, most commonly referred Apache. 
    - Apache
      - Free and Open Source
        - To install: sudo apt-get install apache 2 -y
      - The host machine would be your own computer if you're hosting.
        - 127.0.0.1 or local host
      -The files comes with the default Apache installation 

## Load Balancers       

Load balancers monitor and route network traffic flowing to and from a pool of physical or virtual servers. Load balancers can be hardware (e.g., load balancing routers) or software (e.g., Citrix ADC Virtual Platform).
  - They distribute the traffic evenly, or by customized rules across multiple servers. 
  -  This function maximizes server performance and prevents the flow of traffic from overwhelming any one server and its resources. Basic server resources normally include CPUs, RAM, and network bandwidth. Servers can also offer other resources, like applications, file servers, database services, and more. 

Load balancers can also detect when a server has failed and can reroute and balance network traffic across the remaining servers. This important business continuity and reliability function is often referred to as high availability. Additionally, load balancers provide IT Support professionals with the ability to add and remove servers to the pool as needed. 

**Load Balancing Terminology:**

- **Client:** A computer or program that sends requests to a server. For example, a client could be a browser that requests a web page from a web server. It could also be a workstation requesting a file from a file server.

- **Host/node:** A physical or virtual server that receives network traffic from an Application Delivery Controller (ADC). The server is identified by its IP address. Whether the server is called a “host” or a “node” depends on the terminology used by the vendor of the load balancing solution.

- **Member:** A host/node that receives network traffic on a specified TCP port. The host/node is identified by its IP address plus the TCP port of the app that should receive network traffic. 

- **Pool/cluster/farm:** A grouping of hosts/nodes or members that offer similar services, such as application or web services.

- **Application Delivery Controllers (ADC):** Physical appliances, virtual appliances, or software that provide load balancing services by managing traffic between clients and host/node or member pools. ADCs can also provide other important services such as security and encryption. 

- **Path-based routing:** Routes network traffic based on URL paths.

- **Listener:** A software process that checks network traffic for client requests and forwards them to target groups.

- **Open Systems Interconnection (OSI) model:** Model that depicts the seven layers of computer data communications: 7-application, 6-presentation, 5-session, 4-transport, 3-network, 2-data, and 1-physical.

- **Front end:** In load balancing environments, the front end can include the ADC system and any virtual servers that act as proxies for client communications with the ADC system and the back end servers.

- **Back end:** In load balancing environments, the back end normally includes the pool/cluster/farm systems. The back end can also include disk storage systems. 

- **Distributed applications:** Software stored on cloud platforms or physical servers that can run on multiple networked computers at the same time. 

- **Containerization:** Isolated runtime environments that can deploy and run distributed applications through application virtualization. This method is faster and is more scalable than older load balancing solutions.

- **Availability Zones (AZs):** Regional data centers that host cloud platforms and are configured for high availability.

- **Elastic Load Balancer (ELB):** Enables the use of more than one Availability Zone. 

- **SSL/TLS:** Network protocols for encrypted communication.

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/5276ed01-b659-48ed-8d12-6d029d2b88a8)

The following steps are an example of one possible load balancing configuration using an ADC solution:

- **[Blue arrows]** The client sends a connection and an information request to the ADC service.

- **[Blue arrows]** The ADC listener detects and accepts the connection. Then the ADC load balancing service analyzes the best host (or member) routing path for the client request. The ADC changes the destination IP to the address (and possibly the TCP port) of the selected host (or member).

- **[Green arrows]** The host or member approves the client connection and routes a response to the client through the ADC.

- **[Orange arrows]** The ADC changes the source IP (and TCP port, if applicable) to a virtual server IP (and port) before forwarding the response to the client. The clients will continue to use the IP address of the virtual server for further communications.

Load balancing types
- **Application Load Balancer:** Operates at the application layer (HTTP and HTTPS) of the OSI model. Application load balancers also scan traffic for HTTP errors and coding bugs, as well as guard applications against distributed denial-of-service (DDoS) attacks. 

- **Network Load Balancer:** Operates at the transport layer (TCP/UDP) of the OSI model. Network load balancers can route millions of client requests per second and handle volatile workloads. Network load balancers also support static IP addressing and containerization, among other services. 

- **Classic Load Balancer:** Can operate at either the application layer (HTTP/HTTPS) or the transport layer (TCP/SSL). Classic load balancers use fixed ports for communication.

- **Gateway Load Balancers:** Operates at the network layer (IP) of the OSI model. Gateway load balancers have listeners on all ports that scan every IP packet in the network traffic and route each request to the target pools, as defined by the listener configuration. A gateway load balancer is the only point of entry and exit for network traffic.

## What is a Database Server?    

Customer information like news articles, videos, large amounts of text/image, or audio files generally get stored in a database. 
  - **Database**
    - Allows us to store, query, filter, and manage large amounts of data. 
    - Database service consists of database software that's running that you're able to read and write from. Common database systems like MySQL and PostgresSQL are widely used in application and web development and data analytics. 

# Troubleshooting Platform Services    

When we want to go to google.com, our browser is sending an HTTP request to the HTTP server on the web server. In turn we get an HTTP response. Sometimes this response returns the content that we want. Almost all the time, it will return a status message of the response.

**HTTP Status Codes**
  - Codes or numbers that indicate some sort of error or info messages that occurred when trying to access a web resource. 
    - Common Code:
      - 404 Not found
        - Indicates that the URL you entered doesn't point to anything. 
        - To be absolutely sure it's an actual 404 error code, you can check the HTTP response itself. 
          - Chrome: Chrome Developer Tools
            - Developer tools is a great resource for testing and debugging issues with the website or browser.
            - To find the HTTP response code, go to the Network Tab and then refresh. 
              - You can find and click the request you made, select it, and the status code will appear for that specific request. 
      - A 4XX code indicates an issue on the client side. 
      - A 5XX code indicates an issue on the server side. 
        - The web server that hosts this web content is experiencing issues.     
      - A 2XX code can tell us if our request is successful. 

# Managing Cloud Resources    
## Cloud Concepts    

When you use software as a Service or SaaS, the software is already pre-configured and the user isn't deeply involved in the Cloud configuration. 
  - **Software as a Service (SaaS)** 
    - Allows users to connect to and use cloud-based apps over the Internet. Common examples are email, calendaring, and office tools. 
      - If you choose a Cloud email solution like Gmail, a Cloud storage solution like Dropbox, or a Cloud productivity suite like Microsoft Office 365, there are only a small number of options for you to select or customize. 
  - The Cloud provider manages everything related to the service for you, including deciding whether VMS are hosted, ensuring that has enough capacity to serve your needs, falling back as frequently and reliably and more. 

When using IaaS you're hosting your own services in the Cloud.
  - **Infrastructure as a Service** 
    - A type of cloud computing service that offers essential compute, storage, and networking resources on demand, on a pay-as-you-go basis. 
  - You need to decide which of the many available machine types you'll use and what kind of storage they'll need.
  - When setting up Cloud resources, you need to consider regions. 
    - **Regions** 
      - A geographical location containing a number of data centers. 
        - Each of these data centers are called zones and each zone is independent of each other. 
          - If one of them fails, the others are still available and services can be migrated without visibly affecting users.  
    
**Public Clouds**
  - Cloud services provided to you by a third party
**Private Clouds**
  - When your company owns the services and the rest of your infrastructure- whether on-site or in a remote data center
**Hybrid Clouds**
  - A mixture of public and private. 
    - where some servers are owned by your company and some are owned by a third party. 

## Typical Cloud Infrastructure Setups    

  - **Load Balancer** 
    - Ensures that each VM receives a balanced number of queries. 

Whenever there's a request for your website, a different VM will be picked to serve the response. 
  - These types of services are usually configured to spin up more virtual machines when there are a lot of queries and to shut down some of the VMs when the number of queries goes down.     
    - **Autoscaling** 
      - It allows the service to increase or reduce capacity as needed, while the service owner only pays for the cost of the machines that are in use at any given time. 
        - Because autoscaling will shut down machines when the demand is lower, their local disks also disappear and should be considered short lived. 
          - If you need data persistence, you have to create separate storage resources to hold that data and connect that storage to the VMs.

Most cloud providers include monitoring and alerting solutions as part of their services. You can configure when and how you want to be alerted if the monitoring infrastructure detects performance issues. 

# Common Cloud Models    

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/53346a7f-609a-44a1-b1b4-f1a014d37b85)

**Software as a Service (SaaS)** 
  - SaaS providers allow users to use their software with an internet browser or application instead of having to download software to a specific device. Users access information from any device through a login. The SaaS vendor stores all user data and files online instead of on the user’s physical equipment. 

**Platform as a Service (PaaS)** 
  - PaaS offers computer hardware and software in the cloud that allows users to develop and deploy applications or cloud based services. PaaS makes buying, developing, configuring, managing, and installing software and hardware unnecessary. 

**Infrastructure as a Service (IaaS)** 
  - IaaS provides an IT infrastructure to a company over the internet and on-demand. IaaS provide access to things like virtual machines, containers, networks, and storage. This service reduces the need to purchase expensive hardware. IaaS allows companies to centralize infrastructure for faster disaster recovery. 

**VPN as a Service (VPNaaS)**
  - VPNaaS secure networks through a cloud-based connection between the employee and the organization’s network. Using this approach eliminates the need for a physical VPN endpoint. 

**Function as a Service (FaaS)**
  - FaaS is an event-based service that lets developers do the building, running, and managing functions directly in the cloud without needing to maintain a server. Event-based systems use an event, such as a website click, to trigger communication within a system.

**Data as a Service (DaaS)**
  - DaaS provides data access as a service to a business. It manages the data companies generate and uses APIs to deliver data from various sources on demand. DaaS allows companies to organize and access the data they need. DaaS monetize by providing access to data. By increasing accessibility to data, DaaS can lower the cost of data-driven decision making, remove personal bias in data collection, and innovation. 

**Blockchain as a Service (BaaS)**
  - BaaS is a newer and increasingly mainstream cloud model that uses a non-centralized system. This model uses encrypted, connected blocks of information for higher security than standard cloud services. BaaS is used to store smart contracts and high-security documents. This model authenticates users without needing additional applications. SaaS services may adapt BaaS as a standard feature to address the risk of hacking. 

Four Types of Cloud Computing

  - **Public clouds:** cloud environments created from IT infrastructure owned by a provider such as Google Cloud or Amazon Web Services. Public clouds host the data of multiple companies. Be aware that public clouds do not provide absolute security for the information it stores. 

  - **Private clouds:** serve a single business or organization. The cloud runs behind an internal firewall. Private clouds can be deployed and managed by a third-party vendor. 

  - **Multiclouds:** involve using more than one cloud service from more than one vendor. These can be private or public. 

  - **Hybrid clouds:** blend at least two public or private cloud services and connects them with internal networks, such as local area networks or VPNs.  

## When and How to Choose Cloud    

Using Cloud infrastructure doesn't require a large upfront investment. It's a good choice if you aren't sure how long you need it. 

Choosing to use Cloud infrastructure also makes sense when you have demand that varies greatly throughout the year. If you operate a website that gets a lot of traffic during one season, but much less for the remainder of the year, you wouldn't want to invest a lot of infrastructure just to have it sit idle most of the time.

Another reason to choose the Cloud is geographical location. If your users, employees of your company or external users of your services are distributed around the world, having all of your servers on-site won't satisfy their needs. You'll want to use a provider that has data centers in or close to the locations that you want to serve.

# Module 3 Glossary    

  - **Autoscaling:** A system that allows the service to increase or reduce capacity as needed, while the service owner only pays for the cost of the machines that are in use at any given time

  - **Databases:** Databases allow us to store query, filter, and manage large amounts of data

  - **File storage service:** Allows to centrally store files and manage access between files and groups

  - **HTTPS:** Hypertext Transfer Protocol Secure is a secure version of HTTP that ensures the communication your web browser has with the website is secured through encryption.

  - **HTTP status code:** The codes or numbers that indicate some sort of error or info messages that occurred when trying to access a web resource

  - **Hybrid cloud:** Used to describe situations where companies might run things like their most sensitive proprietary technologies on a private cloud or on premise while entrusting their less sensitive servers to a public cloud

  - **Load balancer:** Ensures that each VM receives a balanced number of queries

  - **Network file system:** A protocol that enables files to be shared over a network

  - **Platform services:** A platform for developers to completely build and deploy software applications, without having to deal with OS maintenance, server hardware, networking or other services that are needed to use the platform tools

  - **Private cloud:** When a company owns the services and the rest of the cloud infrastructure, whether on-site or in a remote data center

  - **Public cloud:** The cloud services provided by a third party

  - **Regions:** A geographical location containing a number of data centers

  - **Software services:** The services that employees use that allow them to do their daily job functions, such as word processors, Internet browsers, email clients, chat clients, and more

  - **Web server:** A web server stores and serves content to clients through the Internet.