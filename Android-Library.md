ScrapperMin uses GoMobile and turn the library into Android library which has extension of .aar

The filename is "ScrapperMinAndroid.aar" which can be found in the release folder. Thanks for GoMobile team for their works that allows this project to become reusable in both Android/iOS. You can refer to docs folder, there is a PDF document that guides you step by step to use this Android Library in your Android project.

The example folder has a zip file "ScrapperMin-Android-Example.zip", just download and extract it and open with Android Studio. However there might be some hiccups when you try to open the project because Android Studio needs to do a lot of configurations based on the project you downloaded. Such as downloading gradle, and gradle plugin.

Right after you successfully build the project, you can test it out on emulator. Remember that the libs folder and the generated source code ScrapperMinAndroid folder is built based on the version of "ScrapperMinAndroid.aar" at the time when the example is built. Since then ScrapperMin Android Library has added or will add more functions in the latest version, so you should download the latest version from release folder from this github and delete the ScrapperMinAndroid dependencices in the Android Studio and adding the newer version. Read the PDF guide for more information on how to add .aar dependencies.

ScrapperMinAndroid.aar is compiled with GoMobile and currently it is not able to export ScrapperMin functions that receives and returns slice of basic types. So you can't call method that has those arguments. For example, ScrapperMin has the most important function name Multiple, but it receives arguments in slice (array) and return slice too.

To solve this problem, I have added a function name SingleJoin, which receives multiple arguments in a single string separated by join argument. The function has signature

> func (sm *ScrapperMin) SingleJoin(script string, parameter string, join string) string

To pass multiple parameter, join all the parameter with a unique string, for example '|blabla123|', the same for the return, the return is actually an array of string but in this case it returns single string which joins all the strings using join argument, example

> wc.SingleJoin("WC_MethodPage('https://www.google.com');", "argument1|blabla123|argument2", "|blabla123|")

for example it returns

> "result1|blabla123|result2"

To gets array of string from the result, split it with the join string you pass to the function.