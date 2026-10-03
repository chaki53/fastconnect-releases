<div align="center">

**Русский** · [English](README.en.md)

<img src="https://raw.githubusercontent.com/chaki53/fastconnect/main/assets/logo.png" width="110" alt="FastConnect"/>

# FastConnect для Android

**Защищённое соединение на телефоне, планшете и Android TV**

[![Версия](https://img.shields.io/github/v/release/chaki53/fastconnect-releases?style=for-the-badge&color=0A84FF&label=Версия)](https://github.com/chaki53/fastconnect-releases/releases/latest)
[![Загрузки](https://img.shields.io/github/downloads/chaki53/fastconnect-releases/total?style=for-the-badge&color=34C759&label=Загрузки)](https://github.com/chaki53/fastconnect-releases/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/chaki53/fastconnect-releases/releases/latest)

### [📥 Скачать FastConnect](https://github.com/chaki53/fastconnect-releases/releases/latest/download/FastConnect-universal.apk)

<sub>Подходит для любого телефона, планшета и телевизора на Android 7.0 и новее</sub>

</div>

---

## 📦 Какой файл скачать

В каждом [релизе](https://github.com/chaki53/fastconnect-releases/releases/latest) несколько файлов — это одно и то же приложение, собранное под разные процессоры.

| Файл | Для чего | Размер |
|---|---|---|
| 🟢 **`FastConnect-universal.apk`** | **Подходит всем** — если не знаете, что выбрать | ~62 МБ |
| `FastConnect_X.Y.Z_arm64-v8a.apk` | Телефоны и ТВ-приставки 2017 года и новее — файл меньше | ~25 МБ |
| `FastConnect_X.Y.Z_armeabi-v7a.apk` | Старые телефоны и недорогие телевизоры | ~25 МБ |

`FastConnect-universal.apk` и `FastConnect_X.Y.Z_universal.apk` — один и тот же файл: первый всегда называется одинаково, чтобы ссылка на него не менялась.

## 🚀 Установка

1. Скачайте APK и откройте его.
2. Если Android попросит — разрешите установку из этого источника.
3. Войдите через Telegram или e-mail. Серверы подтянутся сами.
4. Нажмите кнопку подключения. Первые 3 дня — бесплатно.

> 🔄 Обновления приходят прямо в приложение — один раз установили, дальше ничего скачивать вручную не нужно.

### 📺 Android TV

Поставьте тот же APK на телевизор или приставку (через флешку, «Отправить файлы на ТВ» или браузер). Для входа наведите камеру телефона на QR-код на экране и подтвердите вход — или введите 6-значный код из бота или личного кабинета.

## ✨ Возможности

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Подключение
- Автовыбор быстрого рабочего сервера и переключение при сбое
- Само восстанавливает связь после пропажи интернета и смены сети
- Отдельный сервер для мобильного интернета
- Плитка в шторке уведомлений и автозапуск при включении телефона

</td>
<td width="50%" valign="top">

### 🌍 Серверы
- Германия, Финляндия, Польша, Казахстан, Россия
- Без лимита трафика и искусственного замедления
- Протокол VLESS
- Пинг до каждого сервера прямо в списке

</td>
</tr>
<tr>
<td valign="top">

### ⚙️ Настройка
- Приложения «мимо VPN» — например, банки и госуслуги
- Блокировка рекламы и трекеров
- Один аккаунт на всех устройствах
- Вход через Telegram или e-mail

</td>
<td valign="top">

### 🛡 Безопасность и поддержка
- PIN-код и вход по отпечатку
- Минимум разрешений Android
- Журналы посещений не ведутся
- Поддержка прямо в приложении

</td>
</tr>
</table>

## 🔄 Что нового

Полная история — на странице [Releases](https://github.com/chaki53/fastconnect-releases/releases).

- **3.6.26** — сервер для мобильного интернета держит соединение и с включённым автовыбором; при уходе с Wi-Fi на мобильный интернет связь возвращается за полминуты.
- **3.6.25** — связь восстанавливается сама, если интернет пропал или соединение «зависло»; один переключатель «Автовыбор сервера»; снова работает плитка в шторке.
- **3.6.24** — стабильнее на мобильном интернете: без лишних переподключений, звонки и загрузки не прерываются.
- **3.6.23** — вход на телевизоре по QR-коду с камеры телефона, в том числе с iPhone.
- **3.6.21–3.6.22** — стабильнее при переходе между Wi-Fi и мобильной сетью и на домашнем Wi-Fi.

## 📋 Требования

- Android 7.0 и новее — телефон, планшет или Android TV
- ~150 МБ свободного места

## ❓ Вопросы

<details>
<summary><b>Какой файл выбрать?</b></summary>

`FastConnect-universal.apk` — он работает везде. Если хочется файл поменьше и телефон не старше 2017 года — `arm64-v8a`.
</details>

<details>
<summary><b>Android предупреждает об установке из неизвестного источника</b></summary>

Это нормально для приложений не из Google Play. Разрешите установку в появившемся окне — потом разрешение можно выключить.
</details>

<details>
<summary><b>Как убедиться, что APK настоящий?</b></summary>

Скачивайте только отсюда, с сайта [getfastconnect.ru](https://getfastconnect.ru/?utm_source=github&utm_medium=readme&utm_campaign=android) или из бота. Все версии подписаны одним ключом — Android не даст поставить поддельное обновление поверх настоящего приложения. Отпечаток сертификата (SHA-256):

```
b3a30e5f5e5041abadfb6517bbb6596eba65a397954066b578cd462133fb5207
```
</details>

<details>
<summary><b>Не подключается — что делать?</b></summary>

1. Проверьте срок подписки в боте или личном кабинете.
2. Включите «Автовыбор сервера» или выберите другую страну.
3. Проверьте, не исчерпан ли лимит устройств (Аккаунт → Устройства).
4. Напишите в поддержку прямо из приложения.
</details>

---

<div align="center">

**Нужна помощь?** [Поддержка в Telegram](https://t.me/VpnFast_group) · [Новости](https://t.me/vpnfast_news) · [Telegram-бот](https://t.me/vipnfast_bot?start=github_android) · [Версия для Windows](https://github.com/chaki53/fastconnect-pc-releases)

<sub>© FastConnect</sub>

</div>
