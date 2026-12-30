/robots.txt - > admin page 



inspect page and saw that there is a java script code that checks if u are admin then use dom to add admin link  on links header


vertical privilege escalation (user -> admin):

/admin, which identifies administrators using a forgeable cookie. isAdmin=carlos -> isAdmin=admin 



/admin  It's only accessible to logged-in users with a roleid of 2 ...

so go and search where can u see a roleid parameter or anything that let u be admin

going to my-account and then change email  - saw that the response return a roleid=1  in a json format

{
 "email":mohammadokour@gmail.com,
 "roleid":1
} 

so i used that roleid and change its value to 2

going /admin page and on the body write {"roleid":2}





Horizontal privilege escalation (user1 -> user2):

going to my-account page:
shows API Key  for user wiener 

on URL 
https://0af300b7041875338190cf4c002f001e.web-security-academy.net/my-account?id=wiener

notice id=wiener so what will happen if i change it to another user like Carlos

gives us Carlos's my-account page and has his API Key 




here same case:
https://0a2400dc04bfb17e851a03e70097001f.web-security-academy.net/my-account?id=e1fc2ff9-0889-45d3-925b-d64c3bd212aa

but not a user id its something called a GUID(global user id) which u can't predict it for like another user 

since its impossible to predict another user GUID  
i start  searching  GUID  for any user on the site
there is a blog list i pick one of blog posts and inspect it i found that there is GUID for the administrator  because  he is the owner of the post 

<a href="/blogs?userId=936d6d12-8e33-462e-9fb4-01a44f82c881">administrator</a> 

so  i take it and go to my-account page and replace my GUID with Administrator's GUID and whoops 
I'm now on my-account admin page so i took his API Key and changed the email address 





here
https://0af300b7041875338190cf4c002f001e.web-security-academy.net/my-account?id=wiener
now if u change id value to carlos on url it will redirect u to login page 

i intercept url request
https://0af300b7041875338190cf4c002f001e.web-security-academy.net/my-account?id=carlos 

there is a data leakage on the response:

302 /login
...
...
...
<html>
...
...
username=carlos
api key = j2sqiajdqwio1ij3iqosiq8wjdq
...
...
</html>




same case userid exist on url and can change it 
on my-account page there is an input field for password that prefilled 

so what they want from u is to change userid value to administrator and then takes that password 
to log in and go to admin panel to delete carlos user which is a easy lab 



IDOR VULNARABILTY link : https://portswigger.net/web-security/access-control/idor

examples of IDOR vuln:



IDOR vulnerability with direct reference to database objects

user id controlled by request parameter which leads to account page to another user (Horizontal escalation) or to admin if u guess his username (vertical privilege escalation)

how ?? 

IDOR (Insecure direct object reference) means:  

application uses supplied user input to access objects directly

Here, the userId is used directly as a record index in queries that are performed on the back-end database. to retrive information about that user 

Other possibilities include exploiting password leakage or modifying parameters once the attacker has landed in the user's accounts page.



another example :
IDOR vulnerability with direct reference to static files

IDOR vulnerabilities often arise when sensitive resources are located in static files on the server-side filesystem. For example, a website might save chat message transcripts to disk using an incrementing filename, and allow users to retrieve these by visiting a URL like the following:

https://insecure-website.com/static/12144.txt
In this situation, an attacker can simply modify the filename to retrieve a transcript created by another user and potentially obtain user credentials and other sensitive data.	




IDOR = "I can access another object's identifier."
Another user's account
Another invoice
Another PDF
Another chat transcript
SQLi = "I can change the SQL query."
Path Traversal = "I can access files outside the intended directory."

So the same parameter can sometimes lead to multiple vulnerabilities, but IDOR itself is an authorization problem, not a SQLi or Path Traversal problem.





URL-BASED ACCESS CONTROL:

here we have unauthenticated admin panel but front end prevent us as normal users to access it 
which give us "ACCESS DENIED"

here what is happen:

front end checks url request query and see that u are not permitted to access this page so gives u Access Denied 

to bypass front end security 
we used X-Original-URL header 

X-Original-URL: if its exist  backend process it instead of the original url query 

but not all backends support it so try ur luck

remember : if there is a parameters u want to add on query request 
add it on the original url 

GET /?username=carlos
...
...
X-original-header: /admin/delete
...
...





Method-based access control can be circumvented:


Now here suppose Admin panel can't reach it bc its secure 

we used gobuster and found  /admin-roles

now we can conclude from the directory name it use:

username ,action  parameters and the method is POST OR GET  but here in our example its POST

we can make a brute force attack to get the accurate username, name, user etcc
also for action 


now we send request using POST method and used  username=carlos&action=upgrade

it gives us unauthorized 

so there are no solution except changing POST method to another one 

notice we send the request using get and gives us missing username parameter so we added username & action on url?username=wiener&action=upgrade   




same case but multistep process :  first when upgrade they ask u if u are sure 

action=upgrade&confirmed=true&username=carlos

changing method to GET

lab link : https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step


some backends takes parameters from deferent places even its get bc the original is post

means backend search for username and action on body and sees nothing since its get method then 

goes to query url parameters and found them

but confirmed parameter   backend just take it from body so we added it and thats how we bypasses it and upgraded us as admin




Referer-based access control :

 access control checks Referer header if it has https://website/admin 

if its not admin it will give us unauthorized so just add it and upgrade ur self 





