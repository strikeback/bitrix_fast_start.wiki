Функция выбирает все значения свойства элемента инфоблока типа Список
Функция принимает два входных параметра:
1. ID инфоблока
2. Символьный код свойства элемента инфоблока 

`function getProperties($iblockId, $propertyCode) {`
  `CModule::IncludeModule("iblock");`
  `$property_enums = CIBlockPropertyEnum::GetList(`
                  `Array("DEF" => "DESC", "SORT" => "ASC"), Array(`
              `"IBLOCK_ID" => $iblockId,`
              `"CODE" => $propertyCode)`
  `);`
  `$arResult = array();`
  `while ($enum_fields = $property_enums->GetNext()) {`
    `$arResult[$enum_fields["XML_ID"]] = $enum_fields;`
  `}`
  `return $arResult;`
`}`
