<p align="center">
  <img src="assets/github/banner.png" alt="Quadro — VPN-клиент на Xray для Android и Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/n1lesoff/Quadro/releases/latest"><img src="https://img.shields.io/github/v/release/n1lesoff/Quadro?style=for-the-badge&label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=2F7BFF&labelColor=0A0E26" alt="Последняя версия"></a>
  <a href="https://github.com/n1lesoff/Quadro/releases"><img src="https://img.shields.io/github/downloads/n1lesoff/Quadro/total?style=for-the-badge&label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&color=9B4DFF&labelColor=0A0E26" alt="Скачивания"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-1FD1FF?style=for-the-badge&logo=android&logoColor=white&labelColor=0A0E26" alt="Android 10+">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1FD1FF?style=for-the-badge&logo=windows&logoColor=white&labelColor=0A0E26" alt="Windows 10/11">
</p>

<p align="center">
  <b>Простой VPN-клиент на Xray.</b> Вставил ссылку — нажал кнопку — работает.<br>
  Без сотни настроек, с понятными ошибками и автообновлением.
</p>

<p align="center">
  <a href="https://n1lesoff.github.io/Quadro/">Сайт</a> ·
  <a href="https://github.com/n1lesoff/Quadro/releases/latest">Скачать</a> ·
  <a href="#-возможности">Возможности</a>
</p>

---

## ⬇️ Скачать

| Платформа | Файл | Как поставить |
|---|---|---|
| **Android** 10+ | `quadro-arm64-v8a-release-<версия>.apk` | Скачай APK и открой. Если телефон старый или не знаешь, какой нужен, бери `armeabi-v7a`. |
| **Windows** 10 / 11 | `Quadro-Setup-<версия>.exe` | Запусти установщик. Права администратора не нужны. |

Все файлы лежат в [последнем релизе](https://github.com/n1lesoff/Quadro/releases/latest). Дальше Quadro обновляется сам: когда выходит новая версия, появится окно «Доступно обновление».

## 📱 Android

<table>
  <tr>
    <td width="25%"><img src="assets/github/android-home.png" alt="Главная: подключение одной кнопкой"></td>
    <td width="25%"><img src="assets/github/android-configs.png" alt="Конфиги и подписки"></td>
    <td width="25%"><img src="assets/github/android-settings.png" alt="Настройки"></td>
    <td width="25%"><img src="assets/github/android-update.png" alt="Окно обновления"></td>
  </tr>
  <tr>
    <td align="center"><b>Главная</b><br><sub>Одна кнопка и трафик</sub></td>
    <td align="center"><b>Конфиги</b><br><sub>Подписки, срок, пинг</sub></td>
    <td align="center"><b>Настройки</b><br><sub>Тема, акцент, копия</sub></td>
    <td align="center"><b>Обновления</b><br><sub>Окно о новой версии</sub></td>
  </tr>
</table>

## 🖥 Windows

<table>
  <tr>
    <td width="50%"><img src="assets/github/pc-home.png" alt="Главная: подключение одной кнопкой, скорость и задержка"></td>
    <td width="50%"><img src="assets/github/pc-servers.png" alt="Серверы и подписки: пинг, поиск, авто-выбор лучшего"></td>
  </tr>
  <tr>
    <td align="center"><b>Главная</b><br><sub>Одна кнопка, скорость, задержка, трафик за день</sub></td>
    <td align="center"><b>Серверы</b><br><sub>Подписки, пинг, поиск, авто-выбор быстрого сервера</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/github/pc-routing.png" alt="Маршрутизация: сплит-туннелирование по программам и сайтам"></td>
    <td width="50%"><img src="assets/github/pc-settings.png" alt="Настройки"></td>
  </tr>
  <tr>
    <td align="center"><b>Маршрутизация</b><br><sub>Какие программы и сайты идут через VPN, а какие напрямую</sub></td>
    <td align="center"><b>Настройки</b><br><sub>Автозапуск, трей, обновления, HWID</sub></td>
  </tr>
</table>

## ✨ Возможности

### Подключение
- Протоколы **VLESS** (Reality, xHTTP, WebSocket, gRPC), **VMess**, **Trojan**, **Shadowsocks**, **Hysteria2**
- Шифрование **TLS** и **Reality**, включая post-quantum ML-DSA-65
- Реальный пинг: проверка идёт через сам сервер, а не простым TCP-подключением
- Понятные ошибки: вместо логов xray пишется, что случилось и что сделать

### Подписки
- Автообновление по расписанию, срок, остаток трафика и предупреждения, когда подписка заканчивается
- **HWID отдельно для каждой подписки**: у одной провайдера включён, у другой выключен
- В панели провайдера устройство видно аккуратно: «Android 15», «Quadro 1.8.3», модель телефона
- Авто-выбор самого быстрого сервера подписки

### Маршрутизация
- Российские сайты и IP напрямую, свои списки «всегда напрямую» и «всегда через VPN»
- Блокировка рекламы
- Сплит-туннелирование по приложениям (Android) и по программам (Windows, режим TUN)

### Android
- TUN — через VPN идёт весь телефон, или режим «только прокси» (SOCKS5)
- Kill switch, автоподключение, переподключение при смене Wi-Fi ↔ LTE
- Виджет на рабочий стол и плитка в шторке
- QR-код: добавить сервер камерой или поделиться им
- Резервная копия всех настроек в один файл

### Windows
- **Системный прокси** без прав администратора или **TUN** для всего трафика, включая игры
- Работает из трея: закрыл окно — VPN продолжает работать
- Уведомления Windows о подписке и новых версиях
- Ссылки `quadro://` открываются сразу в приложении

<details>
<summary><b>📌 О проекте</b></summary>

<br>

Quadro — личный некоммерческий проект **N1les**. Главная цель — простота: не комбайн для гиков с сотней настроек, а удобный «человеческий» интерфейс для VPN.

Клиент развивается по мере необходимости: код допиливается, когда автор сам сталкивается с багами или нюансами.

- **Приоритеты:** проект собирает базовый функционал, поэтому минорные баги правятся в последнюю очередь.
- **Releases:** стабильные сборки, которые автор уже обкатал на себе.
- **Pre-releases:** версии в активной разработке, всё может меняться и ломаться.

</details>

## 🔧 Как это устроено

```
Android, TUN:     [Приложения] → [TUN] → [teapod-tun2socks] → [SOCKS5 127.0.0.1] → [xray-core] → [Сервер]
Android, прокси:  [Приложение] → [SOCKS5 127.0.0.1] → [xray-core] → [Сервер]
Windows, прокси:  [Программы] → [системный прокси] → [xray.exe] → [Сервер]
Windows, TUN:     [Все программы] → [sing-box TUN] → [xray.exe] → [Сервер]
```

- **xray-core** — ядро маршрутизации (XTLS/Xray-core)
- **teapod-tun2socks** — мост между TUN-интерфейсом и SOCKS5 (Android)
- **sing-box** — виртуальный адаптер TUN (Windows)

Подписки запрашиваются с User-Agent `Quadro <версия>`. HWID, если он включён для подписки, уходит в заголовках `X-Hwid`, `X-Device-Os`, `X-Ver-Os`, `X-Device-Model`. На Windows ID — это хеш от MachineGuid, сам GUID наружу не уходит.

## 📄 Лицензии и благодарности

Quadro — разработчик **N1les**. Проект основан на кодовой базе open-source клиента TeapodStream (Wendor).

- [Xray-core](https://github.com/XTLS/Xray-core) — MPL-2.0
- [teapod-core / teapod-tun2socks](https://github.com/Wendor/teapod-core) — MIT
- [sing-box](https://github.com/SagerNet/sing-box) — GPL-3.0
- [v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) — геобазы
- Шрифты [Manrope](https://github.com/sharanda/manrope) и [Unbounded](https://github.com/googlefonts/unbounded) — OFL
