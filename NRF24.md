[[images/nrf24/nrf24l01.jpg]]

Самые простые и доступные SPI прием-передатчики для MySensors. Во избежании головняка и попоболи используйте только c **"+"** NRF24L01+

## Готовые модули NRF24 + AVR
По цене дороже чем отдельно NRF24 + AVR, зато ничего паять не надо. Обладают крайне низкой дальностью (впрочем, это относится почти ко всем нонейм NRF24-based модулям с PCB-антенной), как правило не превышающей 4-5м.

* Модуль от Great Wall

[[images/nrf24/nano-nrf.png]][](https://fr.aliexpress.com/item/32341832857.html?mb=KzOw4YmmPmpGR2M&srcSns=WhatsApp&tid=white_backgroup_101&tt=sns_WhatsApp&image=Ud61177cba0a94e9c9caa50e0dc4f1bbeU.jpg&aff_request_id=59ab81d437ff4f24a6828e135a6633c7-1589367029937-01684-_eM0Z0o&spreadType=socialShare&aff_platform=default&sk=_eM0Z0o&aff_trace_key=59ab81d437ff4f24a6828e135a6633c7-1589367029937-01684-_eM0Z0o&businessType=ProductDetail&templateId=white_backgroup_101&title=129%2C66+руб.+%7C+Совместимый+контроллер+Nano+v3.0+для+Arduino%2C+с+загрузчиком%2C+USB-драйвером+CH340%2C+16+МГц%2C+ATMEGA328P%2F168P&platform=AE&terminal_id=89e36ebe51e044ffac2d8c8dced2219c)

Особенности использования с Мусем:

```cpp
#define MY_RF24_DATARATE RF24_1MBPS
#define MY_RF24_CE_PIN  7
#define MY_RF24_CS_PIN  8
```

* Модуль от Keywish

[[images/nrf24/rf-nano.png]][](https://aliexpress.ru/item/32980796969.html?spm=a2g0s.9042311.0.0.264d33edVVx2pW)

Особенности использования с Мусем:

```cpp
#define MY_RF24_CE_PIN  10
#define MY_RF24_CS_PIN  9
```

## Магия OTA

Вообще-то OTA в Мусе довольно жалкое зрелище, как впрочем и во всех сетях предназначенных для передачи коротких пакетов данных.
*Вкратце*: гемморойно, долго, крайне не надежно.

Однако, если скетч уже в продакшене, а девайс - в ~~заднице~~ совершенно недоступном для перепрошивки по проводам месте - может оно того и стоит. 

* MYSBootloader (без флеша, зато нельзя прошивать через USB) @Andrew
  
  Прошивается через USBasp 
  [[images/nrf24/usbasp_connect.jpg]]
  
  [Попутно толковая ссылка на перепрошивку самого USBasp (китайского кривого клона) до новой версии](https://www.instructables.com/id/How-to-Update-the-Firmware-on-a-Cheap-USBasp-Clone/)

  Скачать архив с платой с [гита](https://github.com/mysensors/MySensorsBootloaderRF24/tree/development) разработчика. Содержимое файла boards.txt втавить в конец одноименного файла в c:\Program Files (x86)\Arduino\hardware\arduino\avr\ или в
  c:\Users\\*ИмяПользователя*\AppData\Local\Arduino15\packages\arduino\hardware\avr\1.8.2\ (зависит от версии Arduino IDE)
  В той же папке, зайти в подпапку bootloaders и создать там папку MySensors. Перекинуть все файлы *.hex из hex/ скачаного архива в созданную папку. 
  
  В Arduino IDE должно после перезагрузки стать так [[images/nrf24/ota_arduinoide.png]]
