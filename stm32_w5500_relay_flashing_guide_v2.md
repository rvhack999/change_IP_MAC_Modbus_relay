# Инструкция по прошивке и смене IP/MAC на 2-канальных реле STM32F103 + W5500

Данное руководство описывает полный цикл смены жёстко зашитых сетевых параметров на 2-канальных OEM-реле (**STM32F103 + W5500**, заводской IP `192.168.1.88`, MAC `00:08:dc:11:11:11`, порт `5000`, протокол Modbus RTU over TCP) с помощью чистой платы **ESP32 DevKit V1** (без программатора ST-Link V2).

### Учтённые особенности аппаратной и программной части

1. **Припаянный к земле вывод `BOOT0` (0 Ом на GND):** прошивка через UART-бутлоадер невозможна без перерезания дорожек — используется двухпроводной отладочный интерфейс **SWD** (`CLK` и `D10`).
2. **Ограничение буфера и Watchdog на ESP32:** при чтении и записи больших блоков по Wi-Fi срабатывает сторожевой таймер ESP32. Используется принудительное ограничение размера пакета GDB до **256 байт**.
3. **Объём Flash микроконтроллера STM32F103 — 32 КБ (`0x08000000`–`0x08007FFF`):** считывание и запись производятся строго в пределах 32 768 байт (`0x8000`).
4. **Формат записи во Flash через GDB:** команда `restore` запрещена для Flash-памяти — используется команда `load` с предварительно сконвертированным форматом **Intel HEX (`.hex`)**.
5. **Хранение IP и MAC с шагом 1 и шагом 4 байта:** помимо плоских массивов байт (`step 1` по адресам `0x080040c0`, `0x080040c8`, `0x08007908`, `0x0800790e`), прошивка хранит энергонезависимую таблицу настроек в последней странице Flash (`0x08007f20` и `0x08007f40`) **с шагом 4 байта** (`октет + 00 ff ff`). Патчить необходимо оба формата.
6. **Сброс регистров W5500:** команда `monitor reset` перезапускает только STM32. Для применения нового IP/MAC чипом W5500 после прошивки требуется **полное отключение питания платы на 5 секунд**.

---

## Этап 1. Подготовка окружения и прошивка ESP32 под SWD-программатор

*(Если ваша плата ESP32 DevKit V1 уже прошита и точка доступа `blackmagic` активна, сразу переходите к Этапу 2).*

### 1. Установка системных пакетов и ESP-IDF

Выполните в терминале Linux:

```bash
sudo apt update
sudo apt install -y git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0 gdb-multiarch

GH="https://github.com"
mkdir -p ~/esp && cd ~/esp
git clone -b v5.1.4 --recursive "$GH/espressif/esp-idf.git"
cd ~/esp/esp-idf && ./install.sh esp32
```

### 2. Сборка и прошивка Black Magic Probe в ESP32

Подключите ESP32 DevKit V1 по USB к ноутбуку и выполните в одном окне терминала:

```bash
GH="https://github.com"
. ~/esp/esp-idf/export.sh
cd ~/esp
git clone --recursive "$GH/m1nl/blackmagic-esp32.git"
cd blackmagic-esp32
idf.py build
idf.py -p /dev/ttyUSB0 flash
```

> **Примечание:** Если появится ошибка доступа к порту, выполните `sudo chmod 666 /dev/ttyUSB0`. Если загрузка зависнет на `Connecting...`, зажмите кнопку **BOOT** на ESP32 на 1–2 секунды.

---

## Этап 2. Подключение и снятие бэкапа заводской прошивки (32 КБ)

### 1. Схема соединения проводов (ESP32 → плата реле)

Соедините **только 3 провода** (линию `3V3` между платами **не соединяйте** — запитайте плату реле от её штатного БП, а ESP32 оставьте в USB ноутбука):


| Пин на ESP32 DevKit V1 | Пин на плате реле | Назначение           |
| :-------------------------- | :------------------------------ | :----------------------------- |
| **`GND`**                   | **`GND`**                       | Общая земля          |
| **`D25`** (`GPIO25`)        | **`CLK`**                       | Тактирование SWCLK |
| **`D26`** (`GPIO26`)        | **`D10`**                       | Линия данных SWDIO  |

### 2. Подключение по Wi-Fi и настройка GDB

1. Подключите ноутбук по Wi-Fi к точке доступа **`blackmagic`** (пароль: **`iamwitcher`**).
2. Запустите отладчик:

   ```bash
   gdb-multiarch
   ```
3. Вводите команды в `(gdb)` **строго по одной строке**, нажимая **Enter** после каждой (иначе GDB склеит команды в одну строку):

   ```gdb
   target extended-remote 192.168.4.1:2345
   ```

   ```gdb
   monitor swdp_scan
   ```

   ```gdb
   attach 1
   ```

   ```gdb
   set remote memory-read-packet-size 256
   ```

   ```gdb
   set remote memory-read-packet-size fixed
   ```

### 3. Скачивание заводской прошивки двумя частями по 16 КБ

```gdb
dump binary memory ~/p1.bin 0x08000000 0x08004000
```

```gdb
dump binary memory ~/p2.bin 0x08004000 0x08008000
```

---

## Этап 3. Патч IP/MAC (шаг 1 и шаг 4) и генерация `.hex`-файлов

Откройте **второе окно терминала** и выполните скрипт. Он склеит дамп в `~/backup_32k.bin`, проверит наличие всех вхождений заводского IP (`192.168.1.88`) и MAC (`00:08:dc:11:11:11`) как с шагом 1 байт, так и с шагом 4 байта (`0x08007f20` / `0x08007f40`), после чего сгенерирует готовые файлы `relay_101.hex` .. `relay_104.hex`:

```bash
cat ~/p1.bin ~/p2.bin > ~/backup_32k.bin

python3 -c '
import os

home = os.path.expanduser("~")
data = open(f"{home}/backup_32k.bin", "rb").read()
assert len(data) == 32768, f"Неверный размер дампа: {len(data)}"

# Плоские массивы (шаг 1 байт)
old_ip_1 = bytes([192, 168, 1, 88])
old_mac_1 = bytes([0x00, 0x08, 0xDC, 0x11, 0x11, 0x11])

# Таблица в последней странице Flash (шаг 4 байта: байт + 00 ff ff)
old_ip_4 = bytes.fromhex("c0 00 ff ff a8 00 ff ff 01 00 ff ff 58 00 ff ff")
old_mac_4 = bytes.fromhex("00 00 ff ff 08 00 ff ff dc 00 ff ff 11 00 ff ff 11 00 ff ff 11 00 ff ff")

print(f"Проверка бэкапа -> IP(step 1): {data.count(old_ip_1)}, IP(step 4): {data.count(old_ip_4)} | MAC(step 1): {data.count(old_mac_1)}, MAC(step 4): {data.count(old_mac_4)}")
assert data.count(old_ip_4) > 0 and data.count(old_mac_4) > 0, "Не найдены структуры с шагом 4 байта!"

def bin_to_hex(bin_data, hex_path, base_addr=0x08000000):
    lines = []
    upper = -1
    for offset in range(0, len(bin_data), 16):
        addr = base_addr + offset
        hi = (addr >> 16) & 0xFFFF
        if hi != upper:
            upper = hi
            rec = bytes([2, 0, 0, 4, (hi >> 8) & 0xFF, hi & 0xFF])
            csum = (-sum(rec)) & 0xFF
            lines.append(f":{rec.hex().upper()}{csum:02X}")
        chunk = bin_data[offset:offset+16]
        lo = addr & 0xFFFF
        rec = bytes([len(chunk), (lo >> 8) & 0xFF, lo & 0xFF, 0]) + chunk
        csum = (-sum(rec)) & 0xFF
        lines.append(f":{rec.hex().upper()}{csum:02X}")
    lines.append(":00000001FF")
    open(hex_path, "w").write("".join(lines) + "")

# Генерация прошивок для 4 модулей: IP .101 .. .104 и MAC ...:01 .. ...:04
for i in range(1, 5):
    new_octet = 100 + i
    new_ip_1 = bytes([192, 168, 1, new_octet])
    new_mac_1 = bytes([0x00, 0x08, 0xDC, 0x11, 0x11, i])

    new_ip_4 = bytes([192, 0, 0xff, 0xff, 168, 0, 0xff, 0xff, 1, 0, 0xff, 0xff, new_octet, 0, 0xff, 0xff])
    new_mac_4 = bytes([0x00, 0, 0xff, 0xff, 0x08, 0, 0xff, 0xff, 0xDC, 0, 0xff, 0xff, 0x11, 0, 0xff, 0xff, 0x11, 0, 0xff, 0xff, i, 0, 0xff, 0xff])

    patched = (data
               .replace(old_ip_1, new_ip_1)
               .replace(old_mac_1, new_mac_1)
               .replace(old_ip_4, new_ip_4)
               .replace(old_mac_4, new_mac_4))

    assert len(patched) == len(data)
    hex_path = f"{home}/relay_{new_octet}.hex"
    bin_to_hex(patched, hex_path)
    print(f"Готов {hex_path} -> IP: 192.168.1.{new_octet} | MAC: 00:08:dc:11:11:0{i}")
'
```

---

## Этап 4. Заливка прошивок на платы реле

### 1. Прошивка первой платы (`relay_101.hex`)

Вернитесь в консоль `(gdb)` и выполните команды по одной строке:

```gdb
set remote memory-write-packet-size 256
```

```gdb
set remote memory-write-packet-size fixed
```

```gdb
load ~/relay_101.hex
```

*(Опционально — сверка записанных данных во Flash):*

```gdb
file ~/relay_101.hex
```

```gdb
compare-sections
```

*(Ожидаемый ответ: `Section .sec1, range 0x8000000 -- 0x8008000: matched.`).*

Перезапустите микроконтроллер STM32:

```gdb
monitor reset
```

### 2. Прошивка второй и последующих плат (`relay_102.hex`, `relay_103.hex`...)

1. Отключите питание с первой платы и перекиньте 3 провода (`GND`, `D25` → `CLK`, `D26` → `D10`) на следующую плату, подайте на неё питание.
2. В той же сессии `(gdb)` выполните по одной строке:

   ```gdb
   monitor swdp_scan
   ```

   ```gdb
   attach 1
   ```

   ```gdb
   load ~/relay_102.hex
   ```

   ```gdb
   monitor reset
   ```
3. Повторите процедуру для остальных плат, подставляя `relay_103.hex`, `relay_104.hex` и т.д.

---

## Этап 5. Перезагрузка W5500 и проверка в общей сети

1. Отсоедините все отладочные провода (`CLK`, `D10`, `GND`) от прошитых плат реле.
2. **Обязательно снимите питание со всех прошитых плат на 5 секунд и подайте заново** — чип W5500 хранит старый IP в своих внутренних регистрах до полного сброса питания.
3. Подключите все реле патч-кордами в один общий роутер или коммутатор с вашим сервером, переключите Wi-Fi ноутбука обратно с `blackmagic` на вашу основную сеть и проверьте:

   ```bash
   sudo arp-scan --localnet | grep -i "00:08:dc"
   ```
   В списке должны отобразиться все платы одновременно:

   ```text
   192.168.1.101   00:08:dc:11:11:01   (Unknown)
   192.168.1.102   00:08:dc:11:11:02   (Unknown)
   ```
