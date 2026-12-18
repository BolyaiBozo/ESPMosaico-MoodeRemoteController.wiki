# Felépítés

## Modulok

| Fájl | Feladat |
|---|---|
| `main.c` | NVS, beállítások betöltése, táp, motor, kijelző, modulok indítása |
| `ui.c` | LVGL felület: induló, lejátszó, lista (sor/rádió/listák), beállítások, Wi-Fi-lista, billentyűzet, moOde-cím |
| `moode.c` | moOde-kliens taszk: mDNS-feloldás, parancssor, `get_currentsong` lekérdezés, listák letöltése és feldolgozása |
| `cover.c` | borító-taszk: letöltés, JPEG-dekódolás, 200×200-as borító és 480×480-as elmosott háttér |
| `wifi_mgr.c` | Wi-Fi: csatlakozás, újrapróbálás, keresés |
| `imu.c` | lefordítás-érzékelés, ébresztés mozgásra (BMI270) |
| `settings.c` | SSID, jelszó, moOde-cím, kijelző-időzítés, legutóbbi állomások az NVS-ben (`moode_rc` névtér) |
| `logo_img.c` | a logó ARGB8888 képként (SVG-ből generálva) |
| `fonts/inter_sb.ttf` | beágyazott betűtípus, futás közben renderelve (LVGL Tiny TTF) |

## Taszkok

| Taszk | Mit csinál |
|---|---|
| LVGL (BSP) | rajzolás, érintés, `apply_timer` 200 ms-onként |
| `moode` | 1 mp-enként lekérdez, elküldi a parancsokat, letölti a listákat; nyitott sornál a `status`-t is figyeli |
| `cover` | borító feldolgozása, ha a `coverurl` változik |
| `imu` | 200 ms-onként gyorsulás |
| `wifi_scan` | ideiglenes, a hálózatkeresés idejére |

## Szálkezelés

Az LVGL-objektumokat **csak az LVGL taszk** módosítja. A többi taszk csak „postáz”:

- `ui_on_wifi_state()`, `ui_on_moode_state()`, `ui_on_cover()`, `ui_on_list()` egy mutex alatt bemásolja az adatot,
  és beállít egy jelzőt;
- az LVGL taszkban futó `apply_timer` 200 ms-onként átveszi és megjeleníti.

Így nincs szükség `bsp_display_lock()`-ra a háttértaszkokban, és nem lehet holtpont.

A felületről jövő parancsok egy FreeRTOS-sorba kerülnek (`moode_cmd()`), a `moode` taszk küldi el őket,
majd azonnal frissíti az állapotot. A hangerőt húzás közben legfeljebb 150 ms-onként küldi.

## Listák

- A `moode` taszk a listát a saját PSRAM-pufferébe tölti (`list_item_t`, legfeljebb 260 elem),
  a felület a mutex alatt átmásolja. A késve érkező, már nem látható fül listáját eldobja.
- A válasz `{"0":"Kulcs: érték",…}` alakú; saját, csonkolástűrő feldolgozó olvassa
  (JSON-escape-ek, `\uXXXX` → UTF-8), nem cJSON – így nem kell a teljes válaszból fát építeni.
- A sort 50-es tartományokban kéri (`playlistinfo A:B`), az aktuális elem körül.
- Nyitott Sor fülnél másodpercenként `status`: ha a `playlist` verzió nő, újratölt;
  ha csak a `song` változik, csak a kiemelést teszi át.
- A sorokat egy LVGL-időzítő 30 ms-onként 8-asával építi fel, hogy az első elemek rögtön látsszanak.
- Az állomás/lista a `load "…" 0: +0` paranccsal kerül az aktuális elem mögé; „azonnal”-nál utána `play <song+1>`.

## Energiagazdálkodás

Az `apply_timer` minden futáskor meghívja a `pwr_tick()`-et, ami az LVGL tétlenségi idejéből
(`lv_display_get_inactive_time`) dönt: **BE → SÖTÉTÍTVE → KI**.

- **KI:** fényerő 0 (`bsp_display_brightness_set(0)`), `lv_display_enable_invalidation(false)`, `moode_set_active(false)`
  (a moOde-taszk nem kérdez le, csak parancsra fut), `esp_wifi_set_ps(WIFI_PS_MAX_MODEM)`.
- **Ébresztés érintésre:** a `lv_layer_top()`-on egy átlátszó „pajzs” nyeli el az első érintést,
  elengedéskor eltűnik – így az ébresztő érintés nem nyom meg gombot.
- **Ébresztés mozgásra:** az `imu.c` a gyorsulás változásából `ui_request_wake()`-et kér;
  lefordításnál `ui_request_sleep()`-et.
- A kérések csak jelzők; a kijelzőt mindig az LVGL taszk kapcsolja.
- **Miért nem `bsp_display_off()`?** Az a kijelzőt alvó módba is teszi (Sleep In), ilyenkor nincs TE jel,
  és a rajzoló taszk ráakad – így az ébresztési kérést sem dolgozza fel senki. AMOLED-en a 0 fényerő
  teljesen fekete; a kijelzővezérlő fut tovább, de rajzolás és SPI-forgalom nincs.

## Betűk

Az LVGL beépített Montserrat betűi nem tartalmazzák az ő, ű betűt. Ezért az Inter SemiBold be van ágyazva
(TrueType-ra alakítva, latin + Latin-1 + Latin Extended-A, kb. 52 KB), és a Tiny TTF futás közben rendereli.
Az LVGL-ikonok (`LV_SYMBOL_*`) a Montserratból jönnek tartalék betűként (`font->fallback`).

## Borító

1. A `moode` taszk észreveszi, hogy változott a `coverurl`, és szól a `cover` taszknak.
2. Letöltés PSRAM-ba (max. 2 MB), csak JPEG.
3. `esp_jpeg` dekódolás RGB888-ba, 1/2, 1/4, 1/8 kicsinyítéssel (a legkisebb, ami még ≥ 200 px).
4. Középső négyzet → 200×200 RGB565 borító.
5. 24×24-es átlag → bilineáris nagyítás 480×480-ra (ez az elmosás), sötétítés, vignetta.
6. Két pufferkészlet váltakozik, hogy a megjelenített kép ne íródjon felül.

## Partíciók

| Név | Méret |
|---|---|
| nvs | 24 KB |
| phy_init | 4 KB |
| factory | 4 MB |
