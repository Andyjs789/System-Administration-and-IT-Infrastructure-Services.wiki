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