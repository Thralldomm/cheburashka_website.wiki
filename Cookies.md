## What`s a cookie

In PHP we can work with GET and POST requests. They allow us to transmit data to the server in order to somehow affect the operation of the code. We can pass the login and password to the script, it will check them and allow us access to any information. However, this will not allow us to create a session between us and the server. That is, the server cannot "remember" us, and every time we want to say that it is us, we will have to send a separate new request with a login and password.

#### What are cookies for?
A cookie was invented as a solution. These are such records with a key-value type, an array type in PHP, only they are stored in the browser of the site user. Cookies are stored separately for each site. Every time a user makes a request to a site, the browser checks for the presence of these records for this site. And if there are any, then it sends them in the header of each request to this site.

#### Where do cookies come from?
Cookies are created in the browser at the "request" of the server. At some point, we decide that we need to create a cookie with some value in the visitor's browser. To do this, the server must send a special header in the response to the client, which indicates which record needs to be created in the browser for this site.

All this happens in the background and is not noticeable to the user. Authorization on any site works according to this principle. In the simplest case, after you have entered your username and password on the site, the server checks whether they are correct. And if so, the server may ask the browser to save this data in a cookie and send it to it with each request.

That is, the server roughly says: "Hey, browser, create an entry for me with the "login" key and the "admin" value, and another one with the "password" key and the "123" value." After that, the browser starts sending additional data of the type at any request to the server:

login: admin
password: 123

After that, in other places on the site where authorization is needed, it will now be possible to check this cookie data without forcing the user to fill out the form again. And if they are the correct login and password, then give the user access to something.

That is, for example, on the page with the authorization form, with the correct login and password, we will set cookies, and on the other pages we will already check the cookie data transmitted by the client.

#### About the time of life
At the same time, the cookie has a TTL (Time To Live – lifetime). That is, these records may be temporary. This lifetime is also indicated by the server during the installation of cookies in the browser. Thanks to this, you can make the session last half an hour. And after that time, the user will need to log in again. Surely you have noticed this in action on many sites.


## Creating a cookie

So, we have figured out in general terms how cookies work. Let's now see how you can work with them in PHP.

Let's create a file in the directory C:/xampp/htdocs/cookies with the name viewCookies.php . Let's put the following code in it.

```
<?php
var_dump($_COOKIE);
```

**$_COOKIE** is another global array in PHP, similar to the arrays $_GET and $_POST. Only it stores all cookies that were sent by the browser as part of the current request.

Let's look at the work of this script by opening the page in the browser: http://localhost/cookies/view_cookies.php

You are to see an empty array. And rightly so. We are not sending any cookies YET

To do this, we need to install some kind of cookie in the browser. In PHP, the **[setcookie](http://php.net/manual/ru/function.setcookie.php)** function($name, $value, $ttl, $path) is used for this


After that, go to http://localhost/cookies/setCookies.php , where we will see an empty page. As we have already said, working with cookies is not visible to the user.

However, this work can always be seen in the Google Chrome Developer console. Let's open it (by pressing F12), go to the **Network** tab, refresh the page in the browser and find it in the list of downloaded data (it is there alone).
 

Click on this entry and select the **Headers** tab in the window that opens on the right. Here, in the **Response Headers** section, we can see the **Set-Cookie header** with the data we specified.
 

Thus, the cookies were successfully installed in the browser. Let's now go to our page, which outputs an array of $_COOKIE - http://localhost/cookies/view_cookies.php

We can see, cookies previously installed in the browser are now transmitted to the server. You can also see them in the request by looking at the **Request Headers** section in the developer console.

If you need to view all cookies that are available in the browser for this site, you can view them in the same **Google Chrome developer console**. To do this, go to the **Application** tab, select the **Cookies** item in the left list, and inside it our website.
 

All cookies will be presented in a convenient list.

Please note that you can edit them right there! That is, the user of our site can make absolutely any cookies at any time. Therefore, we should not assume that the cookies that came in the request are always the values set by our server. It is always worth checking them for validity, as well as the data received in POST and GET requests


#### Side note

You are to set cookies first thing first in your code. 

```
<?php
setcookie('login', 'admin', 0, '/');
echo 'Cookie set';
``` 

If you try to smuggle them later in your code, youll get a WARNING from the PHP police!
```
<?php
echo 'Сейчас попробуем установить cookie';
setcookie('login', 'admin', 0, '/');
```

This all is thanks to the HTTP protocol. First the title, then the body. it 's like recognizing the deceased in the morgue . First we look at the head. Thank you.


#### Deleting cookies
The task of deleting a cookie file is solved simply. It is enough to call the **setcookie()** function with exactly the _same parameters_ as when setting the cookie, except for the value itself, which must be set as an _empty_ string. Such a call does not result in a cookie being set with a value equal to an empty string, but actually entails the deletion of the cookie. It should be borne in mind that if the parameters specifying the path or domain were used when installing the cookie, these parameters must also be applied to cancel the installation of the cookie. 
Another method of deleting cookies is to set the **expiration time** in the _past_.



### Homework

Set the **$ttl** parameter in the setcookie function to 20.

Run this script and see what has changed in the Set-Cookie header in the developer console.

Immediately after installing the cookie, go to the page http://localhost/cookies/view_cookies.php and make sure that this cookie is now contained in the array and output.

After 20 seconds, refresh this page again and make sure that the cookie has disappeared from the array.


Code for set_cookie.php:

```
<?php
setcookie('login', 'admin', time()+20, '/');
```

