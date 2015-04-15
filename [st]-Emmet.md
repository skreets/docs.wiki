#Операции в Emmet#
Домашняя страница [emmet](http://emmet.io)

##Синтаксис `HTML`##

###ID и Class `#`, `.`###
```
div#element

<div id="element"></div>
```
```
div.element

<div class="element"></div>
```

###Дочерние элемент `>`###
```
ul>li

<ul>
  <li></li>
</ul>
```

###Соседние элементы  `+`###
```
p+p

<p></p>
<p></p>
```

###Переход на уровень выше `^`###
```
div>p>span^p

<div>
  <p><span></span></p>
  <p></p>
</div>
```
```
div>p>span^^p

<div>
  <p><span></span></p>
</div>
<p></p>
```

###Умножение элементов `*`###
```
ul>li*3

<ul>
  <li></li>
  <li></li>
  <li></li>
</ul>
```

###Числовой заменитель `$`, `$$`, `@`###
```
ul>li.item$*3

<ul>
  <li class="item1"></li>
  <li class="item2"></li>
  <li class="item3"></li>
</ul>
```
```
ul>li.item$$*3

<ul>
  <li class="item01"></li>
  <li class="item02"></li>
  <li class="item03"></li>
</ul>
```
```
ul>li.item$@3*5

<ul>
  <li class="item3"></li>
  <li class="item4"></li>
  <li class="item5"></li>
  <li class="item6"></li>
  <li class="item7"></li>
</ul>
```
```
ul>li.item$@-3*5

<ul>
  <li class="item7"></li>
  <li class="item6"></li>
  <li class="item5"></li>
  <li class="item4"></li>
  <li class="item3"></li>
</ul>
```

###Текстовое содержимое  `{}`###
```
a{Ссылка}

<a href="">ССылка</a>
```
```
a>{Ссылка}+b{тут}

<a href="">Ссылка<b>тут</b></a>
```
```
p>{Ссылка }+a{тут}+{ жми}

<p>Ссылка <a href="">тут</a> жми</p>
```
```
p{Ссылка }+a{тут}+{ жми}

<p>Ссылка </p>
<a href="">тут</a> жми
```

###Группировка элементов `()`###
```
(header>ul.nav>li*3)+footer

<header>
  <ul class="nav">
    <li></li>
    <li></li>
    <li></li>
  </ul>
</header>
<footer></footer>
```

###Атрибуты###
```
td[title="Привет мир!" colspan=3]

<td title="Привет мир!" colspan="3"></td>
```

###Input, link, script `:`###
```
input:text, input:t

<input type="text" name="" id="">
```
```
link:css

<link rel="stylesheet" href="style.css">
```
```
script:src

<script src=""></script>
```

##Синтаксис `CSS`##