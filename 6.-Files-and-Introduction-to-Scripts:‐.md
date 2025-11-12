touch .file2 : Create a hidden file.

<img width="774" height="210" alt="image" src="https://github.com/user-attachments/assets/7c2d62fa-c778-48e5-be4b-654c7ee7d8e2" />


vi filename :- Edit the file

<img width="414" height="528" alt="image" src="https://github.com/user-attachments/assets/8a91842e-bc80-41c7-9d89-6f8a7080039d" />


vi file name:- vi edit a file. This command opens the file in read mode. 

After opening this editer press Esc key + i. This opens the editor in insert mode. 

After changing the file press Esc key + :wq.

Esc + :x does the same thing. This saves the file and exits the editor. 


<img width="435" height="460" alt="image" src="https://github.com/user-attachments/assets/51e0c482-c23f-4420-92d8-9e535ad494ee" />


After opening the file take the cursor into any line. Then press Esc + yy. This will copy the whole line. Then take the cursor to where you want to paste the line. Then press Esc + p. This will paste the line. 

<img width="474" height="434" alt="image" src="https://github.com/user-attachments/assets/cccb5e76-67b7-4949-a608-c94dcf9eb610" />



After opening the file take the cursor into any line. Then press Esc + dd. This will delete the whole line. Press Ctrl + u to undo. Ctrl + r is for redo.

 
<img width="414" height="280" alt="image" src="https://github.com/user-attachments/assets/0cf262ac-8bfd-4e95-8c3f-275c58cffc6d" />


Press Esc + O create a new line above the cursor position. Press Esc + o to create a new line below the cursor position. 

<img width="531" height="342" alt="image" src="https://github.com/user-attachments/assets/a860b11a-903c-4425-92e2-e6f76102cb65" />


Shift + Ctrl + c. Take the cursor to a place and select a line. This keys will paste the selected line in place of the cursor. 



Press Esc + :s/word name it will find the word. 

<img width="589" height="526" alt="image" src="https://github.com/user-attachments/assets/1a1a2fdd-16c0-415d-ab85-2143d105fcd5" />


Press Esc + :s/word name/2nd word it will find the first word and replace it with 2nd word. This will only work on the line where the cursor was when pressing Esc. 



<img width="628" height="523" alt="image" src="https://github.com/user-attachments/assets/1fbfa56c-3ce5-433e-a218-9176282013f1" />


<img width="501" height="375" alt="image" src="https://github.com/user-attachments/assets/839cb711-a334-4f11-857f-e9fbf66d54fb" />



Press Esc + :%s/word name/2nd word it will find the first word and replace it with 2nd word. This will work on the whole file. 


<img width="541" height="523" alt="image" src="https://github.com/user-attachments/assets/fd613902-087b-48f8-8b75-7abbc71c5ac8" />



Take the cursor on the 1st line. Then press Esc number of lines yy (No space between them). This will copy multiple  lines starting from the line where the cursor is. 

<img width="564" height="526" alt="image" src="https://github.com/user-attachments/assets/bfd6bfd3-8282-4d2b-b1fe-ebf2c6dfb688" />


<img width="612" height="524" alt="image" src="https://github.com/user-attachments/assets/6ef86b82-53d4-48c3-b6ba-5c704e10767d" />


Similarly you can delete multiple lines. 

Esc + :q! will exit the file without saving the changes made. 

In linux any file can be executed as long as it has the permission to execute. In windown only .exe files can be executed but in linux any files can be executed. 

vi script

Script: 

<img width="889" height="201" alt="image" src="https://github.com/user-attachments/assets/9abe0d66-be59-4e3f-8559-113039586340" />


Existing permissions to check if I can execute it:

<img width="588" height="120" alt="image" src="https://github.com/user-attachments/assets/83076619-2dbf-486a-b7b1-ee2796333f51" />

Changing permission:

<img width="570" height="87" alt="image" src="https://github.com/user-attachments/assets/681e5583-d92b-45ed-b13e-4d23e191dac8" />

Executing it:

./script:- Executes the file.

<img width="744" height="195" alt="image" src="https://github.com/user-attachments/assets/0cfbec4b-3828-4d8a-8720-1ab66676efc2" />


Any command can be written here. After saving it. It will execute the commands in the file. 

echo "Content" :- Display the comtent. 

x = 4
echo "x" // It will display x
echo "$x" // It will display 45
y = pwd
$y // It will show the present working directory



read x :- The command will read the value of x at runtime. 

vi script
Press i

echo "Enter directory name "
read d
echo "Enter file name "
read f
mkdir /home/agnivo/$d/$f
cal 2026 > /home/agnivo/$d/$f
echo "The directory is created : $d"

Esc + :wq

<img width="501" height="269" alt="image" src="https://github.com/user-attachments/assets/9c7af2fe-ebce-4b17-b287-0c94f167e715" />

<img width="430" height="170" alt="image" src="https://github.com/user-attachments/assets/7fa14f98-d779-4ddf-88c8-3e31f8a3f754" />


<img width="664" height="467" alt="image" src="https://github.com/user-attachments/assets/200de08c-1681-4993-935f-e825319a871d" />


./script


echo "Enter 1st number "
read a
echo "Enter 2nd number  "
read b
(( c = a + b ))
echo "$c"

<img width="432" height="267" alt="image" src="https://github.com/user-attachments/assets/05631328-650a-4f32-b9fc-183b4dbb79af" />


<img width="434" height="248" alt="image" src="https://github.com/user-attachments/assets/9883824e-26ed-4d35-88ae-0027c84dc597" />


This scripts can be used on something like when scheduling something like backup. These scripts then will work automatically. 