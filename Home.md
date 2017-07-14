# Laser Tank

## Описание

Лазертаг для малых самоходных лазерных установок.

## Статьи

* [[Технологии и оборудование|tools]]
* [[Описание файлов|files]]
* [[LaserTank API|api]]
* [[Команды|commands]]
* [[Приложение для Android|app]]

***

## Технологии и оборудование

* [Arduino Uno](https://store.arduino.cc/arduino-uno-rev3) — управление танком
* [Arduino IDE](https://www.arduino.cc/en/Main/Software#download) — редактирование, сборка и загрузка программы (скетча) для Arduino (Windows, Linux, MacOS)
* [Arturo](https://github.com/scottdarch/Arturo) — сборка и загрузка программы (скетча) для Arduino (Linux)
* [MIT App Inventor 2](http://appinventor.mit.edu/explore/) — создание и тестирование приложения для Android
* …

## Файлы

* [`lib/LaserTank/`](https://github.com/vpsu/LaserTank/blob/master/lib/LaserTank) — библиотека для Arduino
    * [`LaserTank.h`](https://github.com/vpsu/LaserTank/blob/master/lib/LaserTank/LaserTank.h) — заголовочный файл
    * [`LaserTank.cpp`](https://github.com/vpsu/LaserTank/blob/master/lib/LaserTank/LaserTank.cpp) — класс [[LaserTank|class_LaserTank]]
    * [`Turret.cpp`](https://github.com/vpsu/LaserTank/blob/master/lib/LaserTank/Turret.cpp) — класс [[Turret|class_Turret]]
    * [`keywords.txt`](https://github.com/vpsu/LaserTank/blob/master/lib/LaserTank/keywords.txt) — ключевые слова для [Arduino IDE](https://www.arduino.cc/en/Main/Software#download)
* [`lib/Servo/`](https://github.com/vpsu/LaserTank/blob/master/lib/Servo) — библиотека [Servo](https://github.com/arduino-libraries/Servo) для работы с серводвигателями и шаговыми двигателями
* [`src/LaserTank/`](https://github.com/vpsu/LaserTank/blob/master/src/LaserTank)
    * [`LaserTank.ino`](https://github.com/vpsu/LaserTank/blob/master/src/LaserTank/LaserTank.ino) — скетч для Arduino Uno
* [`android/`](https://github.com/vpsu/LaserTank/blob/master/android) — приложение для смартфона Android
    * [`LaserTank.aia`](https://github.com/vpsu/LaserTank/blob/master/android/LaserTank.aia) — проект [MIT App Inventor 2](http://appinventor.mit.edu/)
* [`README.md`](https://github.com/vpsu/LaserTank/blob/master/README.md) — описание проекта

## Команды

* `w` — двигать танк вперёд;
* `s` — двигать танк назад;
* `a` — повернуть танк влево;
* `d` — повернуть танк вправо;
* `x` — остановить танк;
* `8` — повернуть турель вверх;
* `2` — повернуть турель вниз;
* `4` — повернуть турель влево;
* `6` — повернуть турель вправо;
* `0` — повернуть турель в исходную позицию;
* `5` — огонь;
* `M` — передать максимальное число жизней (1-byte unsigned integer);
* `H` — передать оставшееся число жизней (текущее «здоровье») (1-byte unsigned integer);
* `N` — передать название танка ('\n'-terminated string);
* `/` — передать позицию турели — 2 угла в градусах (2 1-byte unsigned integers);
* `*` — имитировать попадание в танк;
* `r` — восстановить «здоровье»;
* `n` — принять новое название и переименовать танк ('\n'-terminated string).