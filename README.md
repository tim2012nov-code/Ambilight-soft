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

<table>
  <tr>
    <td align="center" valign="middle">
      <img width="245" alt="Светодиодная лента за монитором" src="https://github.com/user-attachments/assets/0a31fbea-029a-449d-a372-b2a6a1d271a7" />
    </td>
    <td align="center" valign="middle">
      <img width="185" alt="Подсветка монитора с Ambilight Bridge" src="https://github.com/user-attachments/assets/7f91b693-acba-4382-a58b-7868d2161344" />
    </td>
  </tr>
</table>
<table>
  <tr>
    <td align="center" valign="middle">
      <img width="185" alt="Экран аппаратного контроллера" src="https://github.com/user-attachments/assets/a1dc81e9-57cf-4529-907f-0036ff62e90a" />
    </td>
    <td align="center" valign="middle">
      <img width="245" alt="Программа Ambilight Bridge для Windows" src="https://github.com/user-attachments/assets/3cf8656b-8b7a-41e9-89a8-4623468a679c" />
    </td>
    <td align="center" valign="middle">
      <img width="112" alt="Мобильное приложение Ambilight Bridge" src="https://github.com/user-attachments/assets/035d9c43-5cc0-4800-8298-ec38db280dea" />
    </td>
  </tr>
</table>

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
