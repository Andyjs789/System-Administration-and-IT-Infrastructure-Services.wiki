# System Administration Tasks  
## Organization Policies    

Should users be allowed to install software? 
  - Probably not, you could run the risk of having a user accidentally install malicious software. 
Should users have complex passwords with certain requirements? 
  - It's definitely a good rule of thumb to create a complex password that has symbols, random numbers and letters.
Should users be able to view non-work related websites like Facebook? 
  - That's a personal call, some organizations prefer that their employees only use their work computer and network strictly for business. But many allow other users, so their employee can promote their business or goods on social media platforms, stay up to date on current events and so on. 

## User and Hardware Provisioning    

Sysadmins have to be able to create new users, and give them access to their company's resources. 
  - They also make sure that they are removed when they leave the company. 
Sysadmin also have to ensure that the hardware their provisioning or setting up for users, is standardized in some way. 
Not only do sysadmins have to standardize settings on a machine, they have to figure out the hardware life cycle of a machine.
  - This is normally thought in the literal sense. 
    - When was it built? 
    - When was it first used?
    - Did the organization buy it brand new or was it used? 
    - How many users have used it in the current organization and who maintained it before? 
  - There are 4 main stages of hardware lifecycle. 
    - Procurement
      - The stage where hardware is purchased or we use for an employee.
    - Deployment
      - Where hardware is set up so that the employee can do their job. 
    - Maintenance 
      - Where software is up0dated and hardware issues are fixed. 
    - Retirement
      - The final stage where hardware becomes unusable or no longer needed. 

## Routine Maintenance    

When you have to do this for a fleet of machines, you don't want to immediately install updates as they come in. There'll be way too time consuming. Instead, to effectively update and manage hardware, you do something called batch update. 
  - **Batch Update** 
    - Once every month or so, you update all your servers with the latest security patches. 
      - Make sure to find time to take their services offline when it's convenient for them. 

## Vendors    

The standard vendor lifecycle can be categorized into three contract phases and eight management steps:
  - Phase one - **Pre-contract:** 
    - Starts with an organization identifying the need to outsource a process or project to services vendor. 
    - **Vendor Identification and engagement:** 
      - If the organization finds the vendors they like and that suits what they are looking for, they will proceed with the engagement process. They go through the process of "requests for proposals (RFPs)," "Invitation to bid (ITB)" or other proposal documents. 
    - **Vendor qualification and risk mitigation:** 
      - In this stage, the organization and/or procurement officers request additional information from the vendor to help exclude vendors that might pose a risk to the organization. 
    - **Vendor evaluation and selection:**  
      - The organization’s vendor selection team analyzes the vendor information to determine each vendor’s health and stability as a business, as well as their ability to deliver on the organization's request. Some of the data points used in this evaluation: 
        - History: 
          - Does the vendor have a clean business record?
        - Ratings and quality: 
          - What are other customers saying about the vendor online and through services like the Better Business Bureau?
        - Expertise:
          - Does the vendor have the experience, skills, talent, and/or expertise to deliver on needed services?
        - Cost:
          - Will the vendor’s proposal fit into the organization’s budget?
        - Offer compliance:
          - Does the vendor’s proposal fulfill all of the requirements of the organization’s request?
        - Responsiveness and customer service:
          - How long does it take the vendor to respond to the organization’s requests? What is the vendor’s approach to offering timely customer service? 
  - Phase two - **Contract delivery**
    - Performance management monitoring: 
      - Organizations often assign a project manager to monitor the performance criteria, milestones, due dates, and deliverables defined in the SoW and contract. It is vital to vendor and project management to ensure the vendor is meeting the contracted expectations on time and on budget. 
    - Risk Management: 
      - Supply chain risk management:
        - If the vendor’s product or service depends on a supply chain, contingency plans need to be in place to prevent negative impacts to the project if a disruption to the supply chain occurs.
      - Product upgrade limitations and other risks:
        -  Organizations must monitor risks related to updating, maintaining, and upgrading the vendor’s deliverables. Especially important is the availability and capability of the vendor to provide these periodic updates or upgrades. 
    - Vendor Relationship Management: 
      - Organizations can support their relationships with vendors by having frequent check-ins with good communication, building and maintaining healthy partnerships, and have a common interest in the work benefiting both parties. 
  - Phase three - **Post-Contract** 
    - Vendor Offboarding: 
      - The organization’s project manager and/or a procurement officer are often assigned to facilitate the vendor offboarding. In this phase, the organization performs an analysis to ensure the vendor has met all contractual obligations.
        - Warranties:
          - The organization should keep detailed records of any vendor or third-party warranties provided for the deliverables from the vendor engagement. All stakeholders should be made aware of the inclusions, exclusions, and expiration dates of the warranties.
        - Post-contract support: 
          - The organization should keep detailed records of any services, like technical support, supplied in the post-contract phase. The organization’s contract with the vendor should have a clearly defined maintenance clause or a statement that post-contract support is not included. 
# Applying Changes  
## Recording My Actions  

When you are going to make changes in a machine, it’s very important to have a clear plan of what you are going to do and to store the actions that you actually took.

A common practice for system administrators that work with bug queues or ticketing systems is to include the commands executed and the output obtained in the corresponding bug or ticket. This is recommended if the commands that need to be executed are few and straightforward.

- **script**

 - In the case of script, you can call it like this:

   - script session.log

This will write the contents of your session to the session.log file. When you want to stop recording, you can write exit or press Ctrl-D.  The generated file will be in ANSI format which includes the colors that were displayed on screen.  In order to read them, you can use commands like 
[ansi2txt](http://manpages.ubuntu.com/manpages/bionic/man1/ansi2txt.1.html)
 or 
[ansi2html](http://manpages.ubuntu.com/manpages/bionic/man1/ansi2html.1.html)
 to convert it to plain text or HTML respectively.

- **Start-Transcript**
 - In the case of Start-Transcript, you can call it like this:

   - Start-Transcript -Path C:\Transcript.txt

This will write the contents of the session to C:\Transcript.txt. When you want to stop recording you need to call Stop-Transcript. The file created is a plain text file where the commands executed and their outputs are stored.

- **Recording Graphical Sessions** 

  - Performing system administration actions through a Graphical user interface is less common (as it’s harder to automate and to perform remotely), but it’s still something that may happen sometimes.

If you are going to be performing an action that needs to be done graphically and you can document what you are doing, you can use a specialized tool like 
[recordMyDesktop](http://recordmydesktop.sourceforge.net/about.php)
 for Linux, or general video tools like 
[OBS](https://obsproject.com/)
 or 
[VLC](https://www.videolan.org/vlc/index.html)

## Never Test in Production    

- **Production** 
  - The parts of the infrastructure where a certain service executed and served to its users. 
    - If you host a website, the service that deliver the website content to the users are the production service. 

Let's say you need to make some changes: 
  - It could be adding a new service, changing the configuration of an existing service, updating the operating system, or maybe shutting down the service as running. How do you go about doing that? The key to safely making these changes is to always run them through a test environment first. 
    - **Test Environment** 
      - A virtual machine running the same configuration as a production environment, but isn't actually serving any users of the service.  

If you're in charge of an important service that you need to keep running during a configuration change, we recommend that you have a secondary or a stand-by machine. 
  - **Secondary or Stand-by Machine** 
    - This machine will be exactly the same as a production machine, but won't receive any traffic from actual users until you enable it to do so. 
    - Once you've tested your changes in the test environment and are ready to deploy them to production, first, apply the changes to the secondary machine. Once the changes have been applied, make the stand-by machine and primary machine, and then apply the changes to the other machine. 

- **Canaries** 
  - This is when testing a new software version or a new feature with real users in a live (production) environment. It is done by pushing some code changes live to a small group of end users who are usually unaware that they are receiving new code.
