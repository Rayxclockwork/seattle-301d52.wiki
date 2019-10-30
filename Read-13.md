When sending your form data the 2 most important bits are the action and the method.

Your action attribute determines where the data from the form actually gets sent. 
Method, on the other hand, says how the data gets sent back.

GET will bring back info from a specific resource.
POST, rather, will send something to the server and request an appropriate answer from the server, rather than retrieving a specific instance.

GET is also more public as the query will get tagged to your URL, rather than POST which will keep info like usernames or passwords secure. 
Requests are not shown to the user, unless you're in some sort of dev tool.


There are many concerns when sending form data such as SQL injection or cross site scripting. 
Showing a user their own information or info sent by another user can cause XSS or CSRF. 


