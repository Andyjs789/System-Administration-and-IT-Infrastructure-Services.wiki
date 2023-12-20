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


