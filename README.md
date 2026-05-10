## Ссылки на проект
[Чек-лист: API](https://docs.google.com/spreadsheets/d/15pe_tT-GaS_2pmyXOD1hLg55W4ZIUuDvdbj_tVdyis8/edit?gid=2006427015#gid=2006427015)

[Баг-репорты](https://docs.google.com/spreadsheets/d/15pe_tT-GaS_2pmyXOD1hLg55W4ZIUuDvdbj_tVdyis8/edit?gid=1625408878#gid=1625408878)


# Тестирование API
## Подготовка проекта
[Тестовый стенд](https://{id}.serverhub.praktikum-services.ru/)

[Документация API](https://{id}.serverhub.praktikum-services.ru/docs/)

[Методичка по работе стенда](https://code.s3.yandex.net/qa/files/server-activity-manual.pdf)


Изучить новую функциональность: 

* Работа с наборами
`POST /api/v1/kits/{id}/products` — добавление продуктов в набор

* Работа с курьерами
`POST /fast-delivery/v3.1.1/calculate-delivery.xml` — проверка возможности доставки курьерской службой «Привезём быстро» и сколько она стоит

* Работа с корзиной
  *   `GET /api/v1/orders/{id}` — получение списка продуктов в корзине
  *   `PUT /api/v1/orders/{id}` — добавление продуктов в корзину
  *   `DELETE /api/v1/orders/{id}` — удаление корзины

## Задание
1. Изучить [документацию к API](https://code.s3.yandex.net/qa/files/bac) в Apidoc
2. Спроектировать тесты в виде чек-листа, чтобы покрыть функциональность, которую передали на тестирование: она описана выше. Авторизацию проверять не нужно
3. Чек-лист поместить в гугл-таблицу
4. Протестировать API через Postman и завести баг-репорты в Google Таблицу
