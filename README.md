# Diplom_3 — UI-автотесты «Stellar Burgers»

Третья часть дипломного проекта Яндекс Практикума: UI-автотесты сайта [Stellar Burgers](https://stellarburgers.education-services.ru) в Chrome и Firefox.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-FF6B00?style=flat-square)

## Что покрыто

- **Конструктор:** переходы «Конструктор» и «Лента заказов», модальное окно ингредиента, счётчик ингредиента, оформление заказа
- **Лента заказов:** модальное окно заказа, заказы пользователя в ленте, счётчики «за всё время» и «за сегодня», заказ в списке «В работе»
- **Восстановление пароля:** переход на страницу, ввод почты, кнопка показать/скрыть пароль
- **Личный кабинет:** переход в профиль и историю заказов, выход из аккаунта

Каждый тест запускается в двух браузерах (параметризованная фикстура). Тестовые пользователи создаются и удаляются через API.

## Структура

```
pages/      Page Object, вся работа с драйвером и ожиданиями
locators/   локаторы по страницам
helpers/    создание пользователя через API, логин
config/     URL и утилиты
tests/      тесты без прямых вызовов driver
```

## Запуск

```bash
pip install -r requirements.txt
pytest                                  # Chrome и Firefox, результаты в allure-results/
allure serve allure-results
```
