# TP-Link EAP110-Outdoor + Omada: gyors telepítés Cudy 4G routerrel

Gyakorlati lépések a **TP-Link EAP110-Outdoor** kültéri access point felrakásához és üzembe helyezéséhez, amikor a **4G internet forrása egy Cudy LTE router**. A cél: megbízható kültéri Wi‑Fi, egyszerű összekötés Etherneten (PoE), és a meglévő eszközök gyors csatlakoztatása ugyanarra a hálózatra.

> **Fontos:** Pontos Cudy típust (pl. LT500 Outdoor, LT700 Outdoor, beltéri TR sorozat) mindig a dobozon és a [Cudy letöltési oldalon](https://www.cudy.com/download) ellenőrizd — a LAN portok elnevezése és az alapértelmezett IP cím eltérhet.

---

## Mit kapsz, és mire számíts

| Szempont | EAP110-Outdoor |
| -------- | -------------- |
| Wi‑Fi | 2,4 GHz, max. ~300 Mbps (802.11n) — **nincs 5 GHz** |
| Kültéri védelem | IP65 burkolat, 6 kV villámvédelem |
| Hálózati port | 1× 10/100 Mbit/s RJ-45 |
| Tápellátás | **24 V passzív PoE** (+4,5 / −7,8 érintkezők) — a dobozban lévő **24 V PoE adapterrel** |
| Kezelés | Omada SDN (Controller / App), vagy önálló webes felület |

Az EAP110-Outdoor **nem** 802.3af/at aktív PoE-t vár. Tipikus Gigabit switch 802.3af PoE kimenete **önmagában nem megfelelő** — használd a gyári 24 V injektort, vagy kifejezetten 24 V passzív PoE-t adó eszközt.

---

## Szükséges anyagok

- TP-Link EAP110-Outdoor (V3) + tartozék antennák + fali/oszlop szerelőkészlet + **24 V PoE adapter**
- Cudy 4G LTE router (SIM, antennák felszerelve)
- 2–3 db **CAT5e/6** patch kábel (kültérra alkalmas, ha nyílt szakaszon fut)
- Táp a Cudy-hoz (gyakran passzív PoE adapter a routerhez is — a Cudy gyors útmutató szerint)
- Opcionális: kis **5 portos switch** (nem PoE), ha több vezetékes eszköz is kell
- Telefon vagy laptop az első beállításhoz
- Omada szoftveres Controller **vagy** Omada App (ajánlott hosszú távon), vagy rövid teszthez csak a helyi webfelület

---

## Hálózati topológia (javasolt)

### A) Cudy beltéri / több LAN porttal

```
[4G internet] ← Cudy router
        │
        ├── (opció) switch
        │
        └── [24 V PoE adapter DATA bemenet] ──(Utp)──► EAP110-Outdoor
                    │
              230 V táp (adapter csak **száraz, beltéri** helyre!)
```

### B) Cudy Outdoor (pl. LT700) — egy külső PoE IN port a routeren

A Cudy outdoor routert **saját** passzív PoE adaptere táplálja; a hálózat gyakran a PoE adapter **LAN** portján jön ki:

```
[Táp] → Cudy PoE adapter PoE kimenet → Cudy router (LAN/WAN PoE IN)
                │
                └── LAN port → (opció: switch) → [EAP 24 V PoE adapter] → EAP110-Outdoor
```

**Ne** kössük úgy, hogy a Cudy router PoE IN portjára menjen az EAP tápellátása vagy fordítva — a két passzív PoE rendszer pin-kiosztása és feszültsége nem cserélhető önkényesen.

---

## Checklist: Cudy router LAN, mielőtt az EAP-hez nyúlnál

1. **SIM / 4G:** stabil net (Cudy web: WAN / 4G status). Szükség esetén APN a szolgáltatótól.
2. **Admin belépés:** böngészőben pl. `http://192.168.10.1` vagy `http://cudy.net/` — alap felhasználó/jelszó a **címke / gyors útmutató** szerint (ne publikus dokumentumba írd be).
3. **DHCP bekapcsva** a LAN-on (alapértelmezés általában igen).
4. Jegyezd fel:
   - Router LAN IP: `___ . ___ . ___ . ___`
   - DHCP tartomány: pl. `192.168.10.100`–`192.168.10.200`
5. **Wi‑Fi a Cudy-n:** döntsd el, a Cudy adja a beltéri Wi‑Fit, vagy **kikapcsolod / más SSID**, ha minden kültérit az EAP visz.
6. Tűzfal / vendég hálózat csak akkor, ha kell — kezdéskor egyszerűbb egy sima LAN.

---

## Fizikai bekötés (PoE) — lépésről lépésre

1. **Cudy nincs még üzemben:** SIM, antennák, router stabil 4G.
2. **EAP110 egyelőre nincs feszültségen.**
3. Ethernet: Cudy LAN (vagy PoE adapter LAN / switch port) → a **TP-Link 24 V PoE adapter „Data In” / LAN** bemenete.
4. Másik kábel: **PoE adapter PoE kimenet** → EAP110 **LAN port** (az AP ezen a porton kapja a tápot és az adatot is).
5. 24 V adapter dugója **beltéri, száraz** konnektorba (a gyári adapter **nem** kültéri).
6. Kapcsold fel. Az EAP LED-je jelzi a boot / uplink állapotot (pár perc firmware init is lehet elsőn).
7. Várj 2–3 percet, majd ellenőrizd a Cudy DHCP klienslistájában: megjelent-e új eszköz (TP-Link / EAP név vagy ismeretlen MAC).

**Hosszabb kábel:** 100 m-nél rövidebb UTP javasolt; kültéren védett csatorna vagy UV-álló outdoor kábel.

---

## Kezelési módok (Omada Controller vs „standalone / hibrid”)

| Mód | Mikor jó? | Röviden |
| --- | --- | --- |
| **Önálló (Standalone)** | Gyors teszt, egy AP | EAP saját IP-n web (HTTP/HTTPS); nincs központi sablon |
| **Omada App** | 1–few AP, telefonról | Felfedezés, adopt, alap SSID; felhő egy részéhez Controller kellhet |
| **Omada Software Controller** | Tartós, több eszköz, sablonok | Ingyenes, PC/NAS/Docker; **teljes** adopt + VLAN + csoportos beállítás |
| **Omada Hardware Controller** (OC200/OC300) | Mindig bekapcsolt vezérlés | Ugyanaz, dedikált doboz |

**Ajánlás EdiZone-szerű bővüléshez:** Software Controller (v6.2+) vagy meglévő OC hardver — az EAP110-Outdoor V3 firmware teljes kompatibilitása ehhez igazodik (Omada App 5.2+).

**Hibrid:** a Cudy marad router + DHCP, az EAP csak hozzáférési pont; a Controller csak az EAP-t (és későbbi Omada switch/AP-kat) kezeli.

---

## Első üzem: discovery és adopt (Software Controller)

1. **Controller telepítés** egy LAN-on lévő gépen (vagy Docker): [Omada SDN Controller](https://www.tp-link.com/support/download/omada-software-controller/).
2. Böngésző: `https://<controller-ip>:8043` — kezdeti admin jelszó beállítás.
3. **Settings → Wired Networks / LAN:** ugyanaz az alhálózat, mint a Cudy LAN (a Controller gépe is ezen a hálózaton legyen).
4. **Devices:** „Pending Adoption” — az EAP110 meg kell jelenjen.
5. **Adopt** — várj, amíg „Connected” (firmware frissítést is kérhet).
6. **Site / WLAN → WLANs → Create:** SSID, WPA2-PSK (vagy WPA2/WPA3 vegyes, ha minden kliens támogatja).
7. **Apply** / Provision — az AP rövid ideig újraindulhat.

**Omada App (gyors út):** ugyanazon Wi‑Fi/LAN; site létrehozás; pending device → adopt; SSID varázsló.

### Önálló mód (Controller nélkül, rövid teszt)

1. Cudy DHCP listából vedd ki az EAP IP-jét.
2. Böngésző: `http://<eap-ip>/` — gyári hitelesítés a TP-Link dokumentáció / eszköz címke szerint.
3. SSID + jelszó beállítás a varázslóban.
4. Később át lehet állni Omada Controllerre (adopt után a standalone beállítás felülíródhat).

---

## Meglévő eszközök gyors rákötése

Ugyanazt a mintát használd, mint eddig — csak a rádió és a külső AP más.

1. **Ugyanaz az SSID és jelszó**, mint amit a kliensek már ismernek (ha korábbi AP-t cserélsz), így telefonok, kamerák, okoseszközök újracsatlakoznak maguktól.
2. **Csak 2,4 GHz:** az EAP110 **nem** ad 5 GHz-et — dual-band eszközök 2,4 GHz-re esnek vissza; tudatosan nevezd el a hálózatot, pl. `EdiZone-Kulter` vs beltéri 5 GHz a Cudy-n.
3. **WPA2-PSK** a legjobb kompatibilitás IoT/kamerákkal; WPA3-only kerülendő vegyes flottánál.
4. **Rejtett SSID** általában nem éri meg; MAC-szűrés csak extra biztonság + karbantartás.
5. **Vezetékes eszközök:** switch → Cudy LAN; fix IP csak szerver/kamera/NVR esetén érdemes (DHCP reservation a Cudy-n).
6. **VLAN** (haladó): Omada Controllerben SSID → VLAN ID; a **Cudy-n** is szükséges VLAN routing / tagelt kapcsolat, ha a router nem kezeli az egyes SSID-VLAN-t — egyszerű kezdéshez maradj egy LAN-on.

### Eszköztípus gyorslista

| Eszköz | Teendő |
| ------ | ------ |
| Telefon, laptop | Új SSID/jelszó beírása, vagy automatikus újracsatlakozás |
| IP kamera (Wi‑Fi) | Gyakran csak 2,4 GHz — ellenőrizd az appban |
| Okos konnektor / szenzor | Gyári reset + újratanítás, ha más SSID-t használsz |
| NVR / PC | Ethernet a switch/Cudy LAN felé; fix IP opcionális |

---

## Kültéri szerelés és biztonság

1. **Hely:** vonalbeli látás a kívánt területtel; a Cudy 4G antennáit ne árnyékolja fémtető; az EAP-t lehetőleg **magasabbra**, vízszintes antennákkal.
2. **Szerelés:** fali vagy **oszlop** rögzítés a mellékelt kampóval; hagyj tágulási rést; kábelt ne húzd meg túl a csatlakozónál.
3. **Kábel:** víz ne futhasson a RJ-45 alá — „drip loop” (alacsonyabb ív a csatlakozó előtt).
4. **Villámvédelem:** földelő rendszerhez csatlakoztassa a szerelő, ha a helyszín megköveteli; ne szereld villámvédő hálózat nélkül magas tetőre.
5. **LED:** éjszakai zavarás ellen Omadában LED Off profil alkalmazható.
6. **Jelszópolicy:** admin jelszó a Cudy-n és Omada Controlleren **külön**, erős; alapértelmezett jelszavakat cseréld az első napon.

---

## Alap beállítások az EAP-en (Omada)

- **Csatorna / szélesség:** 2,4 GHz — auto channel kezdésnek; zsúfolt környezetben manuális 1/6/11 (20 MHz).
- **Teljesítmény:** max, ha távol a kliensek; csökkentsd, ha túlfut a szomszéd hálózatra.
- **Load balance / min. RSSI:** sokan csak nagy helyszínen kellenek.
- **Időzített reboot:** opcionális, heti egyszer éjjel.
- **Firmware:** Controlleren keresztül frissíts, mielőtt éles helyre teszed.

---

## Hibaelhárítás

| Tünet | Ellenőrizd |
| ----- | ---------- |
| EAP LED nem világít | 24 V adapter táp, megfelelő PoE port (passzív), kábel irány |
| Nincs IP a DHCP-n | Rossz port a Cudy-n; switch VLAN; hibás patch kábel |
| Adopt timeout | Controller és EAP **ugyanazon L2** hálózaton; tűzfal blokkolja a 29810 UDP / discovery portokat |
| Lassú net | 4G jel a Cudy-n; **100 Mbit** link az EAP-en (normális); nem várható gigabit |
| Kliens nem lát 5 GHz-et | Az EAP110 csak 2,4 GHz — várható viselkedés |
| 802.3af switch „meggyújtotta” de nincs link | Rossz PoE típus — használd a **24 V TP-Link injektort** |
| SSID látszik, nincs internet | Cudy WAN / 4G leállt; gateway DNS; EAP csak bridge, nem router |
| Gyári visszaállítás | Reset gomb **>5 mp** (szükség szerint újra adopt) |

---

## Gyors „első esti” menetrend

1. Cudy 4G stabil, admin jelszó lecserélve.
2. EAP bekötése 24 V PoE-val a Cudy LAN felé.
3. DHCP IP ellenőrzés.
4. Omada App vagy Controller: adopt + SSID (meglévő név/jelszó).
5. Egy telefon + egy kamera teszt.
6. Fizikai szerelés kültéren, kábelvédés.
7. Firmware frissítés, LED off, mentés / dokumentálás (IP-k, jelszavak jelszókezelőben).

---

## Források és típusjelölések

- [EAP110-Outdoor – Omada termékoldal](https://www.omadanetworks.com/us/business-networking/omada-wifi-outdoor/eap110-outdoor/)
- [Omada Software Controller letöltés](https://www.tp-link.com/support/download/omada-software-controller/)
- [Cudy letöltések / útmutatók](https://www.cudy.com/download)

*Dokumentum az EdiZone / edizone repo számára — szándékosan nincs benne konkrét jelszó; minden hitelesítő adat a helyszíni címkén és a gyári dokumentációban van.*