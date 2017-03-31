# Contributors

![BeYkeRYkt_Avatar](https://avatars1.githubusercontent.com/u/2690323?s=100) 
>(BeYkeRYkt)

# Start

Код был полностью скопирован с методички Т.А. Павловской "C++. Объектно-ориентированное программирование: Практикум. — СПб.: Питер, 2006. — 265 с" с некоторыми фичами для моих нужд.

# WARNING! КОД БЫЛ СОЗДАН ПОД ЗАДАЧИ 10-17 ВАРИАНТОВ! ДЛЯ ОСТАЛЬНЫХ - ВЫКАРАБКАЙТЕСЬ САМИ! 
>(для тех кто может что-то переписать - можете использовать мой код)

# How to ?
1. Подготавливаем IDE (VisualStudio, Eclipse, etc)
2. В проекте создаем заголовочный файл '.h': your_name_fgt.h (https://gist.github.com/BeYkeRYkt/ca2b4bfe7d87058fc14aa373d66dd2a3)
3. Создаем его реализацию '.cpp': your_name_fgt.cpp (https://gist.github.com/BeYkeRYkt/dcab9d75a56c7e5fce15ccd05295898c)
4. В файле Main.cpp находим строку 'pActs[]' и добавляем туда наш "top_mlg_peremen"

Было:

>Action* pActs[] = { &show_s, &move_fig, &intersect};

Стало:

>Action* pActs[] = { &show_s, &move_fig, &intersect, &top_mlg_peremen};
5. Собираем и тестируем.
