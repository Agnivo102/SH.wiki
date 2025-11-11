1. Run a command to display your current working directory path.

<img width="604" height="195" alt="image" src="https://github.com/user-attachments/assets/19e61d72-3292-4daf-93f1-e018aa8b524c" />


2. Move to /etc and verify your location.

<img width="422" height="252" alt="image" src="https://github.com/user-attachments/assets/a3e6dcb1-5d6c-4768-8fc3-0fb81dab4227" />


3. Change your directory from /etc to /usr/bin and confirm using pwd.

<img width="361" height="140" alt="image" src="https://github.com/user-attachments/assets/5e3a6a1e-da2c-47f6-9da4-777a6ebed76c" />


4. Move one level up from your current directory.

<img width="323" height="107" alt="image" src="https://github.com/user-attachments/assets/b30081dc-cf14-4c4b-8dde-dbee8b1ce108" />


5. Return to your home directory from anywhere in the filesystem using a single command.

<img width="309" height="83" alt="image" src="https://github.com/user-attachments/assets/2ebac7ab-dbd2-4a25-8a92-fa9defade921" />


6. List all files and directories (including hidden ones) in your home directory.

<img width="737" height="622" alt="image" src="https://github.com/user-attachments/assets/0bc9579f-dc55-420e-8120-368b8da2c21b" />


7. Display files in long format, showing file permissions, size, and date.

<img width="737" height="622" alt="image" src="https://github.com/user-attachments/assets/039cac0e-be39-42c1-917b-d865cf695a7f" />


8. List all files in /var/log sorted by modification time, with the newest first.

<img width="840" height="1026" alt="image" src="https://github.com/user-attachments/assets/f319fc31-f6f0-4340-975c-6e7d33407518" />



9. Create a directory named backup_files inside home directory

<img width="413" height="100" alt="image" src="https://github.com/user-attachments/assets/2d3405bd-b5d9-4401-ab59-ac56cc9ae757" />


10. Create a nested directory structure home directory/projects/java/src in a single command.


<img width="596" height="111" alt="image" src="https://github.com/user-attachments/assets/a67564f3-225a-49ec-98b0-59c614683483" />


11. Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory.

<img width="401" height="161" alt="image" src="https://github.com/user-attachments/assets/a40d5501-9507-40d2-bf99-0ae46abd8f5d" />


12. Update the modification timestamp of log1.txt without changing its contents.
13. Display the content of the file /etc/oratab on the terminal.
14. Combine the content of part1.txt and part2.txt into a new file named final.txt.
15. Count the number of lines, words, and characters in a file named /var/log
16. Display only the number of lines in /etc/services.
17. Find all lines containing the word “error” inside /var/log.
18. Search recursively for the keyword “error” inside /var/log.
19. Count how many times the word “failed” appears in auth.log.
20. Copy a file named part1.txt from home location to /backup /.
21. Copy an entire directory /scripts (including its contents) to /backup/scripts/.
22. Rename the file part1.txt to data_old.txt.
23. Move all .txt files from home directory tohome directory/backup.
24. Display the full calendar for the year 2026.
25. Show the calendar for the current month along with the previous and next month.

1. pwd
2. cd /etc
pwd

3. cd
cd usr/bin
pwd

4. cd..

5. cd

6. ls -al

7. ls -l

8. ls -tl /var/log/

9. mkdir backup_files

10. mkdir -p directory/projects/java/src

11. touch log1.txt
touch log2.txt
touch log3.txt

12. 

13. cat /etc/oratab

14. cat part1.txt part2.txt > final.txt

15. wc /var/log

16. wc -l /var/log

17. grep error /var/log

18. grep -R error /var/log

19. grep failed auth.log | wc -l

20. cp part1.txt /backup/

21. cp -r 1st_directory /backup/scripts/

22. mv part1.txt data_old.txt

23. ls -l | grep txt | mv directory/backup

24. cal 2026

25. cal 10 11 12 2025

