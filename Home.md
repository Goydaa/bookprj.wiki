Каталог Книг — Документация проекта
📖 Оглавление
[Введение](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%B2%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5)

[Установка и запуск](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA)

[Структура проекта](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[Используемые технологии](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D0%B5-%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D0%B8)

[Руководство пользователя](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%BE-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F)

[Цели проекта](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D1%86%D0%B5%D0%BB%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

[Часто задаваемые вопросы](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D1%87%D0%B0%D1%81%D1%82%D0%BE-%D0%B7%D0%B0%D0%B4%D0%B0%D0%B2%D0%B0%D0%B5%D0%BC%D1%8B%D0%B5-%D0%B2%D0%BE%D0%BF%D1%80%D0%BE%D1%81%D1%8B)

Введение
Каталог книг — учебный проект для создания простого каталога книг с возможностью ставить лайки, дизлайки и откладывать книги для чтения позже.

Проект создан на Python с использованием Streamlit для быстрого прототипирования веб-интерфейса.

[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)

Установка и запуск
Убедитесь, что установлен Python 3.11+

Склонируйте репозиторий:

bash
Копировать
Редактировать
git clone <ссылка на ваш проект>
cd <папка проекта>
Установите зависимости:

bash
Копировать
Редактировать
pip install streamlit pandas
Запустите приложение:

bash
Копировать
Редактировать
streamlit run app.py
После запуска откроется браузер с приложением.

[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)

Структура проекта
bash
Копировать
Редактировать
├── app.py          # Основное приложение Streamlit
├── books.csv       # Таблица с книгами
├── README.md       # Описание проекта
├── .gitignore      # Игнорируемые файлы
└── venv/           # Виртуальное окружение (если есть)
[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)

Используемые технологии
Python 3.11

Streamlit — веб-фреймворк

pandas — работа с таблицами

Git/GitHub — система контроля версий

Почему выбран именно Streamlit: позволяет быстро создавать простые интерфейсы без необходимости глубокого погружения в HTML/CSS.

[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)

Руководство пользователя
Слева выбирайте режим просмотра:

Все книги

Понравившиеся

Не понравившиеся

Читать позже

В основном окне:

Просматривайте книги

Ставьте лайки/дизлайки

Добавляйте книги в "Читать позже"

Если есть понравившиеся книги, появляются рекомендации по жанрам.

[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)

Цели проекта
Практика Python

Создание веб-интерфейса для работы с книгами

Минимальный и понятный функционал

Реализация пользовательских предпочтений

Быстрая работа с файлами CSV

[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)

Часто задаваемые вопросы
Как добавить книги?
Открыть файл books.csv и дописать новые строки по примеру:

Копировать
Редактировать
Название;Автор;Жанр
Почему нет рекомендаций?
Поставьте лайк хотя бы одной книге — рекомендации появятся.

Можно ли запускать оффлайн?
Да, приложение работает локально.

[⬆ Вернуться к оглавлению](https://github.com/Goydaa/bookprj/wiki/Home/_edit#%D0%BE%D0%B3%D0%BB%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5)## # ## ### ## 