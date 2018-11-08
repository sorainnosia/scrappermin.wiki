ScrapperMin is a Web Automation software that provides standard library to open website, download the html, getting text between tags or getting links and opening the links, sending input such as login information and sending inputs such as posting text, uploading file or downloading file.

ScrapperMin is also a parser that evaluate or interprets a script which contains the command to call the standard library. When running ScrapperMin, it needs to have the script and arguments the script requires which is passed via command line. It will then execute the command in the script to automate the web process the script is written for.

For example, ScrapperMin has a default script name OpenLoad.txt which when interpreted will login to OpenLoad.co website and upload a file to the user account and the script returns a shared url of the file. OpenLoad.co is a website that host video files just like Youtube.

> ScrapperMin.exe OpenLoad.txt email@email.com password c:\Downloads\test.mp4

Developer can write ScrapperMin script and then execute ScrapperMin to interprete the script which has process to automate operating a website, the syntax command the developer can use is the built-in ScrapperMin commands and is called the standard library of ScrapperMin.

The standard library contains commands to automate web process such as uploading/downloading file, sending POST command such as logging in, logout, posting text (single or multiple lines), and also containing commands to parse HTML and get only the intended text.

ScrapperMin has syntax to do looping such as FOR, WHILE, and IF statements with CONTINUE and BREAK built-in for the loop.

The intention of ScrapperMin is to separate the logic to automate a website from the code. Because web often changes and it is tedious to recode the software specifically only used for the website which the developer also must build functions to download HTML from website and capturing the cookies and sending back the cookies to do user specific task.

ScrapperMin has built-in HttpClient that retains cookies, a user who log into a website using ScrapperMin will be able to access the web's user specific page because the cookies are retained, and ScrapperMin makes developer easier to reuse the functions and focus on developing scripts.

When the intended website changes, developer does not need to recompile any code and only need to alter the script file because most of web intended tasks are mostly already built in ScrapperMin.

To execute ScrapperMin, you need to find the file matches your Operating System and the processor architecture. For example if you have x64 machine and Windows OS, use ScrapperMin.exe. For example

> ScrapperMin.exe DownloadFile.txt

ScrapperMin will interpretes DownloadFile.txt script which resides in the Scripts folder of where ScrapperMin.exe is. This is a default script provided to test downloading file. When you execute above command a file will be downloaded to where ScrapperMin.exe is. You can alter DownloadFile.txt as to match your Web Automation needs. There are multiple samples scripts inside the folder.

Note that when you are using Linux or macOS, remember that the case is sensitive which including the ScrapperMin executable, script file, and the Scripts folder and you will need to set the executable to have Execute permission. For example when using Linux x64 machine, you need to

> chmod +x ScrapperMinLinux64

> ./ScrapperMinLinux64 DownloadFile.txt

The first syntax is to mark the file as executable and second syntax is to execute the file providing the script name which is in the Scripts folder and this folder is at the same level of ScrapperMinLinux64.