# picture-service

Сервис хранения и раздачи изображений автодеталей для ABCP. Базовый URL:

```
https://api.sixthgearshop.ru/realms/abcppic
```

Ответы и изображения доступны только по HTTPS.

## 1. Поиск изображений по бренду/артикулу

### `POST /realms/abcppic/multifinderbrands`

Принимает `application/json` или `application/x-www-form-urlencoded`. Поддерживает пакетную обработку (до ~2 МБ тела).

#### JSON

```json
[
  { "brand": "febi", "article": "01089" },
  { "brand": "Knecht/Mahle", "article": "00856N1", "isPreview": true }
]
```

#### form-urlencoded

Поля передаются массивами (индексы попарно) или скалярами:

```
brand[]=febi&article[]=01089&isPreview[]=true
brand[]=knecht&article[]=00856n1
```

#### Ответ — `200 OK`

```json
[{"url":"https:\/\/api.sixthgearshop.ru\/realms\/abcppic\/febi\/01089.jpg"}]
```

- `url` — прямая ссылка на картинку; при `isPreview: true` — на миниатюру (`.../febi/_thumb/01089.jpg`).
- Если картинок несколько: `01089.jpg`, `01089_1.jpg`, `01089_2.jpg` — возвращаются все, отсортированы по номеру.

#### Ошибки

| Код | Тело | Причина |
|---|---|---|
| `400` | `{"error":"expected JSON array"}` | не массив JSON |
| `400` | `{"error":"brand must be a string"}` / `{"error":"article must be a string"}` | пустой или не строковый бренд/артикул |

## 2. Прямой доступ к изображениям

```
GET https://api.sixthgearshop.ru/realms/abcppic/{brand}/{article}.jpg
GET https://api.sixthgearshop.ru/realms/abcppic/{brand}/_thumb/{article}.jpg   // миниатюра 300px
```

- Заголовки ответа: `Cache-Control: public, max-age=31536000, immutable` — картинки можно кэшировать бессрочно.
- Миниатюры — те же имена файлов в подкаталоге `_thumb`.
- Бренд со слэшем (`knecht/mahle/00856n1.jpg`) автоматически получает `301` на `knecht-mahle/00856n1.jpg` — клиенты обязаны переходить по редиректу.
