1. Run a command to display your current working directory path.
2. Move to /etc and verify your location.
3. Change your directory from /etc to /usr/bin and confirm using pwd.
4. Move one level up from your current directory.
5. Return to your home directory from anywhere in the filesystem using a single
command.
6. List all files and directories (including hidden ones) in your home directory.
7. Display files in long format, showing file permissions, size, and date.
8. List all files in /var/log sorted by modification time, with the newest first.
9. Create a directory named backup_files inside home directory
10. Create a nested directory structure home directory/projects/java/src in a single
command.
11. Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory.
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

