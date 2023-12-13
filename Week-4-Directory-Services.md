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

## Managing Active Directory Users and Groups    

Using *ADAC* you create a new user with a right click selection. 
  - **Security Account Manager (SAM)** 
    - A database that is present on computers running Windows operating systems that stores user accounts and security descriptors for users on the local computer. 

AD administrative console lets us create user accounts one at a time. But eventually, we're going to need to create a whole bunch of accounts at once.
Everything that's being done in ADAC can be done in PowerShell. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/8d8e3d63-514b-443e-9866-7e50a60c9596)  

Down at the bottom of the console is a Windows PowerShell history pane, that we can expand to see the commands that are being run by ADAC. When describing the full path of an object in AD, it's normally common to use L dot notation.

## User Accounts and Groups    

In the "new group" box, there are two mandatory settings: 
Group Type and Group Scope 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/498831bc-fbf9-4ce4-baf7-738346f213ab)  

The most common and the only one that will be discussed is the security group.
  - **Security Group** 
    - Can contain user accounts, computer accounts or other security groups. 
      - Domain users and domain admins are security groups, they're used to grant or deny access to IT resources. 
  - **Distribution Group** 
    - Only designed to group accounts and contacts for email communication. 
      - Cannot use Distribution group for assigning permissions. 
      - Would be used to create an email list that included people from outside your domain. 

**Group Scope** 
  - Has to do with the way that group definitions are replicated across domains. Keeping a lot of large groups synchronized in very large network is a complicated problem. So active directory gives us different types of groups to manage that complexity. 
  - **Domain Local** 
    - This is used to assign permission to a resource. 
      - An example of this would be to create a domain local group that has read access to a network share called Research Share Readers and another with write access called Research Share Writers. 
  - **Global** 
    - This is used to group accounts into a role. 
      - Our example researchers group is a global group. You could have other role-based groups like sales or management. 
  - **Universal** 
    - This is used to group global roles in a forest. 
      - Domain local and global groups aren't replicated outside of the domain that they're defined in, but universal groups are.

## Managing Active Directory User Passwords    

Once a user changes their password in active directory that changes effective on every machine that they are permitted to log onto. With certain exceptions AD doesn't store the user's password instead it stores a one way cryptographic hash of the password. A password turns into a hash easily but a hash can't easily turn into a password. 

After providing the right information for the account, they request their password to be reset because they forgot it. 
  - You can right click on the user account and then right click his account and click reset password. 
  - User accounts can be locked by Active Directory due to failing to guess the correct password.
    - Once this is done, no one can authenticate with the account until the account is unblocked by an admin. 

If this person has used the NTFS, encrypting file system or EFS feature to encrypt files, they can lose access to those files if their password is reset. 

## Joining an Active Directory Domain    

Joining a computer to Active Directory means two things that AD knows about the computer and has provisioned a computer account for it. The computer knows about the Active Directory domain and authenticates with it.
  - EX: I'm logged into a Windows computer that isn't joined to a domain. This is called a workgroup computer. The name comes from windows work groups, which are a collection of stand-alone computers that work together.
    - Windows work groups aren't centrally administered, so they'd become harder to manage as the seize of the network grows. 
    - Joining the Computer to the domain
      - ![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/8f38c666-549d-480c-9f8e-120b5c6dceed)  
      - Then hit change afterwards, in this window you can see that you have the options to be a member of a domain or a  workgroup. 
      - I'm going to go ahead and enter our domain name, which is example.com. Now, when I click "Okay" this computer will reach out on the network to find a domain controller for my AD domain. Once it finds the DC, I'll be asked for a username and password to authorize the computer to be joined to the domain. 
      - The domain controller creates a computer account in the domain for this computer, and this computer reconfigures itself to use AD authentication service.
    - Joining the Computer to the domain through CLI 
      - ![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/f1a5bf91-acea-4391-af1c-051e7ad783a1)  
        - The command above is what to put to join domain through CLI 

Over the years, there have been several versions of Active Directory. We refer to these versions as functional levels. An Active Directory domain has a functional level that describes the features that it supports. 
If you administer Active Directory. You need to know what your domain and forest functional levels are, and may someday need to upgrade your Active Directory forest or domain support new features. 

## Group Policy: Group Policy Object (GPO)    

**Group Policy Object (GPO)** 
  - A set of policies and preferences that can be applied to a group of objects in the directory. 
    - *Policies*
      - Settings that are reapplied every few minutes and aren't meant to be changed even by the local administrators.   
       >- Using group policy would help standardize the user preferences for each of these teams and help make it more manageable for you to configure, you can create login and log off scripts and apply them to users and computers, you can configure the event log, telling the computer what events should be logged and where the logs should be sent. You can say how many times someone can enter the wrong password before their account is locked. You can install software that you want to be available and block software that you don't want to run. 
  - When you link a GPO, all of the computers or users under that domain, site, or OU will have that policy applied. 
  - A GPO can contain computer configuration, user configuration, or both. 
    - *Computer Configuration* 
      - Applied when the computer signs into the active directory domain. This will happen each time the computer boots into Windows unless it's disconnected from the network at the time it's booted up. 
    - *User Configuration* 
      - Applied when the user account is logged onto the computer. 
    - In each case, once the GPO is in effect, it's checked and enforced every few minutes. 

How do domain joined computers actually get the GPOs?    
  - When a domain joined computer or user signs into the domain by contacting a domain controller, that domain controller gives the computer a list of group policies that it should apply. The computer then downloads those policies from a special folder called SYSVOL. 
  - This folder is replicated between all of the domain controllers and can also contain things like log in and log off scripts. Once the computer has downloaded its GPOs, it applies them to the computer. 

**Windows Registry** 
  - A hierarchical database of settings that Windows, and many Windows applications use for storing configuration data. 
    
## Group Policy Creation and Editing    

**Group Policy Management Console (GPMC)** 
  - You can also find this in the Server Manager or by running gpmc.msc from the command line.  

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/bf5edda1-7bbb-4f91-8900-3884fe9089d8) 

  - On the left, we see the structure of Active Directory.
  - GPMC added several containers to it's GUI. These aren't AD containers I'll use. There are management interfaces that only show up in GPMC. 
  - The Group Policy Objects container will hold all of the GPOs that are defined in the domain. 
  - The WMI filters container is used to define powerful targeting roles for your GPOs. 
    - **Windows Management Instrumentation (WMI)** 
      - A set of specifications from Microsoft for consolidating the management of devices and applications in a network from Windows computing systems. WMI provides users with information about the status of local or remote computer systems. 
  - Group Policy results is a troubleshooting tool that's used to figure out what Group Policies apply to a computer and user in your network. 
    - You would use this tool to check on Group Policies that are already applied to a computer or user. 
  - Group Policy modeling is used to predict which Group Policies will apply to a computer or user in your network. 
    - You use this tool if you wanted to test a change to your GPOs, OUs, or WMI filters before making real changes in your Active Directory.  

Remember that the users and computer containers are not Organizational Units. Group Policy Objects can only be linked to domain sites and OUs. If computer and user objects are in the default containers, they can only be targeted with GPOs that are linked to domains and sites. 

In a brand new Active Directory domain, there'll be two GPOs that are automatically created; the Default Domain Controller Policy and the Default Domain Policy. 
  - The Default Domain Policy is a default GPO that's linked to the domain. It applies to all of the computers and users in the domain. 
  - The Default Domain Controller Policy is linked to the Domain Controllers OU, and applies to the domain controllers. 
 
### Changing one of the Settings in Default Domain Policy    

Before anything, create a back up for the GPO. 
  - Right-click "Policy" and choose Backup. 

To Change: 
  - Right-click "Policy" and choose edit. 
    - This opens the Default Domain Policy into the Group Policy Management Editor. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/ca3b05b7-1895-4e65-9f9b-7d1f9295d7ce)  

  - It will show you that the GPO is divided into two sections;
    - Computer Configuration 
    - User Configuration 

You can use a settings report as a roadmap to finding the policy that you want to change. 
In this instance, it's going to be the login attempts that we are trying to change. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/2f26c623-e56f-4a9f-b81e-455728806e39)  

Following down the line, you can go from Computer configurations, to Policies, to Windows Settings, to Security settings , and then Account Policies. 
  - Within the Account Policies, there are 3 policies 
    - Password Policy
    - Account Lockout Policy
    - Kerberos Policy 
> If a Policy is not defined, the GPO won't make any changes to that setting on the computer that it's applied to. 

  - If you double click on these policies, there will be a tab that says "Explain" that will tell you what the policy configures and what to expect if the policy is not defined. 
    - Within the explanation in this example, it shows that if the account login attempt is set to zero than there can be no failures in logins. 
  - To change, there is the other tab that gives a numerical value to change. 
    - Notice that policies can be tied together and may effect each other depending on the change. 
  - When you hit "apply" this will immediately place the policy in action.
    - Normally you want to test out your new policy before launching. 

To Restore: 
  - In the GPMC, right click again on "Default Domain Policy" in the Group Policy Objects and select "Restore" 
  - It lists each of the GPO backups that are in the folder that we choose. The name of the policy and the time that it was backed up are listed here along with any descriptions that we provided when we did the backup. If I click on View Settings, it will launch my web browser with the settings report of the backup. 

To use Safely:
  - Let's say I have a GPO code, example policy. I want to make changes to example policy, but I want to test the changes first to make sure that I don't break production machines. First, I set up a testing OU that contains test machines or user accounts. 
  - If example policy is usually linked at example.com finance, then computers, then I can create example.com finance computers test and put testing machines in the test OU. This lets the test machines keep all of the existing production GPOs, but gives me a place to link a test GPO that'll override production.
  - To do this in this example: 
    - Click "Example" then "New" then "OU" and type in finance. 
      - Underneath that, you create another OU in finance and type in Test  
    - You then go to the policy you want, COPY and PASTE it in the GPO so that it can have the default permissions of all the other GPOs. 
      - This will create a copy of whatever policy you wanted. 
    - From here, you go back to your test OU and right click and click "Link" and choose the policy you want. 

## Group Policy Inheritance and Precedence    

It's a good practice to create a very restrictive GPO that uses very secure conservative security policies and link that to the whole domain. This gives a secure default policy, but some computers need access to certain restrictive parts that go against the GPO. 
  - EX: Finance needs Excel Macros that are restricted within the general GPO. 
    - Public access computers need a different wallpaper other than the standard wallpaper for the GPO. 
When multiple GPOs that contradict each other happen on the **same** computer, there is a certain order based on a set of precedence rules that are followed. 
  - GPOs are applied based on the containers that contain the computer and user account GPOs that are linked to the least specific or largest container are applied first. GPOs are linked to the most specific or smallest container are applied last.    
    - In other words, the most vague and largest containers GPO will initiate, but the further down the line and the more specific you get in terms of container, the last GPO will have the final say and restrict/non-restrict regardless of previous GPO contradictions. 
      - First, any GPOs linked at the AD site are applied then any linked at the domain and then any OUs in order from parent to child. If more than one policy tries to set the same policy or preferences, then the most specific policy wins.
    - When two GPOs are within the same container, there is an order within the OU that tells you which goes first. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/a2ccb684-a57d-42a4-8d37-3c6ca199c2fb)  

    - The highest number is the lowest ranked GPO. So its settings are applied first. Network printers, sales is applied first and network drives sales is applied last. If anything, the network drive policy contradicts the network printer policy and the drive policy wins out.

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/d0b7444a-305b-4b54-b15d-4193e684d6b5)  

  - The Linked Group Policy Objects tab only had one policy, but when switching tabs to Group Policy Inheritance you can see how many GPOs are being applied to "computers" OU. 
    - The precedence lets you know the order in which the GPOs will be in. 
    - The location tells you where the policy was linked. 

**Resultant Set of Policy (RSoP)**  
  - Refers to all the group policies applied to a user and computer.
    - In Microsoft Windows systems, an RSoP utility (Rsop. msc) is provided to gather computer-specific policy information and create a report about the group policy settings being applied to users and computers.
  - When you add all of the group policies together for a specific machine and apply precedents rules to them.
  - There are a lot of ways to get an RSoP report. 
    - Right Click the Group Policy Results and go to Wizard. 
    - This wizard will walk through generating a resultant set of policy report for the computer and user of the persons choice. The computer that runs this report will make a remote connection to that computer and ask you to run the report. The report will then be visible in my local GPMC. 
    - Type in the user you want the report in and get to Finish option. 
    - The report will show up under the GPMC. 

There are a couple different reasons why the report may not run either, as stated before, there is a connection that needs to be established for remote. 
  - The PC could be powered off, disconnected from the network, firewall rule that prevents remote reports, etc... 

## Group Policy Troubleshooting    

Common troubleshooting tasks: 
  - A user isn't able to login to their computer or isn't able to authenticate to the Active Directory domain. 
    - There are multitude of reasons of why this could've happened:
      - Too many attempts at a password, changed security settings, software bugs, etc.. 
      - What's important is to ask the right questions to find out exactly what happened. 
    - If a domain computer isn't able to locate a domain controller that it can use for authentication, then nothing that relies on Active Directory authentication will work.
    - Any networking issue that would prevent the computer from contacting the domain controller or its configured DNS servers, which is used to find the domain controller, could be an issue.
      - Why is DNS so important? 
        - In order for the computer to contact a domain controller, it needs to find one first. This is done using DNS records. The domain computer will make a DNS request for the SRV records matching the domain that has been bound to.
        - If the computer can't contact his DNS servers, or if those DNS servers don't have the SRV records that the computer is looking for, then it won't be able to find the domain controller. 
           - The SRV record we're interest in: _adapt._ tcp. dc._ msdcs.DOMAIN.NAME 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/8f090bd9-a1cd-42ec-a005-a9e7666fe1c7)  

  - Circled are the SRV records for the domain controller. 
    - If the SRV records did not show up then there is a possibility that the DNS is misconfigured. 
      - Domain computers need to use the DNS servers that host my Active Directory domain records. This will often be one or more domain controllers, but it can be a different domain server. Either way, the appropriate DNS servers to use for domain computers should be known and documented. Compare the configuration of the machine to the known good configuration and see if it needs to be adjusted. 
    - If you're resolving some SRV records, but they appear to be incomplete or incorrect, then in-depth troubleshooting may be required. 

Depending on the configuration of your domain and your computers, it's common that local authentication will continue to work. For a little while, at least. Once someone logs into a domain computer, information required to authenticate that user is copied to the local machine. This means that after the first login, you'll be able to login to the computer, even if the network is disconnected. 
  - You won't be authenticated to the domain or authorized to access any domain resources like shared folders. Just because someone is able to login doesn't mean that they're able to find the domain controller. 

Another issue that can prevent users from authenticating has to do with the clock. Kerberos is the authentication protocol that AD uses, and is sensitive to time differences.
  - Not local time zones, but relative UTC time (Coordinated Universal Time). 
    - If the domain controller and computer don't agree on the UTC time, usually within five minutes, then the authentication attempt will fail. Domain computers usually synchronize their time with domain controllers with the Windows time service. 
      - But this can sometimes fail. If the computer is disconnected from a domain network for too long, or if the time is changed by software or a local administrator to be too far out of sync, then the computer may not automatically resync with a domain controller. 
        - You can manually force a domain computer to resync by using the w32tm/rsync command.

## Group Policy Troubleshooting: Common Issues    

A common issue that you might have to troubleshoot is when a GPO-defined policy or a preference fails to apply to a computer. 
If you're using GPO to manage configuration on your machines, then maybe there'll be a piece of software that should be present. Or there may be a mapped network drive that's missing or a number of things. The common factor will be that something that you created a GPO to configure won't be configured on one or more computers. 
  - 3 Most Common Reasons: 
    - **The way Group Policies are applied:**
      - Depending on how the domain is configured, the Group Policy Engine that applies policy settings to the local machine, may sacrifice the immediate application of some types of policies in order to make log on faster. 
        - This is called **Fast Log-on Optimization** 
      - Also, the Group Policy Engine usually tries to make GPO application faster by only applying changes to a GPO instead of the whole GPO. 
        - In either of these examples, you can force all GPOs to be applied completely and immediately with gpupdate/force. 
        - If you want to be really thorough, you can run a gpupdate/force/sync. 
          - The */sync* parameter will make you log off and reboot the computer. 
            - Some policies only run when the computer is first booted or when a user first logs in. 
    - **Replication Failure:** 
      - When changes are made to Active Directory, those changes usually take place on a single domain controller. Those changes then have to be replicated out to other domain controllers. 
        -  If replication fails, then different computers on your network can have different ideas about the state of Directory objects, like group policy objects. 
      - The log on server environment variable will contain the name of the domain controller that the computer used to log on. You can see the contents of the variable with this command in PowerShell: $env: LOGONSERVER 
        - You can also use Command Prompt: %LOGONSERVER% 
        - Knowing which domain controller you're connected to is useful information to have if you suspect a replication issue.
      - If you suspect a Replication Failure:
        - From the Group Policy Management Console, you can check the overall health of the group policy infrastructure. 
          - Select a domain and look at the status tab. 
          - This tab will summarize the Active Directory and assist vault replication status for the domain. It may be showing result from a recent test, so force it to run a new analysis by clicking on "Detect Now." 
          - What we want to see is that all of our domain controllers are listed under domain controllers with replication in sync. If they are, then we can be sure that there are no replication issues that will affect our group policy objects. 

![image](https://github.com/Andyjs789/System-Administration-and-IT-Infrastructure-Services/assets/123623728/b5689843-8480-47af-9aec-3e60a7a39783)  

          - Depending on the size and complexity of your Active Directory infrastructure and the reliability and throughput of the network links between your AD sites, it's possible for replication to take a few minutes to complete. 
          - If replication doesn't complete in a reasonable amount of time, you may need to troubleshoot Active Directory replication.
    - **Trying to figure out why a GPO isn't applying to a computer** 
      - First thing to do is run RSoP report. 
      - You can use the Group Policy Management Console, or you can run a command on a computer directly to generate the report. 
        - gpresult /R 
      - If you want a full report like the one for GPMC 
        - gpresult /H FILENAME.html 
          - This will give me a report that's an HTML web page that I can open in my browser. 
      - With this report in hand, look for some things. 
        - Is the GPO that I want to apply listed? Was it linked to an OU that contains the computer that I'm troubleshooting? Is the GPO that I care about listed under applied GPOs or under denied GPOs? If it was denied, what was denied reason? Did another GPO win for the policy of preference that I'm trying to configure?
      - Each GPO can be configured within a Security Filter.
        - Is the security filter set to something besides authenticated users? If so, then that may mean that you have to be in a specific group in order to read or apply the GPO. 
      - Each GPO can also be configured with a WMI filter. 
        - A WMI filter lets you apply a GPO based in the configuration of the computer. WMI filters are powerful but expensive and easy to misconfigure.
          - This is because they look at Windows Management Instrumentation values to decide if a policy should apply or not. 
            - For example, you could create a GPO that instills a piece of software, but only if a WMI reports that a specific piece of hardware is present. These filters are expensive because they require the Group Policy Engine to perform some query or calculation on every computer that is linked to the policy. 
      
**Outline of troubleshooting steps for GPO settings that are not being applied:**

1. Check the GPO Scope.

2. Check Security Filtering.

3. Check Read and Apply permissions.

4. Check the Group Policy Delegation.

5. Enable/disable User or Computer configurations.

6. Check the GPO Policy Process Order (LSDOU).

7. Ensure target GPO to OU links are enabled.

8. Check if an upstream GPO is set to Enforced.

9. Check if the affected OU is set to Block Inheritance.

10. Check if loopback is enabled

11. Check MI or WMI filters.

12. Ensure your expectations for the GPO setting match its actual purpose.

## Mobile Device Management (MDM)    

You can use MDM profiles to do a whole bunch of things. You can pre-configure device settings to make things easier for your end-users, like automatically installing apps and pre-configuring wireless networks. You can also enforce security settings like turning on encryption of the device's storage and requiring as lock screen. 

**Remote Wipe** 
  - A factory reset that you can trigger from your central MDM, rather than having to do it in person on the device. 

The MDM policies settings are specific to each mobile OS. But those policies can be created and distributed using an enterprise mobility management or EMM system. To enroll a device in mobile device management, you'll sign into the EMM system. That system will then push MDM policies down to the device. A large number of EMM systems can manage MDM policies for Android, iOS, or both. 

# Module 4 Glossary  

- **AAA (authentication, authorization, accounting):** The services that the directory services provide to all the computers within a company or organization

- **Active directory (AD):** The Microsoft alternative to directory services that offers customization and added features for the Windows platform 

- **Active directory users and computers (ADUC):** The client tools that are used for accessing and administering a directory server

- **Advanced group policy management (AGPM):** A set of add-on tools from Microsoft that gives some added provision control abilities in GPMC

- **Bind operation:** The operation which authenticates clients to the directory server

- **Central management:** A central service that provides instructions to all of the different parts of my IT infrastructure

- **Change management process:** The process to notify others in the organization about the changes that you are about to make

- **Computer configuration:** Contained within a Group Policy Object (GPO)

- **Configuration management:** The creation of rules about how things should work in your organization, such as printers, configure software, or mounting network file systems

- **Default domain control policy:** One of the two GPOs that are created when a new Active Directory domain has been made

- **Delegation:** The administrative tasks that you need to perform a lot as a part of your day to day job but you don't need to have broad access to make changes in AD

- **Directory Access Protocol (DAP):** A protocol that is included in the X.500 directory standard from 1988 

- **Directory Information Shadowing Protocol (DISP):** A protocol that is included in the X.500 directory standard from 1988

- **Directory Operational Bindings Management Protocol (DOBMP):** A protocol that is included in the X.500 directory standard from 1988

- **Directory server:** The server that contains a lookup service that provides mapping between network resources and their network addresses

- **Directory services:** A lookup service contained in a network server that provides mapping between network resources and their network addresses

- **Directory System Protocol (DSP):** A protocol that is included in the X.500 directory standard from 1988

- **Distribution group:** A group that is only designed to group accounts and contacts for email communication

- **DNS records:** A DNS request for the SRV records matching the domain that it's been bound to

- **Domain admin:** The administrators of the Active Directory domain

- **Domain computers:** All the computers joined to the domain except domain controllers

- **Domain controllers (DC):** The service that hosts copies of the Active Directory database

- **Domain local:** The tool used used to assign permission to a resource

- **Domain users:** A group that contains every user account in the domain

- **Enterprise admin:** The administrators of the Active Directory domain that has permission to make changes to the domain that affect other domains in a multi-domain forest

- **Enterprise mobility management (EMM):** A system that can create and distribute policies and MDMs

- **Fast logon optimization:** The group policy engine that applies policy settings to a local machine may sacrifice the immediate application of some types of policies in order to make logon faster

- **Flexible single-master operations (FSMO):** The single domain controller that has been tasked with making changes to the AD database that can only be made by one DC at a time

- **Forest:** The hierarchy above a domain that contains multiple domains, allowing accounts to share resources between domains that are in the same forest

- **Functional levels:** The different versions of Active Directory, a functional level that describes the features that it supports

- **Global:** The tool that is used to group accounts into a role

- **Group policy management console (GPMC):** The tools used for creating and viewing a group policy object

- **Group policy objects (GPO):** The ways to manage the configuration of Windows machines, referring to the objects that represent things in your network that you want to be able to reference or manage

- **Group policy settings reference:** A spreadsheet that details the GPO policies and preferences that are available and where to find them

- **Group scope:** The way that group definitions are replicated across domains

- **Import:** Moving a backup of the test example policy to the production example policy

- **Kerberos:** A network authentication protocol that uses tickets to allow entities to prove their identity over potentially insecure channels to provide mutual authentication

- **LDAP data interchange format:** The tool that allows you to authenticate, add, remove users, groups, computers and so on in a directory service

- **LDAP Entry:** A collection of information that's used to describe something

- **LDIF files:** A text file that lists attributes and values that describe something

- **Lightweight Directory Access Protocol (LDAP):** An open industry-standard protocol for accessing and maintaining directory services; the most popular open-source alternative to the DAP

- **Linked:** A GPO that all of the computers or users under a domain, site, or OU will have a policy applied

- **MDM policy:** The profiles that contains settings for the device

- **MDM profile:** The policies that contains settings for the device

- **One-way cryptographic hash:** The method used by AD to store passwords 

- **OpenLDAP (lightweight directory access protocol):** An open source and free directory service

- **Organizational units (OU):** A hierarchical model of objects and containers that can contain objects or more organizational units

- **Parent group:** Groups that are principal groups and contain other groups

- **PHPLDAPadmin:** A tool to manage OpenLDAP

- **Policies:** Settings that are reapplied every few minutes, and aren’t meant to be changed even by the local administrators

- **Precedence:** When computers are processing the Group Policy Objects that apply to them, all of these policies will be applied in a specific order based on a set of precedents rules

- **Read-write replicas:** Domain controllers in the Active Directory network that each have a complete copy of the AD database and are able to make changes to it

- **Remote wipe:** A factory reset that you can trigger from your central MDM rather than having to do it in person on the device

- **Replication:** the store directory data is copied and distributed across a number of physically distributed servers but still appears as one unified data store for querying and administering

- **Replication failure:** A reason that a GPO might fail to apply as expected

- **Reset:** When an SysAdmin restores or resets the password of a user

- **Restart:** A command that will let the machine reboot to complete a domain join

- **Resultant set of policy (RSOP):** The policy that forms when all of the group policies have been grouped together for a specific machine and apply precedence rules to them

- **Role-based access control (RBAC):** The process of changing a persons group that they are a part of when they have changed roles within a company to limit or change their access to resources

- **RSOP report:** The process of troubleshooting group policy and comparing what you expect to be applied to a computer and the resultant set of policy report

- **Security account manager (SAM):** A database in windows that stores user names and password

- **Security filtering:** A tool to make group policies apply more selectively

- **Security group:** One of the two categories that groups in Active Directories can be part of, they can contain user accounts, computer accounts or other security groups

- **Security principal:** Any entity that can be authenticated by the system, such as a user account, a computer account, or a thread or process that runs in the security context of a user or computer account

- **Service discovery:** One of the services that the domain controller provides to the clients

- **Simple authentication and security layer (SASL):** The authentication method that can employ the help of security protocols like TLS, it requires the client and the directory server to authenticate using some method

- **SRV records:** A service record used to define the location of various specific services

- **Systems administrator (sysadmin):** A person who works only in system administration, configuring servers, monitoring the network, provisioning, or setting up new users in computers and taking responsibility of systems

- **Universal:** The tool that is used to group global roles in a forest

- **User configuration:** Contained within a Group Policy Object (GPO)

- **User Groups:** The management of resources on a computer and on a network through organizing user accounts into various groups

- **Windows management instrumentation (WMI):** The container that is used to define powerful targeting rules for your GPO

- **Windows registry:** A hierarchical database of settings that Windows, and Windows applications, use for storing configuration data

- **WMI filter:** A tool to make group policies apply more selectively on the configuration of the computer

- **Work group computer:** A Windows computer that isn't joined to a domain

- **X.500 directory:** The agreed upon directory standard that wa approved in 1988 that includes, DAP, DSP, DISP, DOP, DAP, and LDAP