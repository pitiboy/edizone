# VEVOR 8 kW levegő-dízel fűtő – ESP32 RF vezérlés (ESPHome)

Dokumentáció: VEVOR Air Diesel Heater 12 V 8 kW vezérlése ESP32-vel (NodeMCU-ESP-32S), ESPHome-mal, a gyári 433 MHz távirányító kódjainak utánzásával. Utolsó árellenőrzés (HESTORE): 2026-12-01.

---

## 1) Rendszer leírása

A rendszer **nem nyitja ki** a fűtőt: a gyári távirányító rögzített 24 bites (EV1527 típusú) RF kódot küld. Az **RXB60** vevővel egyszer rögzítjük a távirányító kódjait (be/ki, fel/le), majd az **FS1000A** adó ismétli ezeket. A fűtőnek **4 távirányító helye** van; az eredeti távirányító és a frontpanel továbbra is használható.

- **DS18B20** hőmérsékletszonda méri a körben a hőmérsékletet (ESPHome `one_wire` / `dallas`).
- **FEL** / **LE** gombok helyben állítják a célhőmérsékletet.
- **0,96" SSD1306 OLED** mutatja: aktuális hőmérséklet, célhőmérséklet, fűtő állapot (be/ki, utolsó parancs).
- ESPHome **termosztát** logika be/ki kapcsolja a fűtőt RF kódok küldésével.
- Wi-Fi-n / **Home Assistant**-en keresztül is vezérelhető.

**Fontos:** nincs visszajelzés a fűtőtől (**nyílt hurk**). A be/ki állapotot a DS18B20 hőmérséklet-változásából és a küldött parancsokból következtetjük ki.

```mermaid
flowchart TB
    subgraph supply["Tápellátás 12 V"]
        BAT["Fűtő akkumulátor / 12 V"]
        FUSE["1 A biztosíték"]
        WAGO12["WAGO 12V+"]
        WAGOGND["WAGO GND"]
        BAT --> FUSE --> WAGO12
        BAT --> WAGOGND
    end

    subgraph buck["MP1584 DSN-1504-3A"]
        MPIN["IN+ / IN-"]
        MPOUT["OUT 5,0 V"]
        WAGO12 --> MPIN
        WAGOGND --> MPIN
        MPIN --> MPOUT
    end

    subgraph esp["ESP32 NodeMCU-ESP-32S"]
        ESP["ESPHome"]
    end

    subgraph rf["433 MHz RF"]
        TX["FS1000A adó\nGPIO26"]
        RX["RXB60 vevő\nGPIO27"]
        ANT["VG433 helix / 17,3 cm"]
        TX --> ANT
    end

    subgraph sensors["Érzékelők / HMI"]
        DS["DS18B20\nGPIO4"]
        OLED["SSD1306 0,96 coll I2C 21-22"]
        FEL["FEL gomb\nGPIO32"]
        LE["LE gomb\nGPIO33"]
    end

    subgraph heater["VEVOR fűtő (nincs vezeték)"]
        HTR["8 kW dízel fűtő"]
        HTR_RF["433 MHz vevő"]
        HTR --- HTR_RF
    end

    MPOUT --> ESP
    MPOUT --> TX
    MPOUT --> RX
    WAGOGND --> ESP
    WAGOGND --> TX
    WAGOGND --> RX

    ESP --> TX
    RX -.->|"10k/20k osztó\nvagy 3V3 táp"| ESP
    DS --> ESP
    OLED --> ESP
    FEL --> ESP
    LE --> ESP

    TX -.->|"RF (szaggatott)"| HTR_RF
    RX -.->|"Tanulás: eredeti\n távirányító"| HTR_RF

    subgraph net["Hálózat"]
        HA["Home Assistant / Wi-Fi"]
    end
    ESP <--> HA
```

---

## 2) Bekötés

### Tápellátás

1. **12 V** a fűtő tápellátásáról / akkumulátorról → **1 A sorozatbiztosíték** → **WAGO** (12V+ és GND).
2. **MP1584 (DSN-1504-3A)** step-down: IN+ = 12 V, IN- = GND, **OUT = 5,0 V** – a trimmert **bekötés előtt** állítsd 5,0 V-ra.
3. OUT 5 V → **ESP32 VIN**, **FS1000A VCC**, **RXB60 VCC**; minden GND közös a WAGO-n keresztül.

### ESP32 lábkiosztás

| Láb | Irány | Eszköz / megjegyzés |
|-----|--------|---------------------|
| GPIO26 | Kimenet | FS1000A DATA (TX); ANT → VG433 helix vagy **17,3 cm** drót |
| GPIO27 | Bemenet | RXB60 DATA (RX). **Figyelem:** RXB60 kimenet **5 V** → **10 kΩ / 20 kΩ** feszültségosztó GPIO27-re, vagy RXB60 táplálása 3V3-ról, ha megbízhatóan működik |
| GPIO4 | Bemenet | DS18B20 sárga DATA; piros → 3V3; fekete → GND; **4,7 kΩ** felhúzó DATA és 3V3 között (**párhuzamosan**, nem sorban) |
| GPIO21 | I2C SDA | 0,96" OLED SSD1306 |
| GPIO22 | I2C SCL | OLED: VCC, GND, SCL, SDA sorrend; VCC = 3V3; I2C cím általában **0x3C** |
| GPIO32 | Bemenet | **FEL** (fel) gomb → GND; INPUT_PULLUP, külső ellenállás nem kell |
| GPIO33 | Bemenet | **LE** (le) gomb → GND; INPUT_PULLUP |

A **12×12 TACT** gombok (breadboard prototípus) és a két **16 mm IP65 V16MH** panelgomb (végleges szerelés) **ugyanarra a két lábra** mennek – vagy az egyik pár, vagy a másik.

### Fűtő

- **Nincs** vezetékes vezérlővonal az ESP32 felé – csak **RF** (a rajzon szaggatott).
- Közös csak a **12 V** tápellátás.

### DS18B20 felhúzó – ASCII vázlat

```
        3V3 (ESP32)
         |
         +---- piros (DS18B20 VDD)
         |
    [4,7 kΩ]  ←── párhuzamosan DATA és 3V3 között
         |
         +---- sárga DATA ──► GPIO4
         |
    fekete GND ──► GND
```

### Doboz, mechanika

- **STILO STI1504** IP65 ABS 200×155×80 mm (alternatíva: **GAINTA G 311** 90×115×55).
- Műanyag háza: a **433 MHz** átmegy.
- **PG7 / PG9** tömszelence: 12 V kábel, DS18B20 kábel.
- OLED a fedél mögött **plexi ablakkal**.
- V16MH gombok **16 mm** furatban az oldalfalon.

### Kapcsolási rajz

![Kapcsolási rajz](schematics/vevor-esp32-bekotes.png)

Vektoros változat (nagyítható): [vevor-esp32-bekotes.svg](schematics/vevor-esp32-bekotes.svg)

### Példa ESPHome YAML

A `remote_receiver` / `remote_transmitter` kódokat az RXB60 `dump: rc_switch` kimenetéből kell bemásolni (helykitöltők alább).

```yaml
esphome:
  name: vevor-heater

esp32:
  board: nodemcu-32s

# --- One Wire / Dallas ---
one_wire:
  - platform: gpio
    pin: GPIO4

sensor:
  - platform: dallas
    address: 0x...  # első indulás után kitöltendő
    name: "Körhőmérséklet"
    id: room_temp
  - platform: template
    name: "Cel homerseklet"
    id: target_temp
    unit_of_measurement: "°C"
    accuracy_decimals: 1
    initial_value: "20.0"

# --- I2C + OLED ---
i2c:
  sda: GPIO21
  scl: GPIO22
  scan: true

display:
  - platform: ssd1306_i2c
    model: "SSD1306 128x64"
    address: 0x3C
    lambda: |-
      it.printf(0, 0, id(font), "T: %.1f C", id(room_temp).state);
      it.printf(0, 16, id(font), "Cel: %.1f C", id(target_temp).state);
      it.printf(0, 32, id(font), "Futo: %s", id(heater_on).state ? "BE" : "KI");

# --- 433 MHz adó / vevő ---
remote_transmitter:
  pin: GPIO26
  carrier_duty_percent: 100%

remote_receiver:
  pin:
    number: GPIO27
    inverted: false
  dump: rc_switch
  # Tanulás közben itt jelennek meg a kódok; másold be a transmitter alá.

button:
  - platform: template
    name: "Futo BE (RF)"
    on_press:
      - remote_transmitter.transmit_rc_switch_raw:
          code: '0xPLACEHOLDER_ON'   # kitöltendő
          protocol: 1
  - platform: template
    name: "Futo KI (RF)"
    on_press:
      - remote_transmitter.transmit_rc_switch_raw:
          code: '0xPLACEHOLDER_OFF'  # kitöltendő
          protocol: 1
  - platform: template
    name: "Homerseklet FEL (RF)"
    on_press:
      - remote_transmitter.transmit_rc_switch_raw:
          code: '0xPLACEHOLDER_UP'   # kitöltendő
          protocol: 1
  - platform: template
    name: "Homerseklet LE (RF)"
    on_press:
      - remote_transmitter.transmit_rc_switch_raw:
          code: '0xPLACEHOLDER_DOWN' # kitöltendő
          protocol: 1

binary_sensor:
  - platform: gpio
    pin:
      number: GPIO32
      mode:
        input: true
        pullup: true
      inverted: true
    name: "Gomb FEL"
    on_press:
      - climate.control:
          id: vevor_thermostat
          target_temperature: !lambda "return id(target_temp).state + 0.5;"
  - platform: gpio
    pin:
      number: GPIO33
      mode:
        input: true
        pullup: true
      inverted: true
    name: "Gomb LE"
    on_press:
      - climate.control:
          id: vevor_thermostat
          target_temperature: !lambda "return id(target_temp).state - 0.5;"

climate:
  - platform: thermostat
    name: "VEVOR termosztat"
    id: vevor_thermostat
    sensor: room_temp
    default_preset: Home
    on_boot_restore_from: memory
    heat_action:
      - switch.turn_on: heater_relay_logic
    idle_action:
      - switch.turn_on: heater_idle_logic
    # A heat/idle action-ökben a fenti RF gombok triggerelése ajánlott.
```

A termosztát és OLED részletei a projekt igényei szerint bővíthetők; a lényeg: **GPIO4** Dallas, **I2C 21/22**, **RF TX 26 / RX 27**, **gombok 32/33** pull-up és inverted beállítással.

---

## 3) Vezetékezés és szerelési anyagok

- **12 V betáplálás** (akkumulátor / a fűtő tápja → doboz): kéteres, **2×0,75 mm²** sodrott, piros-fekete (TAS-C102-0.75, OFC réz). A forráshoz minél közelebb **1 A** olvadóbiztosíték, **vezetékes 5×20 mm-es** tartóban (SI-HA127555).
- **5 V és GND a dobozon belül** (MP1584 → ESP32 VIN, adó, vevő; WAGO-ról elosztva): **0,5 mm²** sodrott H05V-K, piros és fekete.
- **Jelvezetékek** (GPIO-k → OLED, RF modulok, gombok): **0,14 mm²** (AWG 26) LiYv sodrott szerelővezeték, több színben, szakaszonként **legfeljebb 10–15 cm**.
- **DS18B20**: a szonda saját 2 m-es kábele kész. Ha hosszabbítani kell, **LIYY 3×0,25 mm²**, 10–20 m-ig nyugodtan.
- **433 MHz antenna (VG433)**: közvetlenül a modulra forrasztandó, **ne hosszabbítsd** vezetékkel.
- **Nem használt ESP32 tüskék**: a NodeMCU-ESP-32S két, 19 pin-es, 2,54 mm-es sora fölé egy-egy **ZL262-19SG** tüskesor-aljzat (anya) csúsztatható. Ez teljesen leszigeteli a szabad lábakat (műanyag ház + fémhüvely); a használt lábakhoz a Dupont-kábel az aljzatba dugható. Üres Dupont hüvelyház (1 pin vagy 1×19) a HESTORE-ban nem kapható; krimpelt érintkező ehhez a megoldáshoz nem kell.
- **Próbapanelezés**: BB-102 (kb. 830 pont: 630+200) + 20 cm-es Dupont anya–anya és apa–apa szalagkábel, szétválasztva egyedi erekké.

---

## 4) HESTORE bevásárlólista

Bruttó árak, **27% ÁFA**-val, **2026-12-01**-i ellenőrzés, szállítás nélkül.

| # | Termék | Db | Egységár | Összesen | Link |
|---|--------|---:|---------:|---------:|------|
| 1 | NodeMCU-ESP-32S | 1 | 3 700 Ft | 3 700 Ft | [hestore.hu](https://www.hestore.hu/prod_10037961.html) |
| 2 | RXB60-433 vevő | 1 | 1 149 Ft | 1 149 Ft | [hestore.hu](https://www.hestore.hu/prod_10041183.html) |
| 3 | RF433-JTX (FS1000A) adó | 1 | 398 Ft | 398 Ft | [hestore.hu](https://www.hestore.hu/prod_10039014.html) |
| 4 | DSN-1504-3A (MP1584) 12V→5V | 1 | 481 Ft | 481 Ft | [hestore.hu](https://www.hestore.hu/prod_10038118.html) |
| 5 | VG433SNX39 helix antenna 433 MHz | 1 | 292 Ft | 292 Ft | [hestore.hu](https://www.hestore.hu/prod_10045754.html) |
| 6 | DS18B20-2M vízhatlan szonda | 1 | 1 913 Ft | 1 913 Ft | [hestore.hu](https://www.hestore.hu/prod_10039062.html) |
| 7 | D096-12864-I2C-VG-WH 0,96" OLED fehér | 1 | 1 228 Ft | 1 228 Ft | [hestore.hu](https://www.hestore.hu/prod_10047953.html) |
| 8a | TACTS-12x12x7.3 TACT gomb | 2 | 86 Ft | 172 Ft | [hestore.hu](https://www.hestore.hu/prod_10042024.html) |
| 8b | CAPR-12x12-BL kék sapka (FEL) | 1 | 111 Ft | 111 Ft | [hestore.hu](https://www.hestore.hu/prod_10042031.html) |
| 8c | CAPR-12x12-RD piros sapka (LE) | 1 | 98 Ft | 98 Ft | [hestore.hu](https://www.hestore.hu/prod_10042029.html) |
| 9 | V16MH vandálbiztos fém gomb Ø16 IP65 | 2 | 796 Ft | 1 592 Ft | [hestore.hu](https://www.hestore.hu/prod_10052244.html) |
| 10 | STILO STI1504 IP65 ABS doboz 200×155×80 | 1 | 2 601 Ft | 2 601 Ft | [hestore.hu](https://www.hestore.hu/prod_10046615.html) |
| | **Részösszeg (elektronika)** | | | **13 735 Ft** | |
| + | 4,7 kΩ 0,25 W szénréteg ellenállás | 1 | 35 Ft | 35 Ft | [hestore.hu](https://www.hestore.hu/prod_10025939.html) |
| | **Részösszeg ellenállással** | | | **13 770 Ft** | |
| 11 | BB-102 próbapanel 56×165 mm (630+200 pont) | 1 | 1 962 Ft | 1 962 Ft | [hestore.hu](https://www.hestore.hu/prod_10028527.html) |
| 12a | RC-10-20/FF szalagkábel, 20 cm, 10p, anya–anya (2×10 = 20 szál) | 2 | 431 Ft | 862 Ft | [hestore.hu](https://www.hestore.hu/prod_10044966.html) |
| 12b | RC-10-20/MM szalagkábel, 20 cm, 10p, apa–apa (2×10 = 20 szál) | 2 | 440 Ft | 880 Ft | [hestore.hu](https://www.hestore.hu/prod_10044967.html) |
| 13 | TAS-C102-0.75 hangszóróvezeték 2×0,75 mm², piros-fekete, OFC (méterár) | 2 m | 406 Ft | 812 Ft | [hestore.hu](https://www.hestore.hu/prod_10031839.html) |
| 14a | SI-HA127555 vezetékes biztosítéktartó, 5×20 mm | 1 | 280 Ft | 280 Ft | [hestore.hu](https://www.hestore.hu/prod_10023839.html) |
| 14b | 5X20-F-1A olvadóbiztosíték, gyors, 5×20 mm, 1 A | 1 | 89 Ft | 89 Ft | [hestore.hu](https://www.hestore.hu/prod_10044350.html) |
| 15a | H05VK05RT vezeték, H05V-K 1×0,5 mm², piros (méterár) | 1 m | 150 Ft | 150 Ft | [hestore.hu](https://www.hestore.hu/prod_10031889.html) |
| 15b | H05VK05SW vezeték, H05V-K 1×0,5 mm², fekete (méterár) | 1 m | 145 Ft | 145 Ft | [hestore.hu](https://www.hestore.hu/prod_10031888.html) |
| 16a | LIYV-1x0.14-BK-HELU szerelővezeték 0,14 mm², fekete (méterár) | 1 m | 139 Ft | 139 Ft | [hestore.hu](https://www.hestore.hu/prod_10044685.html) |
| 16b | LIYV-1x0.14-RD-HELU szerelővezeték 0,14 mm², piros (méterár) | 1 m | 186 Ft | 186 Ft | [hestore.hu](https://www.hestore.hu/prod_10044692.html) |
| 16c | LIYV-1x0.14-BL-HELU szerelővezeték 0,14 mm², kék (méterár) | 1 m | 190 Ft | 190 Ft | [hestore.hu](https://www.hestore.hu/prod_10044686.html) |
| 16d | LIYV-1x0.14-YE-HELU szerelővezeték 0,14 mm², sárga (méterár) | 1 m | 144 Ft | 144 Ft | [hestore.hu](https://www.hestore.hu/prod_10044695.html) |
| 17 | HST BK 2-4-6 zsugorcső készlet, fekete, 50 cm / 2, 4, 6 mm | 1 | 978 Ft | 978 Ft | [hestore.hu](https://www.hestore.hu/prod_10033276.html) |
| 18a | IFCF-E0508 szigetelt érvéghüvely 0,5 mm², 8 mm | 10 | 12 Ft | 120 Ft | [hestore.hu](https://www.hestore.hu/prod_10048816.html) |
| 18b | NITI 0,75x8 BL szigetelt érvéghüvely 0,75 mm², 8 mm, kék | 10 | 10 Ft | 100 Ft | [hestore.hu](https://www.hestore.hu/prod_10035683.html) |
| 19a | 10 kΩ 5% szénréteg ellenállás 0,25 W (osztó, GPIO27) | 1 | 41 Ft | 41 Ft | [hestore.hu](https://www.hestore.hu/prod_10025878.html) |
| 19b | 20 kΩ 5% szénréteg ellenállás 0,25 W (osztó, GPIO27) | 1 | 42 Ft | 42 Ft | [hestore.hu](https://www.hestore.hu/prod_10025905.html) |
| 20a | PG7-BK tömszelence, PG7, IP67, fekete, anyacsavarral | 2 | 216 Ft | 432 Ft | [hestore.hu](https://www.hestore.hu/prod_10042103.html) |
| 20b | PG9-BK tömszelence, PG9, IP67, fekete, anyacsavarral | 2 | 326 Ft | 652 Ft | [hestore.hu](https://www.hestore.hu/prod_10042105.html) |
| 21 | ZL262-19SG tüskesor aljzat, 1×19 pin, 2,54 mm (nem használt lábak) | 2 | 208 Ft | 416 Ft | [hestore.hu](https://www.hestore.hu/prod_10052238.html) |
| | **Végösszeg vezetékezéssel (22 nélkül)** | | | **22 390 Ft** | |
| 22 | LIYY-3X0.25 vezérlőkábel 3×0,25 mm², Cu (DS18B20 toldás, opcionális) | 2 m | 353 Ft | 706 Ft | [hestore.hu](https://www.hestore.hu/prod_10044261.html) |
| | **Végösszeg a 22-es toldókábellel** | | | **23 096 Ft** | |

**Megjegyzések**

- Nincs felsorolva, de kell: **WAGO** sorkapcsok (ha még nincs otthon).
- A **8a–8c** sor opcionális, ha a **V16MH** panelgombokat használod.
- A **22-es LIYY** csak akkor kell, ha a szonda saját 2 m-es kábelét hosszabbítod.
- A **PG7/PG9** tömszelencék **IP67**-esek (a doboz IP65). IP68-as PG9 a HESTORE-ban nem volt; PG7 IP68 alternatíva: [EG-7GY1](https://www.hestore.hu/prod_10031203.html) (szürke, 542 Ft/db).
- Ha 40-40 szál Dupont kell 20 helyett: [RC-40-20/FF](https://www.hestore.hu/prod_10035719.html) (1 154 Ft) és [RC-40-20/MM](https://www.hestore.hu/prod_10035721.html) (1 220 Ft).
- Próbapanelhez opcionális, változó hosszúságú merev jumper: [SJ-60](https://www.hestore.hu/prod_10028526.html) (1 255 Ft).
- A KLS 0,75 hangszóróvezeték olcsóbb, de **rézbevonatú alumínium** (CCA), ezért nem került a listára. Az MTL 2×0,75 BK (H03VVH2-F) megfelelő tápkábel, de jelenleg 3 munkanapos, és az erek jellemzően barna-kékek, nem piros-feketék.

---

## Összefoglaló működési lépések

1. RXB60 + `dump: rc_switch` → kódok rögzítése (BE/KI/FEL/LE).
2. Kódok bemásolása az ESPHome `remote_transmitter` szakaszába.
3. DS18B20 cím és termosztát küszöbök beállítása.
4. 5 V trimmer ellenőrzése bekötés előtt; RXB60 szintillesztés (osztó vagy 3V3).
5. Prototípus után bekészítés STILO / GAINTA dobozba, antenna és tömszelencek szerelése.