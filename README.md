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
<img width="826" height="111" alt="Screenshot 2026-08-21 082228" src="https://github.com/user-attachments/assets/e308ab78-44d2-4c49-bba1-6d1f2ed8833e" />

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="897" height="113" alt="Screenshot 2026-08-21 083127" src="https://github.com/user-attachments/assets/0883d088-c2be-42ff-994a-47fb75790cbf" />

## COMMAND AND OUTPUT


Create the file Rose.txt
<img width="801" height="41" alt="Screenshot 2026-08-21 084041" src="https://github.com/user-attachments/assets/d0504d33-e601-4e26-aab7-e04e555a2b05" />

## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection
<img width="704" height="39" alt="Screenshot 2026-08-21 084237" src="https://github.com/user-attachments/assets/fbb26b83-3193-4f66-9e00-4442b4835059" />

## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt
<img width="964" height="69" alt="Screenshot 2026-08-21 084840" src="https://github.com/user-attachments/assets/82922427-edd4-4d72-9747-dc246be7d9e2" />

## COMMAND AND OUTPUT

Remove the file hello1.txt
<img width="803" height="55" alt="Screenshot 2026-08-21 085128" src="https://github.com/user-attachments/assets/205acfdc-0e8e-4f06-a824-5e22dac16f5a" />

## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory
<img width="818" height="148" alt="Screenshot 2026-08-21 085356" src="https://github.com/user-attachments/assets/90138579-625d-4091-a198-e7df6041532d" />

## COMMAND AND OUTPUT

List out all the associated file extensions 
<img width="818" height="148" alt="Screenshot 2026-08-21 085356" src="https://github.com/user-attachments/assets/d57e85f4-314d-4308-90e9-75f18871e5ec" />

## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt
<img width="1117" height="1409" alt="ChatGPT Image Aug 21, 2026, 08_57_12 AM" src="https://github.com/user-attachments/assets/947573bc-0a70-49ac-b972-2194adcc26ea" />

## COMMAND AND OUTPUT
<img width="702" height="101" alt="Screenshot 2026-08-21 090038" src="https://github.com/user-attachments/assets/b9e14235-e7ac-4649-8db7-387c10ea0b62" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

## PROGRAM
```
@echo off
set name=John
echo Hello, %name%
pause
```

## OUTPUT
<img width="839" height="35" alt="Screenshot 2026-08-21 090136" src="https://github.com/user-attachments/assets/70a9f155-41fa-482d-92e5-526e44424d48" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

## PROGRAM
```
@echo off

:START

set /p num=Enter a number: 

set /a rem=%num% %% 2

if %rem%==0 (
    echo The number is Even
) else (
    echo The number is Odd
)

set /p choice=Do you want to continue (Y/N)? 

if /I "%choice%"=="Y" goto START
if /I "%choice%"=="N" goto END

echo Invalid Input
goto START

:END
echo Thank You
pause
```

## OUTPUT

<img width="786" height="115" alt="Screenshot 2026-08-21 090323" src="https://github.com/user-attachments/assets/1de9cab3-9966-46b6-9c4b-5f84f29f11da" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.

## PROGRAM
```
@echo off

for /L %%i in (1,1,5) do (
    echo Number: %%i
)

pause
```


## OUTPUT


<img width="778" height="86" alt="Screenshot 2026-08-21 090425" src="https://github.com/user-attachments/assets/3acdc0bc-2265-4708-88e2-7255a77eab24" />


Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## PROGRAM 
```
@echo off

if exist sample.txt (
    echo sample.txt exists
) else (
    echo sample.txt does not exist
)

pause
```
## OUTPUT

<img width="831" height="33" alt="Screenshot 2026-08-21 090459" src="https://github.com/user-attachments/assets/0ed3624d-1a45-493e-b132-bf67f504f043" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.

## PROGRAM
```
@echo off

:MENU
echo ====================
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
echo ====================

set /p choice=Enter your choice: 

if %choice%==1 goto HELLO
if %choice%==2 goto CREATE
if %choice%==3 goto EXIT

echo Invalid Choice
goto MENU

:HELLO
echo Hello, World!
pause
goto MENU

:CREATE
echo This is a new file > newfile.txt
echo File Created
pause
goto MENU

:EXIT
echo Goodbye
pause
exit
```
## OUTPUT

<img width="833" height="118" alt="Screenshot 2026-08-21 090539" src="https://github.com/user-attachments/assets/d3585de6-07ca-4806-9cf1-cf5070495110" />


# RESULT:
The commands/batch files are executed successfully.

