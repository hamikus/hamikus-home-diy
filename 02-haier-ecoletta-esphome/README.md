# DIY Wi-Fi донгл для кондиционеров Haier Ecoletta (ESP32-C3 + ESPHome)

К выпуску YouTube-канала **HamiKus Home & DIY**: https://youtu.be/zXwmJf1A3qw

Полноценная локальная замена фирменному Wi-Fi модулю Haier (4 000+ ₽) на плате **ESP32-C3 SuperMini** (~200 ₽ за штуку). Работает напрямую в **Home Assistant** и с голосовым управлением через **Яндекс Алису** (`Yaha Cloud`).

## Компоненты
- Плата **ESP32-C3 SuperMini** (4 MB Flash, USB Type-C)
- Короткий кусок старого кабеля **USB Type-A** (штекер «папа», 15–20 см)
- **Электролитический конденсатор 470–1000 мкФ** (10–25 В) — **обязателен!**
- Паяльник с тонким жалом (280–320 °C), безотмывочный флюс, термоусадка

> **Важно:** не используйте паяльный фен! Поток горячего воздуха сдувает мелкий кварц 40 МГц и обвязку питания SuperMini.

## Схема распайки (`Haier Smart Port USB Type-A` → `ESP32-C3 SuperMini`)

![Схема распайки](wiring_schema.jpg)

| Контакт USB Type-A | Цвет жилы | Назначение Haier | Пин ESP32-C3 | Примечание |
|---|---|---|---|---|
| Pin 1 | Красный | `+5V` | **`5V`** | Параллельно `+` конденсатора |
| Pin 2 | Белый | `Data-` (RX кондея) | **`GPIO20`** (`TX`) | Вход кондея → выход ESP |
| Pin 3 | Зелёный | `Data+` (TX кондея) | **`GPIO21`** (`RX`) | Выход кондея → вход ESP |
| Pin 4 | Чёрный / Жёлтый | `GND` | **`G`** | Параллельно `-` конденсатора |

## 4 главных подводных камня

1. **Ребуты по Brownout при старте Wi-Fi.** Шина `5V` в Smart Port проседает при броске тока радиомодуля. Решается электролитическим конденсатором `470–1000 мкФ` между `5V` и `G` (строго соблюдая полярность). Перед включением прозвоните мультиметром `5V–G` и `3.3V–G` на отсутствие КЗ и уберите оплётку экрана, чтобы не касалась кнопки `BOOT`.
2. **Коварный кэш `esphome upload`.** Утилита может залить старый бинарник, игнорируя свежие правки в YAML. Всегда выполняйте:
   ```bash
   esphome compile ac-living-room-hon.yaml
   esphome upload ac-living-room-hon.yaml
   ```
3. **Разные протоколы внутри одной линейки Haier Ecoletta:**
   - 12-ка (`ECO12AC`): **`protocol: hOn`** → [`configs/ac-living-room-hon.yaml`](configs/ac-living-room-hon.yaml)
   - 9-ка (`ECO09AC`): **`protocol: smartAir2`** → [`configs/ac-bedroom-smartair2.yaml`](configs/ac-bedroom-smartair2.yaml)
4. **Стабильность Wi-Fi и Алиса.** Задайте `power_save_mode: none`, `output_power: 14dBm`, `reboot_timeout: 0s`, зарезервируйте IP на роутере и при отвалах `4-way handshake` переведите служебную точку `2.4 GHz` в режим `B+G` (с выключенным `PMF`). Для Яндекс Алисы добавьте сущности `climate.*` в белый список `Yaha Cloud`.

## Готовые универсальные прошивки (`.bin`, без паролей)

Если не хотите собирать ESPHome вручную, в папке [`firmware/`](firmware/) лежат готовые заводские образы (`ESPHome 2026.6.5`, без зашитых Wi-Fi/API/OTA-паролей):

| Файл | Протокол | Проверено на | Точка доступа при первом старте |
|---|---|---|---|
| [`firmware/haier-ecoletta-hon-universal.factory.bin`](firmware/haier-ecoletta-hon-universal.factory.bin) | `hOn` | Haier Ecoletta `ECO12AC` (12-ка) | `Haier-AC-hOn` |
| [`firmware/haier-ecoletta-smartair2-universal.factory.bin`](firmware/haier-ecoletta-smartair2-universal.factory.bin) | `smartAir2` | Haier Ecoletta `ECO09AC` (9-ка) | `Haier-AC-smartAir2` |

**Как прошить и запустить:**
1. Подключите `ESP32-C3 SuperMini` по USB-C и залейте нужный `.factory.bin` с адреса `0x0` через браузер (`web.esphome.io`) или `esptool`:
   ```bash
   esptool.py --chip esp32c3 write_flash 0x0 firmware/haier-ecoletta-hon-universal.factory.bin
   ```
2. После подачи питания плата поднимет открытую Wi-Fi точку доступа (`Haier-AC-hOn` или `Haier-AC-smartAir2`).
3. Подключитесь с телефона, выберите свой домашний Wi-Fi `2.4 ГГц` в окне Captive Portal — плата перезагрузится, подключится к сети и сама появится в **Home Assistant**.

Исходники универсальных конфигов: [`configs/haier-ecoletta-hon-universal.yaml`](configs/haier-ecoletta-hon-universal.yaml) и [`configs/haier-ecoletta-smartair2-universal.yaml`](configs/haier-ecoletta-smartair2-universal.yaml).

Обычные обезличенные YAML-шаблоны (если собираете под свой `secrets.yaml`): [`configs/ac-living-room-hon.yaml`](configs/ac-living-room-hon.yaml) и [`configs/ac-bedroom-smartair2.yaml`](configs/ac-bedroom-smartair2.yaml).
