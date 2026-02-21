# Автотесты UI Stellar Burgers

Тесты веб-приложения [Stellar Burgers](https://stellarburgers.education-services.ru/) с паттерном **Page Object**, запуск в **Chrome** и **Firefox**, отчёт **Allure**.

## Установка

```bash
cd C:\Users\222\Desktop\DIplom\Diplom_3
pip install -r requirements.txt
```

## Запуск тестов

На машине должны быть установлены **Chrome** и **Firefox** (для полного прогона по заданию).

- По умолчанию тесты запускаются **дважды** (параметр `driver`: Chrome и Firefox):

```bash
pytest -v --alluredir=allure-results
```

- Только в Chrome (один браузер):

```bash
pytest -v --alluredir=allure-results -k "Chrome"
```

- Только в Firefox:

```bash
pytest -v --alluredir=allure-results -k "Firefox"
```

- В средах без дисплея (CI, удалённый запуск) можно включить headless:

```bash
set HEADLESS=1
pytest -v --alluredir=allure-results
```

## Отчёт Allure

```bash
allure serve allure-results
```

или

```bash
allure generate allure-results -o allure-report --clean
allure open allure-report
```

## Структура (Page Object)

- **pages/base_page.py** — базовый класс (open, wait_visible, wait_clickable, click).
- **pages/main_page.py** — главная (Конструктор):
  - ссылки «Конструктор» и «Лента заказов»;
  - карточка ингредиента, счётчик на карточке, модальное окно и кнопка закрытия;
  - зона сбора бургера для drag-and-drop.
- **pages/order_feed_page.py** — страница «Лента заказов»:
  - блоки «Выполнено за всё время» и «Выполнено за сегодня» (числа);
  - блок «В работе» и проверка номера заказа в нём.

## Покрытие тестами

**Основная функциональность**

- Переход по клику на «Конструктор».
- Переход по клику на «Лента заказов».
- При клике на ингредиент открывается модальное окно с деталями.
- Модальное окно закрывается по клику на крестик.
- При добавлении ингредиента в заказ счётчик этого ингредиента увеличивается.

**Лента заказов**

- При создании нового заказа счётчик «Выполнено за всё время» увеличивается.
- При создании нового заказа счётчик «Выполнено за сегодня» увеличивается.
- После оформления заказа его номер появляется в разделе «В работе» (заказ создаётся через API).

## Стек

- Python 3, pytest, Selenium, webdriver-manager, allure-pytest, requests (для создания заказа в тестах ленты).
