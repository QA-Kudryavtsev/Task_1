# Task_1
1 3адание дипломной работы автоматизация на Python
Тестируемое приложение -  веб-приложение Stellar Burgers(https://stellarburgers.education-services.ru/) 

Юнит-тесты, покрывающие классы `Bun`, `Burger`, `Ingredient`, `Database`
Процент покрытия 100%

- `praktikum` - пакет, содержащий код программы
- `tests` - пакет, содержащий тесты, разделенные по классам. Например, `bun_test.py`, `burger_test.py` и т.д.

Установка зависимостей:
pip3 install -r requirements.txt

Запуск всех тестов с allure отчётом:
pytest tests/ --alluredir=allure_results

