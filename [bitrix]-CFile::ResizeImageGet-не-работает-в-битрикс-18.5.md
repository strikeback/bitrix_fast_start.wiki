Если при попытке ресайза картинок, картинки сохраняются в resize_cache с исходными размерами, то проблема может быть в следующем:

/bitrix/modules/main/classes/general
Метод ResizeImageFile

Найти кусок кода

`$hLock = $io->OpenFile($sourceFile, "r+");`
    `if ($hLock) {`
      `flock($hLock, LOCK_EX);`
      `if ($io->FileExists($destinationFile)) {`
        `CFile::ScaleImage($arSourceFileSizeTmp[0], $arSourceFileSizeTmp[1], $arSize, $resizeType, $bNeedCreatePicture, $arSourceSize, $arDestinationSize);`
        `$arDestinationSizeTmp = CFile::GetImageSize($destinationFile);`
        `if (`
                `is_array($arDestinationSizeTmp) && $arDestinationSizeTmp[0] == $arDestinationSize["width"] && $arDestinationSizeTmp[1] == $arDestinationSize["height"]`
        `) {`
          `flock($hLock, LOCK_UN);`
          `fclose($hLock);`
          `return true;`
        `}`
      `}`
    `}`

Перед последней закрывающей скобкой добавить строчку fclose($hLock);

Итог:
`$hLock = $io->OpenFile($sourceFile, "r+");`
    `if ($hLock) {`
      `flock($hLock, LOCK_EX);`
      `if ($io->FileExists($destinationFile)) {`
        `CFile::ScaleImage($arSourceFileSizeTmp[0], $arSourceFileSizeTmp[1], $arSize, $resizeType, $bNeedCreatePicture, $arSourceSize, $arDestinationSize);`
        `$arDestinationSizeTmp = CFile::GetImageSize($destinationFile);`
        `if (`
                `is_array($arDestinationSizeTmp) && $arDestinationSizeTmp[0] == $arDestinationSize["width"] && $arDestinationSizeTmp[1] == $arDestinationSize["height"]`
        `) {`
          `flock($hLock, LOCK_UN);`
          `fclose($hLock);`
          `return true;`
        `}`
      `}`
      `fclose($hLock);`
    `}`


