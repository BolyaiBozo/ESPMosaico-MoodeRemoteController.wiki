# Ütemterv

## Kész

**v0.1**
- Lejátszó: cím, előadó, rádió, pozíció- és hangerőgyűrű
- Lejátszás/szünet, stop (hosszú nyomás), előző, következő, némítás
- Tekerés és hangerő húzással, rezgéssel
- Wi-Fi-lista és billentyűzet a készüléken, moOde-cím (`moode.local` / kézi)
- Automatikus Wi-Fi-beállítás, ha a hálózat nem érhető el
- Induló képernyő a logóval, magyar ékezetes betűk

**v0.2**
- Borítókép középen, elmosott háttér
- Lefordításra szünet, visszafordításra folytatás
- Javítva: folyamatosan járó rezgőmotor

**v0.2.1**
- Javítva: a moOde HTML-kódolt karakterei (pl. „Sweat &amp;amp; Tears” → „Sweat & Tears”)

**v0.3**
- Kijelző sötétítése és kikapcsolása tétlenség után; az idő a Beállítások → Kijelző menüben állítható
- Ébresztés érintésre (az ébresztő érintés nem indít/állít meg semmit), mozdításra és visszafordításra
- Lefordításkor a kijelző is azonnal kikapcsol
- Kikapcsolt kijelzőnél nincs lekérdezés, a Wi-Fi takarékos módban van
- Javítva: kikapcsolás után nem ébredt fel (a kijelző altatása helyett most 0 fényerő)

**v0.4**
- Lista képernyő a hangerőgyűrű alsó résére koppintva, három füllel:
  - **Sor:** a lejátszási sor, az aktuális kiemelve, koppintásra oda ugrik
  - **Rádió:** állomások ábécérendben, elöl a legutóbbiak; koppintás: a mostani szám után, hosszan: azonnal
  - **Listák:** mentett listák; koppintás: a mostani szám után, hosszan: a sor cseréje
- Ékezetes és különleges karakterek a listákban (JSON `\uXXXX`)
- A lista sorai 8-asával épülnek fel, így az első elemek rögtön látszanak

## Tervben

### Lista
- [ ] Állomáslogók a rádiólistában
- [ ] Elem törlése a sorból

### Energia
- [ ] Mély alvás hosszabb tétlenség után (ébresztő láb és Wi-Fi-újracsatlakozás kérdése)
- [ ] Fogyasztás mérése bekapcsolt, sötétített és kikapcsolt kijelzővel

### Kijelző és kezelés
- [ ] Gyorsabb képernyőfrissítés (a teljes képkocka most kb. 0,2 mp)
- [ ] PNG-borító
- [ ] Magyar QWERTZ billentyűzet
- [ ] `get_volume` használata: a hangerőgyűrű tiltása, ha a forrás nem vezérelhető (pl. AirPlay, Bluetooth)

### Hálózat
- [ ] Több moOde-lejátszó felderítése a hálózaton (mDNS)

### Hardver
- [ ] Function gomb: némítás
- [ ] Interaction modul: LED-es hangerőcsík, érintőpadok Vol−/Vol+ gombnak
