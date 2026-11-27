# 🌈 Ambilight Bridge

Подсветка, которая повторяет цвета изображения на экране. Работает с **ESP32 / ESP32-S3** и адресной светодиодной лентой **WS2812B**.

## ⬇️ СКАЧАТЬ

| Устройство | Скачать | Что это |
|---|---|---|
| 📱 **Android / Android TV / Google TV** | **[📥 СКАЧАТЬ APK](https://github.com/tim2012nov-code/Ambilight-soft/releases/download/1.0_Android/AmbilightBridge-Android-v1.0.0.apk)** | Приложение для телефона, планшета и совместимых Android-телевизоров |
| 💻 **Windows** | **[📥 СКАЧАТЬ УСТАНОВЩИК](https://github.com/tim2012nov-code/Ambilight-soft/releases/download/v25/AmbilightSetup.exe)** | Настройка моста, COM-порта ESP32 и параметров HyperHDR |
| 🧰 Windows v25 | [Дополнительный архив](https://github.com/tim2012nov-code/Ambilight-soft/releases/download/v25/ambilight_bridge_v25_controls.zip) | Дополнительные файлы управления |

[Все версии и обновления](https://github.com/tim2012nov-code/Ambilight-soft/releases) · [Контрольные суммы Android APK](https://github.com/tim2012nov-code/Ambilight-soft/releases/download/1.0_Android/SHA256SUMS-AmbilightBridge.txt)

## 📸 Как это выглядит

<img width="1200" height="1600" alt="0-02-05-4161a11cee58ecd2a206c219d40ca19233900cb8cba1fbd06f15e450f3078532_28f221eecaff1229" src="https://github.com/user-attachments/assets/7f91b693-acba-4382-a58b-7868d2161344" />
<img width="1600" height="1200" alt="0-02-05-3a315d5bb64720219e52fe43616b2f445eb621cc28929651facb6ef05ede977e_47e413af8e075b8c" src="https://github.com/user-attachments/assets/0a31fbea-029a-449d-a372-b2a6a1d271a7" />
<img width="1200" height="1600" alt="0-02-05-18b95e64f7780466a6a6a8c9a43b884f091c9d68afb90b02edaf81107eaf3f6d_e21733f571df7b30" src="https://github.com/user-attachments/assets/a1dc81e9-57cf-4529-907f-0036ff62e90a" />
<img width="738" height="1599" alt="0-02-05-61c04825b73cdd56417d72ba0867969e882ecbe0d4f8dce88a47d31f60cd965a_dc156f73965e44d8" src="https://github.com/user-attachments/assets/035d9c43-5cc0-4800-8298-ec38db280dea" />
<img width="960" height="820" alt="87461b1d-a1ab-4446-add1-48051b135abe" src="https://github.com/user-attachments/assets/3cf8656b-8b7a-41e9-89a8-4623468a679c" />


## 🚀 Как запустить

1. Подключи ESP32 к телефону или ТВ через USB.
2. Установи приложение и выбери подключённую плату.
3. Разреши захват экрана и запусти службу.
4. Выбери режим **«Экран»**. Подсветка будет повторять цвета изображения.

Для работы нужны ESP32-S3 (или совместимая ESP32), WS2812B и правильное подключение питания светодиодной ленты.

## 📱 Android — версия 1.0.0

- Захват изображения с экрана устройства.
- Передача кадров на ESP32 через USB.
- Настройка цвета, гаммы, яркости, насыщенности и ограничения мощности.
- Режимы «Экран», «Цвет», «Радуга», «Тест» и «Выкл».
- Работа службы захвата в фоне.

Приложение предназначено для Android-телефонов и планшетов, а также для **совместимых Android TV / Google TV**. На телевизоре необходима поддержка USB host/OTG и системного разрешения на захват экрана. Возможности USB и захвата экрана зависят от модели ТВ.

## 💻 Windows — версия 25

- Управление шестью параметрами изображения и подсветки.
- Выбор физического COM-порта ESP32.
- Поиск подключённой платы и применение порта без перезапуска HyperHDR.
- Безопасное применение изменённых настроек и сброс к исходным значениям.
- Исправления значков в системном трее и восстановления записи удаления программы.

## 🔌 Что понадобится

- ESP32 или ESP32-S3.
- Адресная светодиодная лента WS2812B.
- Подходящий блок питания для ленты.
- Android-устройство или Windows-ПК для управления.

**Важно:** не подключай питание мощной светодиодной ленты напрямую к USB телефона или ESP32. Для ленты нужен отдельный блок питания с общей землёй.

## 🆘 Нужна помощь?

[Сообщить об ошибке или задать вопрос](https://github.com/tim2012nov-code/Ambilight-soft/issues) · [Посмотреть все релизы](https://github.com/tim2012nov-code/Ambilight-soft/releases)
