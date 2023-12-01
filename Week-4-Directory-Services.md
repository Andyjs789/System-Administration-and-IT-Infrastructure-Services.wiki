# Introduction to Directory Services  
## What is a Directory Server?    

**Directory Server** 
- Contains a lookup service that provides mapping between network resources and their network addresses. 
- Directory Server provides a central repository for storing and managing information. Almost any kind of information can be stored, from identity profiles and access privileges to information about application and network resources, printers, network devices and manufactured parts. 
  - The "ideal enterprise" quality directory server should support replication. 
    - **Replication** 
      - The stored directory data can be copied and distributed across a number of physically distributed servers, but still appear as one, unified datastore for querying and administrating. 
        -  It provides redundancy by having multiple service available simultaneously. So there will be minimal disruption to the service in the event that one of the server explodes, replication also decreases latency when you access the directory service. 
  - Directory services are useful for organizing data and making it searchable for an organization. 
    - This is achieved through a hierarchical model of objects and containers. 
      - The containers are referred to as organizational units or OUs and they can contain objects or more organization units. 
        - Similar in organization to a file system. 
          - OUs are like folders which can contain individual files or objects for directory service. OUs can also contain additional folders. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/05b87a76-dca3-4083-9c41-245449c072ac)  

  - Sub members inherit their characteristics of their parent OU. So any changes made to the higher level users OU would affect all sub values including sales, marketing and engineering. 
    - If just the Sales Users got a stricter password then the users under the Sales Users would have the same conditions/requirements. 

Someone with the responsibilities of a systems administrator, whether that's a system admin or IT support specialist would be responsible for the setup, configuration and maintenance of the directory server. 
  - This includes the OS itself on which the directory service would run. Standard OS management tasks are involved here, like ensuring that updates are installed and configuring standard services. Other responsibilities include the installation and configuration of the directory service itself.

## Implementing Directory Services    

In 1988, the X.500 directory standard was approved and included protocols like:
  - **Directory Access Protocol (DAP)**
  - **Directory System Protocol(DSP)** 
  - **Directory Information Shadowing Protocol (DISP)** 
  - **Directory Operational Bindings Management Protocol (DOP)** 
  - The most popular of these alternatives to DAP was
    - **Lightweight Directory Access Protocol (LDAP)** 
      - There are also open source implementations of directory services using LDAP
        - **Open LDAP**
          - Open LDAP supports a wide range of platforms like Windows, UNIX, Linux and various unique derivatives.  

Since these are open standards for communication and access for directory services, a bunch of different implementations of these services cropped up. 
  - **Microsoft Implementation aka Active Directory (AD)**  
 
There are also client tools used for accessing and administering a directory server. 
- **Microsoft Office Active Directory Users and Computers (ADUC)**

# Centralized Management  
## What is Centralized Management    

**Centralized Management** 
- A central service that provides instructions to all of the different parts of my IT infrastructure. 
  - Directory services are one of these services. 

Remember in earlier lessons when you created accounts and gave them access to resources on your computer. Imagine that you work for an organization that has dozens, hundreds, or even thousands of computers and people who use them. You can't possibly go into each of those computers to set them up.
  - Directory services provides centralized authentication, authorization, and accounting, also known as AAA. When computers and applications are configured to use directory services for AAA services, decisions about granting or denying access to computers, file systems, and other IT resources are now centralized. 
    - Now you can create a user account once and it's available for the entire network at once. 

EX: Let's say you have a network file system that you need to give everyone in the IT department access to. You could set up the network share then give it a list of user accounts to grant access to the share. But what happens when someone new joins the IT department or leaves? Instead of granting access based on who you are, what if you granted access based on **what you do**. 
  - In most organizations access to computer and network resources is based on your role in the organization. When you manage access to resources on a computer and on the network, you'll often grant and deny access based on user groups. 

If you are a systems administrator, then you might have permission to do things like creating user accounts and resetting passwords. You're allowed to do that because of your role as a systems administrator. If you add another systems administrator to your organization, you don't want to find out all of the things that a sysadmin should have access to, then grant them individual account access to each of those resources, that would just take forever. Instead, we'll create a group for sysadmins and add all system administrators to that group. Then we can give the system administrators group access to any resources they need. 

**Role-based Access Control** 
- If you or another person change roles in the company, then all you have to do is change the groups that you're part of, not the rights that you have to directly access resources. 

You can also centralize configuration management, just like you don't want to run around to every computer to configure user accounts. You wouldn't want to do that to set up printers, configure software, or mount network file systems. By centralizing the configuration management of your computers and software, you can create rules about how things should work in your organization.

# LDAP  
## What is LDAP    

**Lightweight Directory Access Protocol (LDAP)**  
  - Helps users find data about organizations, persons, and more. 
  - LDAP has two main goals:
    - To store data in the LDAP directory
    - Authenticate users to access the directory
  - You can create new user objects and modify/delete entries in the directory server database. 
  - An LDAP entry is just a collection of information that's used to describe something. 
    - EX: dn: CN=Devan Sri-Tharan, OU=Sysadmin, DC=example, DC=com
      - DN: Distinguished name. 
      - CN: Common Name
      - OU: Organizational unit
      - DC: Domain Component 

The takeaway here is that LDAP denotation is used for entries in directory services to describe attributes using values.

## What is LDAP Authentication    

**Bind Operation**
  - Authenticates clients to the directory server 
    - EX: You enter your account login information and password. Your information is then sent back to the website. It will use LDAP to check if that user account is a user directory and that the password is valid. If it's valid, then you'll be granted access into that account. 

There are three ways to authenticate: 
  - Anonymous 
    - Gives users access to a website without prompting them for a user name or password. 
  - Simple
    - Sending the LDAP server the fully qualified DN of the client (user) and the client's clear-text password. This mechanism has security problems because the password can be read from the network.
  - Simple Authentication and Security Layer (SASL) 
    - Consists of the client and the server exchanging SASL messages embedded inside LDAP "bind" requests and responses. The "bind" request contains a name field, which is the DN of the directory object that the client wishes to authenticate as. 
    - Requires both client and server to authenticate. 
      - One of the most common methods for this is Kerberos. 
        - **Kerberos** 
          - A network authentication protocol that is used to authenticate user identity, secure the transfer of user credentials, and more. 

# Active Directory  
## What is Active Directory    

**Active Directory** 
  - It runs on Windows Server and enables administrators to manage permissions and access to network resources. Active Directory stores data as objects. An object is a single element, such as a user, group, application or device such as a printer.
  - It knows how to speak the LDAP protocol and can inter-operate with Linux, OSX and other non Windows hosts using that protocol. 
  - **Group Policy Objects (GPO)** 
    - Ways to manage the configuration of Windows machines. 
    - A virtual collection of policy settings. 
      - A GPO has a unique name, such as a GUID. Group Policy settings are contained in a GPO. A GPO can represent policy settings in the file system and in the Active Directory. 
  - **Active Directory Administrative Center (ADAC)** 
    - A Microsoft tool that admins can use to manage objects in Active Directory; used a lot for everyday tasks. 

Some objects are containers which can contain other objects. Several of the default containers are just called containers and they serve as default locations for certain types of objects. 
  - **Organizational Unit (OU)** 
    - A folder or directory for organizing objects within a centralized management system. 
    - Containers normally cannot contain other containers, but OU's can. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/bbcbdaa0-58bc-474d-b245-5fdee84a51a4) 

  - The very first node in this tree is our domain. A domain will have a short name like, example, and the DNS name like, example.com. Objects, particularly computers in the domain, will be given a DNS name that lives in the domain's DNS zone. There's actually one level of hierarchy above a domain that we don't see in this tool. That's a forest.
    - **Forest** 
      - An Active Directory forest is the highest level of organization within Active Directory. Each forest shares a single database, a single global address list and a security boundary. By default, a user or administrator in one forest cannot access another forest.
      - Contains one or more domains and accounts can share resources between domains in the same forest. 
      - **Computer** 
        - This is where new AD computer accounts are created. 
      - **Domain Controller** 
        - A special server that provides critical services like authentication and authorization for an Active Directory domain. More specifically, a domain controller is a computer that runs the Windows Server operating system and that has Active Directory Domain Services (AD DS) installed on it. 
          -  They provide central authentication through a network security protocol called Kerberos. Domain controllers get to decide when computers and users can log onto the domain. They also get to decide whether or not they have access to shared resources like file systems and printers.
        - They host a replica of the Active Directory database and group policy objects. DCs also serve as DNS service to provide name resolution and service discovery to clients. 

Some changes to the AD database can only be safely made by one DC at a time. We task those changes to a single domain controller by granting it a **flexible single master operations** also known as FSMO. 
  - **Flexible Single Master Operations (FSMO)** 
    - Are special roles assigned to Active Directory domain controllers (DCs). Each FSMO role can be assigned to only one DC at a time, and that DC is the only one permitted to process a particular type of critical change to Active Directory. 

In order for computers to take advantage of the central authentication service of AD, they have to be joined or bound to Active Directory. Joining a computer to Active Directory means two things: 
  - AD knows about the computer and has provisioned a computer account for it. 
  - The computer knows about the Active Directory domain and authenticates with it. 

## Managing Active Directory    

When an active directory domain is first set up, it contains a default user account, administrator and several default user groups. 

**Domain admins** 
  - Are the administrators of the active directory domain. The administrator account is the only member of this group in a new domain. 
  - Since the domain can control the configuration of all of the computers that are bound to it, domain admins can become local administrators of all of those machines as well. 

**Enterprise Admins** 
  - A built-in group that by default has administrative access to all domains in a forest. Enterprise admins is a member of the administrators group in all domains in a forest. 

"The enterprise admin... has more authority than domain admins... and has rights across the entire forest." An enterprise admin has full control over the entire forest and can do anything that would affect multiple domains, like linking group policies to a site that can span domain boundaries. 

