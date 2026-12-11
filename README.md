# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="512" height="122" alt="Screenshot 2026-12-03 114116" src="https://github.com/user-attachments/assets/01c6350a-0e0b-4494-a1af-1414099a659e" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="561" height="75" alt="Screenshot 2026-12-03 114126" src="https://github.com/user-attachments/assets/e297a464-3efe-4ee9-a412-4f971a276dd0" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="533" height="91" alt="Screenshot 2026-12-03 114134" src="https://github.com/user-attachments/assets/8fda0f53-7e93-419d-8cbd-f349fa9c6e20" />

Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="362" height="72" alt="Screenshot 2026-12-03 114159" src="https://github.com/user-attachments/assets/6d941761-c861-4c5a-8bc9-c615ab2f5815" />

Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="472" height="171" alt="Screenshot 2026-12-03 114208" src="https://github.com/user-attachments/assets/940fa120-cfbd-4851-b0e7-e75fd7b42809" />

List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="586" height="722" alt="Screenshot 2026-12-03 114255" src="https://github.com/user-attachments/assets/6ecade44-9fdd-4fdb-bfbb-33005bbba9e7" />

List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="876" height="121" alt="Screenshot 2026-12-03 114319" src="https://github.com/user-attachments/assets/727e0605-513f-400e-a105-c5e1930d1cce" />

Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="558" height="720" alt="Screenshot 2026-12-03 114333" src="https://github.com/user-attachments/assets/0dff84a7-57cd-4a26-85b1-3880a3dc10c4" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
~~~
@echo off
:menu
cls
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option (1-3): 

if "%choice%"=="1" goto hello
if "%choice%"=="2" goto create
if "%choice%"=="3" goto exit
echo Invalid choice.
pause
goto menu

:hello
echo Hello, World!
pause
goto menu

:create
echo This is a new file > newfile.txt
echo File newfile.txt created.
pause
goto menu

:exit
echo Goodbye!
pause
exit
~~~


## OUTPUT



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT



<img width="393" height="147" alt="Screenshot 2026-12-03 114412" src="https://github.com/user-attachments/assets/29a37b74-ec11-4c6e-b343-6d6faeb3443b" />

Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="467" height="197" alt="Screenshot 2026-12-03 114510" src="https://github.com/user-attachments/assets/6b73af96-1aeb-42fa-82df-4157fb6541cd" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.


# RESULT:
The commands/batch files are executed successfully.
