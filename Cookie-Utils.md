#Cookie Utils

Utilities for use anywhere in a webpage for manipulating, getting the value of, and generally using cookies.

#### To get the functions visit '[This Link](https://github.com/gforcedev/tgr-utils/blob/master/js/cookieutils.js)'

### Example Usage:  
> getcookie("username");   
> deleteCookie("email");


### Function Descriptions:
> **getcookie(name);**    

> The getcookie function gets the value of the cookie specified in the only arguement. It does this by getting all of the
> cookies, splitting the string at the semicolons, and then using string.substring to give you the correct return value. 
> THIS FUNCTION WILL ALWAYS RETURN A STRING WHICH YOU CAN CONVERT.

> **deleteCookie(name);**    

> The deleteCookie function gets the specified cookie in the argument name  and sets its expires date to a date in the past!    
> The cookie is deleted instead of setting it to zero meaning this is better than our previous function!