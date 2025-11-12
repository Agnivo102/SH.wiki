wc -l (file name): Count the number of lines in a file. 

<img width="726" height="399" alt="image" src="https://github.com/user-attachments/assets/a4a1757a-d8c0-4d14-9445-c2726dd4511d" />


wc -w (file name):- Count the number of words in a file. 

<img width="619" height="403" alt="image" src="https://github.com/user-attachments/assets/427965ca-b206-445b-a644-26dcf1eaa6cd" />


wc -c (File name) :- Count the number of characters in a file. 

<img width="615" height="447" alt="image" src="https://github.com/user-attachments/assets/4fa3730f-a0c5-47ae-9887-6a8ac52166a7" />


wc (file name) :- Get all 3 of them together (lines, words, characters)

<img width="649" height="452" alt="image" src="https://github.com/user-attachments/assets/57b22ea6-edc4-4fc8-bf96-232fcd095df4" />


grep (word name) (file name) : Search a word in a file. Display the entire line on which the word is located and highlights the word. 

<img width="629" height="193" alt="image" src="https://github.com/user-attachments/assets/a72cfba2-0b59-4f36-83e9-54133b217a50" />


grep -i (word name) (file name) : Search a word in a file. Display the entire line on which the word is located and highlights the word. This one will ignore the case of the word. Linux is normally case sensitive. So this line option -i (ignore) ignore the case.

<img width="602" height="356" alt="image" src="https://github.com/user-attachments/assets/6998a2a1-5306-4438-ad7a-6149a1a3c9d1" />


grep -v (word name) (file name) : Display the lines on which the searched word is not there.  -v means inverse case. 

<img width="536" height="380" alt="image" src="https://github.com/user-attachments/assets/e11006ff-ee05-42d6-badb-874ad564b56b" />


more (file name) :- Display a file in page format. Has multiple pages. Press Space bar to enter next page. If press enter key it will scroll line by line. 

<img width="675" height="577" alt="image" src="https://github.com/user-attachments/assets/4ef8fa03-8ba7-4d06-bec9-169ab27115ff" />


<img width="732" height="939" alt="image" src="https://github.com/user-attachments/assets/ad9199ef-5439-467a-bff5-bb0cc001ff9c" />


head -10 (File name) :- Display first 10 lines of a file.  

<img width="600" height="321" alt="image" src="https://github.com/user-attachments/assets/6e62c98f-d828-43bd-9582-c8ae9692cf12" />


tail -5 (file name):- Display last 5 lines of a file. 

<img width="610" height="187" alt="image" src="https://github.com/user-attachments/assets/922fee06-dd2b-4432-9e24-acfeab7e3823" />


mkdir one.a two.b three.c:- Create 3 directory in a single command in same location. Can create any number of directories together. 

<img width="629" height="324" alt="image" src="https://github.com/user-attachments/assets/bb008493-a78c-4c14-9958-b68326256352" />


date: Display current date and timestamp. 

<img width="424" height="108" alt="image" src="https://github.com/user-attachments/assets/d6f0e416-763d-412a-8a31-851aaadbcdbb" />


cat (file name1) (file name2) > (file name 3) :- Concatenate both contents of file 1 and 2 and save them into file 3. 

<img width="644" height="770" alt="image" src="https://github.com/user-attachments/assets/4caf7a11-309a-43ac-9093-7d3ede5284f4" />


cat (file name1) > (File name2):- Copy the contents of file 1 into file 2. 


cp (file name/source name/source file path) (directory name/destination name/destination path)/ :- Copy file 1 into the destination directory with the same name as the source file.



cat directory name/file name

cp (file name/source name/source file path) (directory name/destination name/destination path)/(new file name) :- Copy file 1 into the destination directory with the new name. 

<img width="603" height="770" alt="image" src="https://github.com/user-attachments/assets/e609c88c-1887-474d-85b3-919ba22abdde" />



mv (file name/source name/source file path) (directory name/destination name/destination path)/ :- Move file 1 into the destination directory with the same name as the source file.

<img width="690" height="294" alt="image" src="https://github.com/user-attachments/assets/c40bb1a1-64b3-41c5-8c0e-b338b2e166d9" />


mv file1 file2 :- Change the name of file1 into file2

<img width="630" height="286" alt="image" src="https://github.com/user-attachments/assets/955a9f58-8c7b-4685-b4f8-b73a6daeead8" />


cp -r (source directory name) (destination directory name) :- Copy the whole Directory1 into directory 2. 

<img width="635" height="448" alt="image" src="https://github.com/user-attachments/assets/7357a414-e5c0-4062-9188-9a04ae02995e" />


mv (source directory name) (destination directory name) :- Move the whole Directory1 into directory 2. 

ls -Rl (Directory name) :- Display the directory in a tree like view. (R is recursive)

<img width="656" height="593" alt="image" src="https://github.com/user-attachments/assets/1ed28f73-3eff-41cd-a777-b877b3a6c045" />


