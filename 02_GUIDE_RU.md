# [ГАЙД / РЕШЕНО] Оживление Bose Sport Earbuds (красно-белое мигание) принудительной перепрошивкой 2.0.7 по USB

> **⚠️ ВАЖНО — ПРОЧИТАЙ СНАЧАЛА:**
> **Делать это МОЖНО ТОЛЬКО ПОСЛЕ ЗАМЕНЫ БАТАРЕЕК (в обоих наушниках — Varta CP1254 — И в зарядном кейсе)!**
> Если аккумуляторы дохлые или просевшие, прошивка оборвётся или окончательно окирпичит устройство. Перед стартом убедись, что на новых банках в ушах ~3.7–3.8 В и аккумулятор кейса исправен.

Если твои **Bose Sport Earbuds** (`USB PID 0x402D`, кодовое имя `revel`) после замены батареек продолжают **мигать красно-белым**, а `btu.bose.com` кидает на заглушку `/device/na-ota-page` («установлена актуальная версия 2.0.7») и не даёт шиться по USB — их можно принудительно перепрошить официальной подписанной прошивкой `2.0.7` и снять блокировку.

---

## Что понадобится
- **Заменённые аккумуляторы (оба наушника CP1254 + аккумулятор кейса)** и чистые контакты.
- ПК на Windows + **USB дата-кабель** (не только зарядный).
- Установленный **Bose Updater** с `https://btu.bose.com`.
- **Fiddler Classic** (бесплатный): `https://www.telerik.com/fiddler/fiddler-classic`

---

## Шаг 1. Создай файл `index.xml`

Сохрани этот текст в файл `index.xml` (например, `C:\bose_revel\index.xml`):

```xml
<INDEX REVISION="01.00.00">
    <DEVICE ID="0x402D" PRODUCTNAME="Earbuds 500" USE_CLOUD="0">
        <HARDWARE REVISION="01.00.00">
            <RELEASE HTTPHOST="downloads.bose.com" LANGUAGES="en-us,es-mx,de,it,fr,zh-cn,nl,ja,pt-br,ru,pl" REVISION="2.0.8-fb87694" URLPATH="/ced/bose_music_china/revel/">
                <IMAGE CRC="0x3A15D305" FILENAME="revel_2x1_rom_spin_encrypted_prod_2.0.7-fb87694.bin" LENGTH="6144812" NOFORCE="0" REVISION="2.0.8-fb87694" SUBID="0"/>
            </RELEASE>
        </HARDWARE>
    </DEVICE>
</INDEX>
```

*Почему это работает:* глобальный `index.xml` Bose отдаёт `USE_CLOUD="4"` (блокируя прошивку по USB). Мы ставим `USE_CLOUD="0"`, `NOFORCE="0"`, реальные `LENGTH="6144812"` и `CRC="0x3A15D305"` официального подписанного образа `2.0.7` с сервера Bose и подменяем номер версии на `2.0.8-fb87694`, чтобы разблокировать страницу прошивки `echo1-device-page`.

---

## Шаг 2. Настрой Fiddler Classic

1. Открой **Fiddler Classic** → **Tools → Options → HTTPS**:
   - Поставь галочки **`Capture HTTPS CONNECTs`** и **`Decrypt HTTPS traffic`**.
   - Подтверди установку локального корневого сертификата Fiddler.
2. Перейди на вкладку **AutoResponder** справа:
   - Поставь галочки **`Enable rules`** и **`Unmatched requests passthrough`**.
   - Нажми **`Add Rule`**:
     - Верхнее поле (без `EXACT:`): `/ced/revel/index.xml`
     - Нижнее поле: **`Find a file...`** → укажи свой `index.xml`.
   - Нажми **`Save`**.

---

## Шаг 3. Прошивка по USB

1. **Полностью закрой Bose Updater** (ПКМ в трее → Выход) и запусти заново.
2. Подключи кейс с плотно вставленными вкладышами (крышка закрыта) по USB.
3. Открой **`https://btu.bose.com`**.
   - Откроется `btu.bose.com/device/echo1-device-page` с зелёной кнопкой **`Update Now` (Version 2.0.8)**.
4. Нажми **`Update Now`** и **НЕ трогай кабель ~30–35 минут** (~27 мин передача + ~5 мин DFU и перезагрузка). Ход процесса можно смотреть в `%TEMP%\BoseUpdater.log`.

---

## Шаг 4. «Update failed» в самом конце — это УСПЕХ!

После завершения DFU и перезагрузки наушников сайт покажет **«Update failed»**.
В `%TEMP%\BoseUpdater.log` будет строка:
`Expecting version to be 2.0.8, read 2.0.7`

Это **абсолютно нормально** — мы подменили номер версии на `2.0.8`, чтобы залить официальную `2.0.7`. Красно-белая блокировка снята, наушники снова работают!

---

## Шаг 5. Уборка за собой
Закрой Fiddler Classic и удали его временный сертификат: **Tools → Options → HTTPS → Actions → Reset All Certificates**.
