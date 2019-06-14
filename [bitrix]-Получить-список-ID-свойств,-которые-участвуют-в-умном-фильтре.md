Функцию можно разместить в файле init.php и вызывать в любом месте проекта
Функция возвращает массив ID свойств, у которых в настройках ИБ отмечена галочка "Показывать в умном фильтре"

```php
function getSmartFilterProperties(){
	global $DB;

	$arProps = array();

	$sql = 'SELECT bisp.PROPERTY_ID, bip.NAME FROM b_iblock_section_property bisp, b_iblock_property bip
	WHERE bisp.SMART_FILTER = "Y" AND bip.ID = bisp.PROPERTY_ID';

	$db_res = $DB->query($sql);
	while($res = $db_res->Fetch()) {
		$arProps[] = $res["PROPERTY_ID"];	
	}

	return $arProps;
}
```