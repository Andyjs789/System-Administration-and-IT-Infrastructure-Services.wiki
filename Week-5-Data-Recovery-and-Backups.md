# Planning for Data Recovery    
## What is Data Recovery    

**Data Recovery** 
  - The process of trying to restore data after an unexpected event that results in data loss or corruption. 

When an unexpected event occurs, your main objective is to resume normal operations as soon as possible while minimizing the disruption to business functions. Disaster plans should involve making regular backups of any and all critical data that's necessary for your ongoing business processes. This includes things like customer data, system databases, system conflicts, and financial data. 
A post-mortem is a way for you to document any problems you discovered along the way, and most importantly, the ways you fix them so you can make sure they don't happen again.

## Backing Up Your Data    

The first thing to figure out is what data you need to backup. You should only be backing up data that's absolutely necessary for operations and can't be found in another source. 
  - Email database, Sales databases, Financial spreadsheets, Server configurations, database, etc...
But it's not enough just to think about what your backup storage requirements are right now, your organization may continue to grow and your backup needs should grow with it. Make sure that you account for future growth and choose a solution that's flexible enough to easily accommodate increases in data backups. 

Data can be backed up either locally to systems on-site or the backup data can be set off-site to remote systems. 
  - **Local Storage:** 
    - Advantages:
      - The data is physically very close which makes accessing them a lot quicker. 
      - You won't need as much outbound bandwidth since you aren't sending the data out of your internal network. 
    - Disadvantages: 
      - Data Loss due to damage at location. 
     
Losing everything due to physical damages is why off-site backups are strongly recommended. This involves making backups of critical data than sending the backup data off-site to remote systems in a different physical location. 
  - **Off-Site Storage:**
    - Advantages: 
      - Data is safer in multiple locations
    - Disadvantages: 
      - Needs security and encryption because the data is being transmitted outside of the network. 
      - Needs large amounts of bandwidth depending on how much data you're sending off-site and how fast the internet connection is. 

## Backup Solutions    

How to decide on a DIY backup system or one of many cloud providers?

**On-site:** 
  - As simple as buying a commercial NAS device. 
  - Loading it with a lot of hard drives and sending data over the network. 
This may not be the best long term solution, there are a lot more questions to ask for a DIY. 
  - How do you grow the disk capacity when you need more storage space?
  - How do you handle the failed hard disk? 
    - This will fail, it will be in time. 
  - How long do you need to hang onto backups for? 
    - This answer will impact your long-term storage needs and overall cost to maintain a backup system. 
      - One approach which balances cost with convenience is to archive older data using a slower but cheaper storage mechanism. 
        - **Data Type** 
          - Used in long term archival purposes. 
          - These are a lot like audio cassette tapes, since they use pools of magnetic tape run through machines that allow data to be written to and read back from the tape.
          - Tape storage is cheap, but isn't as easy or quick to access as data stored on hard drive or solid state drives. 

**Command Utility**     
  - rsync
    - Rsync isn't explicitly a backup tool, but it's very commonly used as one.
    - It's a file transfer utility that's designed to efficiently transfer and synchronize files between locations or computers. Rsync supports compression and can use SSH to securely transfer data over a network. 
      - Using SSH, it can also synchronize files between remote machines, making it super useful for simple automated backups. 
      - Apples model is **Time Machine**
        -  It operates using an incremental backup model. Time machines supports restoring an entire system from backup or individual files. It even allows restoring older versions of backup files.
      - Microsoft model is **Backup and restore** 
        - This has two modes of operation, is a file-based version where files are backed up to a zip archive or there's the system image where the entire disk saved block-by-block to a file.
          - File-based backup support either complete backups or incremental ones.
          - System image backup support differential mode, only backing up blocks on the disk that have changed since the last backup.

## Testing Backups    

It isn't sufficient to just set up regular backups. That's only half of the equation. The other half is a recovery process, and that process needs to be tested regularly.
  - **Restoration Procedures** 
    -  Should be documented and accessible so that anyone with the right access can restore operations when needed.
  - **Disaster Recovery Testing** 
    - Regularly testing and documenting the results to make sure it works now and in the future. 
    - Tests once a year or so. 

## Types of Backups    

Ways to Perform Regular Backups: 
  - **Full Backup** 
    - Making a copy of the data to be fully backed up. 
    - The full unmodified content of all files to be backed up is included in this backup mechanism whether the data was modified or not.
      - In the case of data that doesn't change very often like operating system configuration files, this approach can be inefficient. You're backing up multiple copies of data that isn't changing which way space and uses bandwidth unnecessarily. 
  - **Differential Backup**  
    - The advantage is that you aren't storing backups of duplicated unchanging data. Only the files that changed are backed up, saving us some storage space and time to form the backup. 

> In both cases, you wouldn't want to ignore either or. Over time, you will track and store a lot of copies of files that change a lot, which will also take up more disk space over time. 
> - To avoid this, is a good practice to perform *infrequent full backups* while also doing more *frequent differential backups.* 
  
  - **Regular Incremental Backups** 
    - While the *differential backup* backs files that have been changed or created, an incremental backup is when only the data that's changed in files is backed up.

But because this approach only source differences in the files that have changed since the last incremental backup, it's possible that all incremental backups are needed to fully reconstruct the files. If one of these incremental backups is missing or corrupt, it might not be possible to recover data any more recently than the last full backup.
Another drawback is that recovery might be more time consuming. This is because the most recent version of backed up data has to be recreated by integrating the last full backup with each incremental backup that follows. The super large files that are changing frequently, this could require a lot of time to process.

  - **File Compression** 
    - This is a mechanism of storing the same data while requiring less space by using complex algorithms. 
      - Not all data types lend themselves to being compressed. This means that space savings from compression will depend on what you're backing up. 
      - To recover data from a backup, it needs to be *decompressed* first. Depending on the size of your backups, this could take a lot of time and this space to expand. You can use a commercial NAS device or configure a fast server with a large amount of disk space. 

What happens if everything stored in one disk failed to restore? 
  - **Redundant Array of Independent Disks (RAID)** 
    - A method of taking multiple physical disks and combining them into one large virtual disk. 
    - Depending on the characteristics desired from the array, various RAID levels prioritize features like performance, capacity, or reliability.
    - RAID arrays are a great inexpensive way of creating a lot of data capacity while minimizing risk of data loss in the event of disk failure.
    > - RAID isn't a backup solution. It's a data storage solution that has some hardware failure redundancy available in some of the RAID levels. But storing data on a RAID array doesn't protect against accidentally deleting files or malware corrupting your data. 

## User Backups    

While it's important to have a backup solution for infrastructure and critical systems, you also have to think about your users and their valuable files.  There are likely to be lots of more client devices to back up compared to infrastructure ones. 

One solution to user backup is to use a cloud service designed for sinking and backing up files across platforms, and devices. 
  - Examples of these are: Dropbox, Apple, iCloud and Google Drive 

# Disaster Recovery Plans  
## What's a Disaster Recovery Plan?    

**Disaster Recovery Plan** 
  - A disaster recovery plan is a collection of documented procedures and plans on how to react and handle an emergency or disaster scenario from the operational perspective. 
    - The goal of the disaster recovery plan is to minimize disruption to business and IT operations by keeping downtime of systems to a minimum and preventing significant data loss. 
    - Disaster recovery plan will actually cover preventive measures and detection measures on top of the post-disaster recovery approach. 
      - **Preventive Measures** 
        - Cover any procedures or systems in place that will proactively minimize the impact of a disaster. 
          - This includes things like regular backups and redundant systems. 
        - Anything that's done before an actual disaster that's able to reduce the overall downtime of the event is considered preventative.
        - > For example, a standard for critical and network infrastructure or service to have redundant power supplies. They're often fed from different power sources like battery backup. This is designed to minimize the downtime that would be caused by one power supply failing or a power outage.  

      - **Detection Measures** 
        - Meant to alert you and your team that a disaster has occurred that can impact operation.
        - Different types of Sensors
          - Environmental 
          - Flood
          - Temp and Humidity 
          - Smoke 

      - **Corrective or Recovery Measures** 
        - Enacted after a disaster has occurred.
          - These measures involve steps like restoring lost data from backups or rebuilding and re-configuring systems that were damaged. 

> When one system in a redundant pair suffers a failure, it's called a single point of failure. This is because it only takes one failure now to completely take the system down. That's not a scenario you want to be in.

## Designing a Disaster Recovery Plan    

**Designing a Disaster Recovery Plan**

  - **Risk Assessment** 
    - Allows you to prioritize certain aspects of the organization that are more at risk fi there's an unforeseen event. 
  - **Determine Backup and Recovery Systems** 
    - Ideally, you should have regular automated backups to backup systems located both on site and off site. It's also critical that you have data recovery procedures clearly documented and kept up to date. 
  - **Determine Detection and Alert Measures** 
    - Make sure you have a comprehensive system in place that can quickly detect and alert you to service outages or abnormal environmental conditions.
  - **Test these Systems** 
    - Simulate the conditions of your monitoring systems are designed to catch, make sure the detection thresholds actually fire the alerts like they're supposed to.
  - **Determine Recovery Measures** 
    - This includes steps like restoring a corrupted database from a backup or rebuilding and reconfiguring a server. 

**Preventative Measures** 

Redundancies shouldn't be limited only to systems, anything critical to operations should be made redundant whenever possible.
  - This includes power delivery or supply, communication systems, data links and hardware. 
  - If it's something critical to permit operations, it should probably have a redundant spare just in case. 

**Operational documentation:**
  - Make sure that every important operational procedure is documented and accessible.
    - This includes things like setting up and configuring critical systems in infrastructure. Any steps or specific configuration details that are needed to restore 100% functionality to core systems and services should be documented in detail. 

Monitor the conditions that indicate that a problem is likely to occur.
  - Monitor conditions of service and infrastructure equipment: 
    - Temperature, CPU load and network load. 
      - For a service monitoring for error rates and requests per second will give you insight into the performance of the system.

# Post-Mortems    
## What's A Post-Mortem?    

We create a post-mortem after an incident, an outage, or some event when something goes wrong, or at the end of a project to analyze how it went. 
  - The purpose of a post-mortem is to learn something from an event or project, not to punish anyone or highlight mistakes. 
  - Sharing post-mortems with other teams at an organization helps encourage a culture of learning from mistakes. 
    - You might trigger a thought of some other team member that might have a similar issue
    - You might find an area to improve that may include teams that weren't included in the incident. 

## Writing a Post-Mortem    

Starts with a brief paragraph of:
  - What the incident was
  - How long it lasted 
  - What the impact was
  - How it was fixed 
> Be mindful of time zones when including time. 

Then you have a timeline of key event: 
  - Everything that happened within the event
    - When it started
    - When people involved were notified or realized what was going on. 
    - Every action taken in an attempt to resolve the situation should also be identified. 

Next a very detailed report of the root cause. 
  - This could be because a configuration change was pushed live without proper testing
    - If the cause stemmed from a lack of testing, this might indicate areas for improvement in task verification.
  - A command has a typo 
    - If it was from a typo command, this may reveal the need to automate a manual process. 

A more detailed explanation of the resolution and recovery efforts should be documented next. This is similar to the timeline covered earlier and should include the dates, times, and time zones. 
  - It should go into more detail about what steps were taken to recover, the rational, and the reasoning behind those actions, and what the outcome of each step was. 
    - Including the rationale gives those reading the report more context on how the event played out. 

Close out the report with a list of specific actions that should be taken to avoid the same scenario from happening again. 
  - While it's outside the scope of a postmortem report to come up with solutions to these gaps, there should be listed areas for improvement.

One thing that often gets overlooked in post-mortem is what went well, but this is just as important as analyzing what went wrong. 
  - It's good to highlight what went well, such as fail-safe or fail-over systems that worked as designed and prevented a much larger incident.  
    - For some folks, like those in finance, this is good news. It justifies any cost associated with these systems by clearly demonstrating a tangible benefit.
    -  This is important for any preventative system since they are frequently viewed as unnecessary costs by those that may not fully understand their benefit. 

# Module 5 Glossary    

- **Backup and restore:** A Microsoft offer and first party solution that has modes of operation, as a file based version where files are backed up to a zip archive

- **Data recovery:** Is the process of trying to restore data after an unexpected event that results in data loss or corruption

- **Data tapes:** The standard medium for archival backup data storage

- **Detection measure:** The measures to alert you and your team that a disaster has occurred that can impact operations

- **Differential backup:** A backup of files that are changed, or has been created since the last full backup

- **Disaster recovery plan:** A collection of documented procedures and plans on how to react and handle an emergency or disaster scenario, from the operational perspective 

- **Disaster recovery testing:** A regular exercise that happens once a year or so, that has different teams, including IT support specialists, going through simulations of disaster events

- **File compression:** The files and folder structures are copied and put into an archive

- **Full backup:** The full unmodified contents of all files to be backed up is are included in this backup mechanism whether the data was modified or not

- **NAS device:** A network attached storage device that has hard drives to automatically create backups and store data

- **Preventative measures:** Any procedures or systems in place that will proactively minimize the impact of a disaster

- **Post mortem:** A way for you to document any problems you discovered along the when recovering data, and the ways you fixed them so you can make sure they don't happen again

- **RAID (redundant array of independent disks):** A method of taking multiple physical disks and combining them into one large virtual disk

- **Restoration procedures:** A recovery process and process needs to be tested regularly that is documented and accessible so that anyone with the right access can restore operation when needed

- **Risk assessment:** Allows you to prioritize certain aspects of the organization that are more at risk if there’s an unforeseen event

- **Single point of failure:** When one part of a system fails and causes the whole system to stop working