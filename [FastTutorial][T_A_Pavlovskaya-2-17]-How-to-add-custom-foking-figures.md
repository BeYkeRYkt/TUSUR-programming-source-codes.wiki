# Contributors

![BeYkeRYkt_Avatar](https://avatars1.githubusercontent.com/u/2690323?s=100) 
>(BeYkeRYkt)

# Start

Код был полностью скопирован с методички Т.А. Павловской "C++. Объектно-ориентированное программирование: Практикум. — СПб.: Питер, 2006. — 265 с" с некоторыми фичами для моих нужд.

# WARNING! КОД БЫЛ СОЗДАН ПОД ЗАДАЧИ 10-17 ВАРИАНТОВ! ДЛЯ ОСТАЛЬНЫХ - ВЫКАРАБКАЙТЕСЬ САМИ! 
>(для тех кто может что-то переписать - можете использовать мой код)

# How to ?
1. Подготавливаем IDE (VisualStudio, Eclipse, etc)
2. В проекте создаем заголовочный файл '.h': my_focking_figure.h (https://gist.github.com/BeYkeRYkt/57218f4e0934861ae372c95eadfda26e)
3. В файле Factory.cpp находим функцию 'AddObject()' и меняем строки в блоке 'switch' с нужными подключениями наших фигур

Было:

>	switch (type){
>
>	case 1:
>
>		bf = new Triangle("Triagnle", a, b, x, y);
>
>		break;
>
>	case 2:
>
>		bf = new Tetragon("Tetragon", a, b, x, y);
>
>		break;
>
>	}

Стало:

>	switch (type){
>
>	case 1:
>
>		bf = new Triangle("Triagnle", a, b, x, y);
>
>		break;
>
>	case 2:
>
>		bf = new Tetragon("Tetragon", a, b, x, y);
>
>		break;
>
>	case 3:
>
>		bf = new my_focking_figure("OH SHIT! IT'S MY FOCKING FIGURE!", a, b, x, y);
>
>		break;
>
>	}

5. Собираем и тестируем.