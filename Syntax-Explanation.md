ScrapperMin is a scripting language that is similar with C language, except that everything is a function call including assigning variable. A variable can contains a single String or an array of String. The syntax is written in text file and saves it inside Scripts folder of where ScrapperMin executable is

`SET('varA', 'I am John');`

`SET('varA', 'I am John';'My full name is John Kenedy');`

The second sample assign varA with two strings, two strings can be come an array with only seprating it with semicolon.
ScrapperMin language specialise itself for the purpose of Web Scraping, doing POST/GET to website. It supports loops (for/while), conditional if, string operations, or web client operations. It is built using .NET/Java and Go that comes with libraries for web scrapping. The script can run the ready made functions to enable fast creation of Web Bot. Some sample of what it could do

* Sending post to website that does not via API, such as Vbulletin forum.
* Sending post to website that offers API through Open Authentication
* Sending Private Message or Visitor Message for people in forum.
* Auto login into website and getting links from the site to download the file directly via browser.
* Uploading large files to website and getting the link by not using the API

The art of Web Scraping is by analysing the FORM tag of HTML and get the required input, fill in the input and passing it through POST/GET to the action link. ScrapperMin in Java/.NET versions can gets required POST string from a form (at the moment Go version requires you to determine the form input yourself) and let you fill some parameters with your information. 

Example of login into http://furk.net

`SET('PG', WC_MethodPage('https://www.furk.net', 'GET', '', ''));`

`SET('PS', 'login={PARAM0}&pwd={PARAM1}&url=&social_uid=', ''));`

First the PG is assigned with value from WC_MethodPage. WC stands for Web Client, which contains all functions related to Web Client such as MethodPage. The real class name of WC is CookieWebClient, you can read the docs.html documentation of CookieWebclient to know what functions it exposed for your usage.

The MethodPage function has 4 parameters, the url, the Http Method (either GET/POST), the url encoded body of the Http Request when it is a POST method and the header in key=value pairs joined by & (same as POST string). Above we ask Web Client to get the https://www.furk.net and we don't send any referer to it because the 4th arguments is empty, if you want to send referer the fourth argument would be in this format 'referer=www.google.com'. It returns HTML page and store in PG variable, and we pass a string to PS variable which has place holder that automatically replaced with arguments the ScrapperMin receives after the script name, it will construct the require POST string and when constructing the POST string we tell the function when encountering {PARAM0} replaced with argument index at 0, which is the first input from user, and if encounter {PARAM1} which is the second user input.

The POST string is stored in variable PS, and now its time for us to send this POST string back to server to do the login

`SET('PG2', WC_MethodPage('https://www.furk.net/api/login/login', 'POST', GET('PS'), 'referer=www.furk.net'));`

Here we call WC_MethodPage which is a method to send POST information to server if the second argument is POST, we can know the url of the login by analysing using F12 on chrome or firefox to see the url get calls when we click the login button (remember to check Preserve Log). We pass the information after filling username and password to the server, the result of the server respond will be stored at PG2.

After this, we need to check whether PG2 contains any string information that indicates we have successfully login

`IF (GET('PG2'), 'CONTAINS', 'status":"ok"',`

   `LOG('Successful Login Furk');`

`, EXIT('Invalid Furk Login'));`

IF syntax has 5 parameters, first is the operand 1, second the operator, continues with operand 2, then script to call if evaluation is true, then script to call if evaluation is false.

We see LOG function with string parameter where it will write down the text to window. Similar with LOG, EXIT functions will write down text to window but terminate the script immediately.

Saves above script as HorriblesFurk.txt in Scripts folder and you can run

`./ScrapperMinLinux64 HorriblesFurk.txt username password`

Whether it display successful login or fail will depends on correct username/password on Furk.net website. Assuming you had one, you will be presented successful login information and continues to run the next script after LOG success string. Under the log successful string, writes below

`   SET('PGX', WC_MethodPage('https://horriblesubs.info/api.php?method=getlatest', 'GET', '', 'www.horriblesubs.info'));`

   `FOR('G', SO_TagMatch(GET('PGX'), 'href="/shows/', '"'),`

       `SET('SHOW', JOIN('', 'https://horriblesubs.info/shows/', GET('G'), '/'));`

       `SET('PG2', WC_MethodPage(GET('SHOW'), 'GET', '', 'www.horriblesubs.info'));`


       `SET('SHOWID', SO_TagMatch(GET('PG2'), 'hs_showid = ', ';'));`

       `SET('SHOW2', JOIN('', 'https://horriblesubs.info/api.php?method=getshows&type=show&showid=', GET('SHOWID')));`

       `SET('PG3', WC_MethodPage(GET('SHOW2'), 'GET', '', 'www.horriblesubs.info'));`

       `SET('URLS', SO_TagMatch(GET('PG3'), 'https://nyaa.si/view/', '/torrent'));`

       `FOR('H', GET('URLS'),`

          `SET('URL', JOIN('', 'https://nyaa.si/view/', GET('H'), '/torrent'));`

          `IF ('URL', '=', '', PASS(),`

             `IF (SO_IsInFile('horriblesubs.txt', GET('URL')), '=', '0',`

                `SET('X', JOIN('', 'url', '=', GET('URL'), '&', 'notify', '=', '1','&','file','='));`

                `SET('PG4', WC_MethodPage('https://www.furk.net/api/dl/add', 'POST', GET('X'), ''));`

                `IF(GET('PG4'), 'CONTAINS', '"status":"ok"',`

                   `SO_AppendToFile('horriblesubs.txt', GET('URL'));`

                   `LOG(FORMAT('Success adding {0}', GET('URL')));`

                `, LOG(FORMAT('Fail adding {0}==web==={1}', GET('URL'), GET('PG4'))));`
 
            `, PASS());`

          `);`

       `);          `

   `);`

The next script will use MethodPage again but this time it will get from horriblesubs.info website, the return html is stored inside PGX. Then we see this script

`SO_TagMatch(GET('PGX'), '/shows/', '"')`

SO_TagMatch is part of String Operations class which officially call StringOps which it expose TagMatch function which is one of the function from a list of functions, the full list of functions can be read from docs.html documentation.

TagMatch takes 3 parameters, the full string, the start string, the end string. It will return list of string between start and end string inside the full string.

`<div class="/shows/abc"></div><div class="/shows/def"></div>`

If full string is like above, it will return array containing abc and def.

The return of TagMatch is filled as second parameter of FOR statement (loop). The first parameter of FOR will be the variable name that store the string for each of the string it found on second parameter, the third parameter will be the script to execute.

`   FOR('G', SO_TagMatch(GET('PGX'), 'href="/shows/', '"'),`

       `SET('SHOW', JOIN('', 'https://horriblesubs.info/shows/', GET('G'), '/'));`

Above will get all shows published from Horriblesubs.info and loop each of the show url and store it in G. Then since G contains other dirty information, we need to Join it again using Join statement

`       SET('SHOW', JOIN('', 'https://horriblesubs.info/shows/', GET('G'), '/'));`

Join takes first argument as the join by string and second two last list of strings will be joined by the join by into single string. Example of abc will return https://horriblesubs.info/shows/abc/

`       SET('PG2', WC_MethodPage(GET('SHOW'), 'GET', '', 'www.horriblesubs.info'));`

       `SET('SHOWID', SO_TagMatch(GET('PG2'), 'hs_showid = ', ';'));`

Now we have the show url stored inside 'SHOW' variable, then we crawl to that page with GET http request, and find the show id in order to get the list of episodes url. When we examine the html of the show url, we found out that the show url is stored inside syntax

`<script type="text/javascript">var hs_showid = 1172;</script>`

So we get in between "hs_showid = " and ";" using TagMatch and saves the result into SHOWID variable.

When we examine the Network tab of Developer Tools, we realise that it needs to call another url to get the show torrent url. So we use

`       SET('SHOW2', JOIN('', 'https://horriblesubs.info/api.php?method=getshows&type=show&showid=', GET('SHOWID')))'`

       `SET('PG3', WC_MethodPage(GET('SHOW2'), 'GET', '', 'www.horriblesubs.info'));`
 
       `SET('URLS', SO_TagMatch(GET('PG3'), 'https://nyaa.si/view/', '/torrent'));`

We JOIN the full url string with the showid with empty string (means appending) and save into SHOW2 variable and crawl the website and save the html into PG3. Then we find all string in that surrounded by "https://nyaa.si/view/" with "/torrent" because the actual url example is "https://nyaa.si/view/1092715/torrent". We get all the torrents number and saves into URLS variable

       `FOR('H', GET('URLS'),`

          `SET('URL', JOIN('', 'https://nyaa.si/view/', GET('H'), '/torrent'));`

          `IF ('URL', '=', '', PASS(),`

             `IF (SO_IsInFile('horriblesubs.txt', GET('URL')), '=', '0',`

                `SET('X', JOIN('', 'url', '=', GET('URL'), '&', 'notify', '=', '1','&','file','='));`

                `SET('PG4', WC_MethodPage('https://www.furk.net/api/dl/add', 'POST', GET('X'), ''));`

                `IF(GET('PG4'), 'CONTAINS', '"status":"ok"',`

                   `SO_AppendToFile('horriblesubs.txt', GET('URL'));`
 
                  `LOG(FORMAT('Success adding {0}', GET('URL')));`
 
               `, LOG(FORMAT('Fail adding {0}==web==={1}', GET('URL'), GET('PG4'))));`

             `, PASS());`

          `);`

       `);`    

We loop the partial torrent id and then set each of the torrent id joined by the full url and saves it into URL variable

If URL is empty? If yes then PASS() or do nothing, if no we will check if this URL exist in horriblesubs.txt which contains a line with that url we are going to pass to furk. Each line represents a single link we pass to furk.

SO_IsInFile is a method publish by StringOps class where it will read all lines from a text file and check a string contains inside any of the line in the file, it return 1 if exist, so in the IF we check for '0'. If It does not found it return '0' which we don't want to pass the link to furk.net when we already process the file.

We then use MethodPage to pass the url=<url>&notify=1&file= which is joined by JOIN statement to form a dictionary with key value pairs.

Where the URL we found from horriblesubs. Then it check whether Furk.net returns successfully accepted the link and start downloading the file, if yes then we write append the link to the file horriblesubs.txt using SO_AppendToFile. And we do logging of successfully added the link.
 
Syntax List (non Library) 

1.	GET
Eg : GET('a');
Return the variable value
2.	SET
Eg : SET('a', 'I am John');
SET the variable a with value I am John
3.	REM
Eg : REM('this is remarks')
To set remarks, remarks must be added to top of script for indicating the input purpose of each input inside the script
4.	PASS
Eg : PASS()
To do nothing, to serve as place holder for IF, WHILE statement
5.	EXIT
Eg : EXIT('Error login')
To print text in the parameter and exit the script
6.	LOG
Eg : LOG('Sucess login')
To print text in the parameter
7.	FORMAT
Eg : Format('upload_type=file&sess_id={0}&srv_tmp_url={1}&tos=1', GET('SID'), GET('TMP'));
To format a string same with String.Format in C# to replace place holder {0} {1} … {n} with argument after the first string
8.	TRIM
Eg : TRIM('   aaaa    ');
To trim the white space inside string
9.	JOIN
Eg : JOIN(',', 'a';'b');
To join string with separator in the first argument
10.	SLEEP
Eg : Sleep('3')
To sleep for certain seconds specified in first argument
11.	LENGTH
Eg : LENGTH('abcdef');
Return the length of string
12.	COUNT
Eg : COUNT('ab';'bc';'cd');
Return the count of array
13.	SPLIT
Eg : SPLIT('a,b,c', ',');
Split a string with substring in second argument
14.	REPLACE
Eg : REPLACE(GET('URL'), '&amp;', '&')
To replace string with another string. Sample will remove &amp; with &
15.	REMOVEAT
Eg : REMOVEAT('1', 'a';'b';'c');
To remove array index specified in first argument. Which return 'a';'c'
16.	FILTER
Eg : Filter('1', 'a';'b';'c');
To get the string in specified index of first argument, from list of string in second argument. Example return 'a'.

Filter also supports like : Filter('0-2', 'a';'b';'c','d'); return 'a';'b';'c'
Filter also supports like : Filter('1,3', 'a';'b';'c','d'); return 'b';'d'

Comma means return the selected index
Dash (-) means return the index between it.
17.	IF
IF syntax has 5 parameters, first is the operand 1, second the operator, continues with operan 2, then script to call if evaluation is true, then script to call if evaluation is false.

The operator of IF can be
-	CONTAINS
If a string contains some other part of string in third argument
-	=
If a string equal to third argument
-	IN
If a string contains inside a list of string
-	!=
If a string not equal to third argument
-	STARTSWITH
If a string starts with third argument
-	ENDSWITH
If a string ends with third argument
-	<
If a string is lesser than third argument. If the string is integer, it will compare as integer instead of string
-	<=
If a string is lesser or equal than third argument. If the string is integer, it will compare as integer instead of string
-	>
If a string is bigger than third argument. If the string is integer, it will compare as integer instead of string
-	>=
If a string is bigger or equal than third argument. If the string is integer, it will compare as integer instead of string

Syntax List (Library) 
1.	SO_
Any syntax start with SO_ will use reflection to invoke StringOps classs. See the docs.html in docs folder for documentation for all methods publish there 
2.	WC_
Any syntax start with WC_ will use reflection to invoke CookieWebClient class. See the the docs.html in docs folder for documentation for all methods publish there 
 
