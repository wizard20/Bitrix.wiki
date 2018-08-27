1. Ставим на локалке новый битрикс
2. Вытаскиваем из таблицы b_option

NAME=>admin_passwordh VALUE=>FVkQfGYUBgYtCUVcBhcECgsTAQ==
Вот как раз вот это значение VALUE ставим в действующий битрикс.

3. В файле /bitrix/modules/main/admin/define.php

define("TEMPORARY_CACHE", "ARtsfwYHb2MMdAgebRtkG2sA");

Забираем хэш и заменяем его в файле битрикса с истекшей лицензией.

4. Очищаем /bitrix/managed_cache/
Всё готово, можно продолжать работать над проектом.

