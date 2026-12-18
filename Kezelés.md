# Kezelés

## Lejátszó

| A készüléken | Látványterv |
|:---:|:---:|
| <img src="images/foto/foto-lejatszo.jpg" width="320" alt="Lejátszó fotó"> | <img src="images/lejatszo.png" width="320" alt="Lejátszó terv"> |

| Mozdulat | Hatás |
|---|---|
| Koppintás középen (a borítón) | lejátszás / szünet |
| **Hosszan (0,6 mp)** nyomva középen | stop, rezgéssel és „Leállítva” felirattal |
| Húzás a **belső** gyűrűn | tekerés a számban – elengedéskor ugrik |
| Húzás a **külső** gyűrűn | hangerő, 5 %-onként rezgő „kattanással” |
| Bal felső sarok | némítás be/ki |
| Jobb felső sarok | beállítások |
| Bal alsó sarok | előző szám (3 mp után előbb a szám elejére) |
| Jobb alsó sarok | következő szám |
| Kijelzővel lefelé letéve (1 mp) | szünet; visszafordítva folytatja |

## Érintési zónák

![Érintési zónák](images/zonak.png)

A gyűrűk vékonyak, ujjal nehéz eltalálni őket. Ezért **a lenyomás helye dönti el a módot**,
és húzás közben az ujj már bárhová mehet:

- a borítón belül (sugár < 100 px): lejátszás/szünet
- 100–147 px: tekerés
- 147 px-től a szélig: hangerő
- a hangerőgyűrű alsó rése (a hangerő és az idő felirata, alatta a ☰ jel): **lista**
- sarkok: gombok

| Tekerés | Hangerő |
|---|---|
| ![Tekerés](images/tekeres.png) | ![Hangerő](images/hangero.png) |

## Webrádió

![Rádió](images/radio.png)

Rádiónál felül az állomás neve, alatta az éppen szóló szám, a belső gyűrű szaggatott „ÉLŐ” sáv,
lent a formátum és a bitráta. Tekerni nem lehet.

## Lista: sor, rádió, mentett listák

A lejátszón **koppints a hangerőgyűrű alsó résére** (a hangerő és az idő felirata, alatta a ☰ jel).
Felül három fül van:

| Fül | Mit mutat | Koppintás | Hosszú nyomás |
|---|---|---|---|
| **Sor** | a lejátszási sor, az éppen szóló kiemelve | onnan folytatódik | – |
| **Rádió** | a moOde rádióállomásai ábécérendben, elöl az 5 legutóbbi | a mostani szám után jön | azonnal indul |
| **Listák** | a moOde-ban mentett lejátszási listák | a mostani szám után kerül a sorba | a sort lecseréli, és indul |

- Hosszú sornál az aktuális szám körüli 260 elem látszik.
- A sorok adagokban jelennek meg: az első néhány azonnal, a többi görgetés közben töltődik alá.
- Nyitott listánál a kiemelés követi a lejátszást; ha a sor megváltozik, a lista frissül.
- Ha a sor üres vagy nem szól semmi, a választott állomás/lista a sor végére kerül, és elindul.
- Rádió után a sor többi eleme nem indul magától (az élő adásnak nincs vége); a Sor fülön visszaugorhatsz.

## Beállítások

| Beállítások | Wi-Fi | moOde |
|:---:|:---:|:---:|
| <img src="images/foto/foto-beallitasok.jpg" width="240" alt="Beállítások"> | <img src="images/foto/foto-wifi.jpg" width="240" alt="Wi-Fi-lista"> | <img src="images/foto/foto-moode.jpg" width="240" alt="moOde címe"> |

A jelszót a billentyűzettel kell megadni (a látványterv szerint):

<img src="images/billentyuzet.png" width="240" alt="Billentyűzet">

- **Wi-Fi:** a lap megkeresi a hálózatokat (csak 2,4 GHz). Válassz, add meg a jelszót, majd ✓.
- **moOde lejátszó:** `moode.local` vagy kézzel megadott név/IP. A nevet jegyzi meg, minden csatlakozáskor
  újra feloldja, így nem baj, ha a moOde IP-címe változik.

> A billentyűzet jelenleg angol QWERTY kiosztású (az LVGL alapbillentyűzete). A terv magyar QWERTZ-t mutat.

## Induláskor

<img src="images/foto/foto-indulas.jpg" width="300" alt="Induló képernyő">

- Ha nincs beállított Wi-Fi, 1,5 mp után megjelenik a hálózatlista.
- Ha a mentett Wi-Fi kb. 30 mp-ig nem érhető el, a lap magától felajánlja a hálózatlistát,
  és közben a háttérben tovább próbálkozik.
- Ha a Wi-Fi megvan, de a moOde nem érhető el, a lejátszó ezt írja ki: „A moOde nem érhető el”.

## Sötétítés és kikapcsolás

| Állapot | Mikor | Mi történik |
|---|---|---|
| Sötétítve | 15 mp tétlenség után | fényerő 80 % → 15 %; érintésre visszaáll, a gombok működnek |
| Kikapcsolva | 30 mp után | kijelző ki, nincs rajzolás, nincs moOde-lekérdezés, Wi-Fi takarékos mód |

**Ébresztés:**
- **érintés** – az ébresztő érintés nem jut el a gombokhoz, így nem indít el és nem állít le semmit;
- **felemelés / megmozdítás** (gyorsulásmérő, kb. 0,25 g változás);
- ébredéskor azonnal frissül az állapot a moOde-ból.

**Kijelzővel lefelé** letéve azonnal kikapcsol (és szünetel a zene).

Nem kapcsol ki, amíg húzod a gyűrűt, a Wi-Fi-lista vagy a billentyűzet van nyitva, illetve az induló képernyőn.

**Beállítás:** Beállítások → **Kijelző** – koppintásonként vált: 10/20 mp, 15/30 mp, 30/60 mp, 1/2 perc,
mindig bekapcsolva. A választás megmarad újraindítás után is.

## Lefordítás beállítása

`main/imu.c`:

- `IMU_UP_SIGN`: ha fordítva működik (felfelé fordítva szünetel), írd `-1.0f`-re.
  Induláskor a log 5 sorban kiírja a gyorsulást (`gyorsulás: x=… y=… z=…`); felfelé fordítva a z-nek kb. +1-nek kell lennie.
- `FLIP_RESUME`: `0`, ha visszafordításra ne folytassa.
