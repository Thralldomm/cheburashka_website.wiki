

### Reading from files

#### Line-by-line reading

First - create a text file with your favourite poem:

```
Владей собой среди толпы смятенной
Тебя клянущей за сметение всех
Верь сам в себя наперекор вселенной
И маловерным отпусти их грех.
Пусть час не пробил - жди не уставая
Пусть лгут лжецы - не снисходи до них
Умей прощать и не кажись, прощая,
Великодушней и мудрей других
```

Now create a _file.php_ file with following code:

```
<?php
$file = fopen(__DIR__ . '/zapoved1.txt', 'r'); // открыли файл(ресурс) для чтения
for ($i = 0; $i < 8; $i++) { // проходимся по всем строчкам
    echo fgets($file);  // получаем одну строчку
    echo '<br>'; // выводим символ перехода на следующую строчку
}
fclose($file); // закрываем файл (ресурс)
```


* **[fopen](https://www.php.net/manual/ru/function.fopen.php)** - opens the file. The first argument specifies the path to the file, the second argument specifies the mode for working with the file

Modes are:
1. **'r'**	Открывает файл только для чтения; помещает указатель в начало файла.
2. **'r+'**	Открывает файл для чтения и записи; помещает указатель в начало файла.
3. **'w'**	Открывает файл только для записи; в противном случае ведёт себя так же, как и 'w+'.
4. **'w+'**	Открывает файл для чтения и записи; помещает указатель в начало файла и обрезает файл до нулевой длины. Если файл не существует - пытается его создать.
5. **'a'**	Открывает файл только для записи; помещает указатель в конец файла. Если файл не существует - пытается его создать. В данном режиме функция [fseek()](https://www.php.net/manual/ru/function.fseek.php) не применима, записи всегда добавляются в конец.
6. **'a+'**	Открывает файл для чтения и записи; помещает указатель в конец файла. Если файл не существует - пытается его создать. В данном режиме функция [fseek()](https://www.php.net/manual/ru/function.fseek.php) влияет только на позицию чтения, записи всегда добавляются в конец.
7. **'x'**	Создаёт и открывает только для записи; помещает указатель в начало файла. Если файл уже существует, вызов fopen() закончится неудачей, вернёт false и выдаст ошибку уровня E_WARNING. Если файл не существует, попытается его создать. Это эквивалентно указанию флагов O_EXCL|O_CREAT для внутреннего системного вызова open(2).
8. **'x+'**	Создаёт и открывает для чтения и записи; в остальном имеет то же поведение, что и'x'.
9. **'c'**	Открывает файл только для записи. Если файл не существует, то он создаётся. Если же файл существует, то он не обрезается (в отличие от 'w'), и вызов к этой функции не вызывает ошибку (также как и в случае с 'x'). Указатель на файл будет установлен на начало файла. Это может быть полезно при желании заблокировать файл (смотрите [flock()](https://www.php.net/manual/ru/function.flock.php)) перед изменением, так как использование 'w' может обрезать файл ещё до того как была получена блокировка
10. **'c+'** Открывает файл для чтения и записи; в остальном имеет то же поведение, что и 'c'.


* **fgets**  This function reads a line from a file and moves the current cursor to the next line (you can imagine the cursor as a regular cursor in a text editor that just moves when reading data from a file). If you call this function again, it will do the same for the next line. This function returns the read string

* **fclose** The resource is closed using this function. This should always be done, despite the fact that PHP will do it itself upon completion of the program. The fact is that if you open a file in blocking mode (for example, for writing, in 'w' mode), then it will be unavailable to other processes, they will wait until the previous resource releases this file.


In order to be free from the lines ammount calculations you can use the **feof** function.
 
* **feof** It takes a file resource as an input as an argument. It returns true if the end of the file is reached, and false if not.

Lets use it then:

```
$file = fopen(__DIR__ . '/zapoved1.txt', 'r');
while (!feof($file)) { // пока не достигнем конца
    echo fgets($file);
    echo '<br>';
}
fclose($file);
```


#### Reading file all at once

PHP also has the ability to read the entire file at a time. To do this, use the **file_get_contents()** function.

```
// чтение файла целиком
$data = file_get_contents(__DIR__ . '/zapoved1.txt');
echo $data;
```

This code will output the same poem, only without line breaks.

This happened because in the very first example we added the <br> tag after each line we read. If we open the source code of the page, we will see that in fact the line breaks in the source code are preserved.


***

### Writing into a file

#### Line-by-line writing to a file
Now let's write the data to a file. In order to open a file for writing, the same fopen function is used, only **'w'** (from write) is specified as the mode of operation.

And to write a string to a file, the **fputs()** function is used. The first argument specifies the resource, and the second is the string to be written to the file. As an example, let's write a program that writes to a file _zapoved2.txt_ an array consisting of our poem`s lines.

```
// построчная запись в файл
$file = fopen(__DIR__ . '/zapoved2.txt', 'w');
$poem = [
"Умей мечтать, не став рабом мечтанья",
"И мыслить, мысли не обожествив",
"Равно встречай успех и поруганье",
"Не забывая, что их голос лжив",
"Останься тих, когда твое же слово",
"Калечит плут, чтоб уловлять глупцов",
"Когда вся жизнь разрушена и снова",
"Ты должен всё воссоздавать с основ"
];
for ($i = 0; $i < 8; $i++) {
fputs($file, $poem[$i] . PHP_EOL);
}
fclose($file);
```

* **PHP_EOL** is a contstant which contains a line break character. At the same time, these symbols will be different for different operating systems (Windows or Unix-like).


#### Write to the end of the file
At the same time, if you run the program again now, then the old data in the file zapoved2.txt will be overwritten with new ones. In order to save the contents of the file and add the data to the end, you need to use the **“a”** file mode (from append – attach, add).

```
// запись в конец файла
$file = fopen(__DIR__ . '/zapoved2.txt', 'a');
$poem2 = [
"Умей поставить в радостной надежде",
"На карту все, что накопил с трудом",
"Все проиграть и нищим стать как прежде",
"И никогда не пожалеть о том,",
"Умей принудить сердце, нервы, тело",
"Тебе служить, когда в твоей груди",
"Уже давно все пусто, все сгорело",
"И только Воля говорит: Иди"
];
for ($i = 0; $i < 8; $i++) {
    fputs($file, $poem2[$i] . PHP_EOL);
    }
fclose($file);
```

#### Writing to a file at once

In order to write a large amount of data to a file at a time — several lines at once, you can use the file_put_contents function.

```
// запись в файл многих строчек за раз
$data = 'это' . PHP_EOL . 'только' . PHP_EOL . 'начало';
file_put_contents(__DIR__ . '/zapoved2.txt', $data);
```

If you run this code again, the file will be overwritten. In order to supplement the file, this function has a third argument — the mode of working with the file. To add to the end of the file, use the **FILE_APPEND** constant.

```
// запись в файл многих строчек за раз
$data = 'это' . PHP_EOL . 'только' . PHP_EOL . 'начало';
file_put_contents(__DIR__ . '/zapoved2.txt', $data, FILE_APPEND);
```