In the latest release of ScrapperMinAndroid.aar it exposes a class name ScrapperMinDLL.ScrapperMin, this class has a function name 'SingleJoin' which allows you to pass script content and multiple script's arguments and return list of string but with a catch.

The catch is that you will need to manually join string arguments with separator into a single string when calling the function and split return result with the separator in order to get the array list from the function. Because the function can't accept slice of strings and return slice of strings.

Assuming www.google.com accept Http POST with two arguments a username and a password, the long complex script that you read by your App as a string will then pass as the first argument of SingleJoin method.

The second argument will be the list of strings the script requires. In this case the script requires two parameters indicated by the placeholder {PARAM0} and {PARAM1}. To execute this script file, when call SingleJoin you will need to pass two arguments to it which is to replace the username and password.

`public void ReadFromFile(String filename)`
`{`
    `// implement your own reading from filename method`
    `return "WC_MethodPage('https://www.google.com', 'POST', 'username={PARAM0}&password={PARAM1}', '');";`
`}`
``
`public String[] Execute(String[] args)`
`{`
    `String separator = "|blabla123|";`
    `String script = ReadFromFile('google.txt');`

    `ScrapperMinLib.ScrapperMin sm = ScrapperMinLib.ScrapperMinLib.initSM();`
    `String result = sm.SingleJoin(script, String.join(separator, args), separator);`
    `return result.split(separator);`
`}`

See that the SingleJoin method has a single string as multiple arguments, so it uses String.Join to joined them all with the separator which is provided to the function in the third argument. The return result of the function is a single string which then is split by the separator in order to get multiple strings.

initSM is a method to create ScrapperMin object (initialise it), because it needs to initialise fields and prepare for execution, so you can't simply call 'new ScrapperMin()'. The same with initWC() to create CookieWebClient object and initSO() to create StringOps object.