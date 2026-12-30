# csc4726-final-2312102

#Final Project: Mini Office Server

Name: Abdullah Waseem
Registration Number: 2312102
Section: C
N: 102


## Setup Script
setup.sh script creates 2 groups, 4 users with home folders, and 3 private folders.
A second run only shows "already exists" errors for the groups and users, and nothing changes or gets deleted.
Command: sudo ./setup.sh 102


## Backups
backup.sh script saves the whole /srv/sales102 folder as one compressed file in /srv/backups/, 
named with the team and today's date: sales102_2026-12-30.tar.gz (running it again the same day replaces that file).
Command: sudo ./backup.sh sales102


## Cron jobs
```
30 2 * * * /home/abdullah/csc4726-final-2312102/backup.sh sales102
30 2 * * * /home/abdullah/csc4726-final-2312102/backup.sh hr102
```
Meaning: 30 2 * * * means "run at 2:30 AM every day": minute 30, hour 2, and the three stars mean every day of the month, 
every month, and every day of the week.



## What happens on real server:

On a real server I would not keep the backups on the same disk as the data, because if the disk fails, both are lost. 
I would follow the 3-2-1 rule: 3 copies, on 2 kinds of storage, with 1 copy offsite. 
The server would stay on all the time so the 2:30 am backup is never missed. 
I would also test restoring a file regularly to make sure the backups work.
