With the knowledge of cookies we are to create an authorization system for our website,

Description of the future system:

* The main page of the site with any content. At the top of the page is displayed:
- if the user is logged in: Welcome, %username%.
- if the user is unauthorized: Authorization — the word is a link that leads to the authorization form.

Whether the user is authorized or not is determined using cookies.
* The page with the authorization form. Two inputs for login and password and the "Login" button. If the correct username and password are entered, cookies are set with the values of the transmitted data, and then the user is automatically redirected (redirects) to the main page.
* A page for logging out — when you click on it, cookies will be deleted from the user's browser, and then a redirect to the main page is performed.

Lets get started.


#### Database

First thing first, we need to store the authorized user`s data somewhere. For now, lets create a simple PHP array in a _usersDB.php_ file:

```
<?php
return [
    ['login' => 'admin', 'password' => 'P@ssw0rd'],
    ['login' => 'moderator', 'password' => 'password'],
    ['login' => 'user', 'password' => '123'],
];
```

#### Authorization check

We`ll need to determine whether or not the user is registered in our database. The function will be needed on th registration page, so that we can decide whether or not to let the user in, and on the main page, to say hi to an authorized user using their name.
Create an _auth.php_ file:

```
<?php

// эта функция проверяет, если переданные в нее логин и пароль в базе данных
function checkAuth(string $login, string $password): bool 
{
    $users = require __DIR__ . '/usersDB.php';  // получаем доступ к БД и записываем всю информацию в переменную-список

    foreach ($users as $user) { // проходимся по всему списку
        if ($user['login'] === $login 
            && $user['password'] === $password // проверяем, если переданные в функцию пароль и логин есть в базе
        ) {
            return true;
        }
    }

    return false;
}
```


Now let's write a function that will return the login of the current user. This function will check the current cookie values with the login and password keys using the already existing checkAuth function. At the same time, if a user is found, it will return his login, otherwise — null. Let's call this our new function _getUserLogin_.

```

// эта функция проверяет значения cookie 
// передаются значения из cookies в функцию checkAuth
// если и вправду есть такая пара логин-пароль, то возвращаем логин
function getUserLogin(): ?string
{
    $loginFromCookie = $_COOKIE['login'] ?? '';
    $passwordFromCookie = $_COOKIE['password'] ?? '';

    if (checkAuth($loginFromCookie, $passwordFromCookie)) {
        return $loginFromCookie;
    }

    return null;
}
```
This function is needed to ascertain the existence and correctness of the COOKIES which we`ll set later.

#### Main page

Create a file _index.php_ . For the simplicity of the example, we will use only the line with the greeting of the authorized user, or a link to authorization. On this page, we will need the cookie authorization verification function, so we need to connect the file here _auth.php_ .

```
<?php
require __DIR__ . '/auth.php';  // to check our COOKIES
$login = getUserLogin(); // взяли значение логин из cookie (если он прошел проверку, если cookie вообще есть)
?>

<html>
<head>
    <title>Главная страница</title>
</head>
<body>

<?php if ($login === null): ?> <!--если в cookie логина не было,либо он неправильный - значит пользователь не авторизован-->

    <a href="login.php">Авторизуйтесь</a>  <!-- ссылка на сайт для авторизации-->

<?php else: ?> <!--если не неавторизован, значит - авторизован. Приветствуем его-->
Добро пожаловать, <?= $login ?>  <!-- выше мы получили логин пользователя из cookie -->
<br>
<a href="logout.php">Выйти</a>  <!-- эта страница будет удалять наши cookie и перебрасывать на страницу с авторизацией --> 

    
<?php endif; ?>
</body>
</html>
```


#### Login page

Let's now make an authorization form — create a file _login.php_ . Draw a beautiful form on it:

```
<html>
<head>
    <title>Форма авторизации</title>
</head>
<body>
<form action="/login.php" method="post">
    <label for="login">Имя пользователя: </label><input type="text" name="login" id="login">
    <br>
    <label for="password">Пароль: </label><input type="password" name="password" id="password">
    <br>
    <input type="submit" value="Войти">
</form>
</body>
</html>
```


And now it`s time to add some logic:

```
<?php
if (!empty($_POST)) {  // если в форме данные были отправлены 
    require __DIR__ . '\auth.php'; //связываемся с файлом проверки логина и пароля

    $login = $_POST['login'] ?? '';  // берем из отправленного POSTа логин
    $password = $_POST['password'] ?? ''; // и пароль

    if (checkAuth($login, $password)) { // проверка наличия таких данных в базе
        setcookie('login', $login, 0, '/');  // устанавливаем cookie логин
        setcookie('password', $password, 0, '/');  // и пароль
        header('Location: index.php');  // редирект на главную страницу
    } else {
        $error = 'Ошибка авторизации';  // таких данных в базе нет
    }
}
?>



<html>
<head>
    <title>Форма авторизации</title>
</head>
<body>
<?php if (isset($error)): ?>  <!-- если в переменную были записаны ошибки, то устанавливаем красный цвет и выводим их -->
<span style="color: red;">
    <?= $error ?>
</span>
<?php endif; ?>
<form action="login.php" method="post">
    <label for="login">Имя пользователя: </label><input type="text" name="login" id="login">
    <br>
    <label for="password">Пароль: </label><input type="password" name="password" id="password">
    <br>
    <input type="submit" value="Войти">
</form>
</body>
</html>
```


Pay attention to this piece of code:

```
header('Location: index.php');  // редирект на главную страницу
```


#### Logout page

This is the easiest part. We are deleting the COOKIES (by setting them the exact parameters, but the empty value) and redirecting to the login page.

```
<?php  

    setcookie('login', '', 0, '/'); // удаляем cookie
    setcookie('password', '', 0, '/'); 
    header('Location: login.php');  // редирект на страницу авторизации
 
?> 
```