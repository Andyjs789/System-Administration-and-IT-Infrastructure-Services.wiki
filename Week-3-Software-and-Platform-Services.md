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


