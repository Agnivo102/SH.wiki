df -h :- Shows the partition. 

<img width="890" height="673" alt="image" src="https://github.com/user-attachments/assets/b2c72d74-1801-4977-b4ab-c1f4ac763072" />


Partition means like in windows there is partition of drives like c drive, d drive. In linux drives called mount point. 

du -sh /home/oracle:- Gives the size of oracle directory.

<img width="491" height="452" alt="image" src="https://github.com/user-attachments/assets/4729b668-5326-4596-a698-78fb06a483b5" />


du -sh /home/oracle/*:- Gives the size of all the directories oracle directory.

<img width="491" height="452" alt="image" src="https://github.com/user-attachments/assets/4a389245-1382-4513-b3c5-abb1a70171b0" />


top : Like task manager in windows. 
user, system, ni all of these are cpu usages. 

<img width="939" height="1029" alt="image" src="https://github.com/user-attachments/assets/eb7a4d83-fd48-4e3c-92f2-2c166f2e6947" />

Press q to stop the command.

10:35:12 → Current time

up 2 days, 3:11 → System running for 2 days and 3 hours

2 users → Two people logged in

load average: 0.15, 0.20, 0.25

These three numbers show how “busy” your CPU has been in the last

1 minute

5 minutes

15 minutes

Lower number = system is relaxed

Higher number = system is busy

2️⃣ Second Line – Tasks (Processes)

Example:

Tasks:  189 total,   1 running, 188 sleeping,   0 stopped,   0 zombie


Meaning:

189 total → Total programs/processes running

1 running → Actively using CPU

188 sleeping → Waiting, not doing anything now

0 stopped → Manually stopped

0 zombie → Dead process that didn't clean up (should be 0)

3️⃣ Third Line – CPU Usage

Example:

%Cpu(s):  2.5 us,  1.0 sy,  0.0 ni, 96.0 id,  0.3 wa,  0.0 hi, 0.1 si, 0.0 st


Meaning:
Shows what the CPU is doing.

us → User processes (normal programs)

sy → System processes (kernel work)

ni → Nice value processes

id → Idle (free CPU time)

wa → Waiting for disk

hi → Hardware interrupts

si → Software interrupts

st → Stolen time (in VMs)

Most important:

id is high → CPU is mostly free

us + sy high → CPU is busy

4️⃣ Fourth Line – Memory (RAM)

Example:

MiB Mem :  7858.4 total,  2500.2 free,  3300.1 used,  2058.1 buff/cache


Meaning:

total → Total RAM

free → Unused RAM

used → Used by programs

buff/cache → Used for caching (Linux uses free RAM to make things faster)

5️⃣ Fifth Line – Swap Memory

Example:

MiB Swap:  2048.0 total,  2048.0 free,    0.0 used


Meaning:

Swap is like "extra RAM" on disk

If swap used becomes high → Your system is low on memory

✅ 2. PROCESS LIST (Bottom Part of the Screen)

Each row represents one process.

Example table:

  PID  USER      PR  NI    VIRT    RES    SHR  S  %CPU  %MEM  TIME+   COMMAND


Let's explain each:

PID

Process ID (unique number for each process)

USER

Which user started the process

PR

Priority of the process

NI

Nice value (affects priority)

VIRT

Virtual memory used (total memory the process can use)

RES

Resident memory (actual RAM being used now)

SHR

Shared memory (shared with other processes)

S

Process state:

R → Running

S → Sleeping

D → Waiting for disk

Z → Zombie

T → Stopped

%CPU

How much CPU this process is using

%MEM

How much RAM this process is using

TIME+

Total CPU time used by this process since it started

COMMAND

Name of the program or command

🎯 Summary (Very Short Versions)
Top Part = System info

Time, uptime

How many tasks

CPU usage

RAM usage

Swap usage

Bottom Part = Each running process

PID, user, CPU%, memory%, command name, etc.

swap memory is the memory of the hard drive which can be used as ram. 

sudo chown user name:group name file name:- Change the owner of any file. U ser has to have the root permission to do it. 

<img width="728" height="272" alt="image" src="https://github.com/user-attachments/assets/e735d227-42d9-4f1e-897f-b21e09590737" />

If you don't have permission it will show this. 

su user name : In inux everyone can login as another user if they know the password.



diff file1 file2 : - Find out the difference between 2 files.


<img width="806" height="280" alt="image" src="https://github.com/user-attachments/assets/653ae2ad-2d28-4444-b5c6-8704ed30794d" />

