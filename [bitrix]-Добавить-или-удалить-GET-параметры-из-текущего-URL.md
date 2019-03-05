Метод GetCurPageParam объекта $APPLICATION

```php
<?= $APPLICATION->GetCurPageParam("rooms=1", array("rooms")); ?>
```

Второй параметр удаляет из УРЛ текущей страницы  GET-параметр rooms.

Первый параметр дописывает к оставщимся GET-параметрам, параметр rooms со значением 1

### Пример:
Если был открыт урл /catalog/objects/?rooms=3

То метод вернет /catalog/objects/?rooms=1

Метод можно использовать для написания филтьтра, сортировки и похожих задач

