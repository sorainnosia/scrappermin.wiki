To use ScrapperMin, you need to
1. Determine your OS type and architecture and use the correct executable file, for example if you are using Windows, use ScrapperMin.exe. If you use Linux x64 machine, use ScrapperMinLinux64
2. You need to have the scripts to execute, and all the scripts are put inside the folder name Scripts (with capital S) and this folder is at the same directory level of your executable (ScrapperMin.exe). All the scripts are in txt format and written by someone who can write script for ScrapperMin knowing its syntaxes, and standard library
3. Once you have your script (inside Scripts folder) and the executable file, you are ready to execute Web Automation process

Example below when you are having a script name DownloadFile.txt and the OS is windows with x64, then we are going to use ScrapperMin.exe and DownloadFile.txt (inside Scripts folder)

In command line, navigate to the path where ScrapperMin.exe and Scripts folder exist, and execute
> ScrapperMin.exe DownloadFile.txt

in Linux x64
> chmod +x ScrapperMinLinux64

> ./ScrapperMinLinux64 DownloadFile.txt

Please note that the CASE IS SENSITIVE on Linux and macOS. When your script requires parameters you will execute
> ScrapperMin.exe OpenLoad.txt email password c:\Downloads\test.mp4

in Linux x64
> chmod +x ScrapperMinLinux64

> ./ScrapperMinLinux64 OpenLoad.txt email password c:\Downloads\test.mp4

Replace the email and password with your account in http://openload.co and replace the path for file to upload with the file path in your machine. Do note openload.co is only accepting video files.

This means that the script OpenLoad.txt requires 3 arguments, which is the username of OpenLoad.co and the password and also the path to a file. This file will be used by OpenLoad.txt and upload it to the website, since the website is a video hosting site, the file must be a video file.

If for example you are using a script that requires an argument to have multiple lines, it is impossible to pass it via command line, then what you will need is to create arguments file, which is a text file and for example name it args.txt, with content inside

> [param]

> username

> [param]

> password

> [param]

> Arguments with multiple lines, line 1

> Arguments with multiple lines, line 2

> Arguments with multiple lines, line 3

You can pass this args.txt to the script file by having -File= on second argument
> ScrapperMin.exe sample.txt -File=args.txt

This means that sample.txt script will get 3 arguments and the third arguments is having multiple lines. Each argument has [param] on top of it, so in this example the 3 argument are "username", "password" and the final third argument is a string with multiple lines

"Arguments with multiple lines, line 1

Arguments with multiple lines, line 2

Arguments with multiple lines, line 3"