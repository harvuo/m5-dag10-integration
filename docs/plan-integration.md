# Plan – Dag 10: Koppla ihop stad, väder och menyrekommendation

Denna plan täcker enbart de delar som återstår att implementera i huvudfilen (**TODO 2, 3 och 4**) för att knyta ihop vald stad med väderhämtning och rekommenderade rätter på den redan färdiga menyn.

---

## Övergripande plan

![Flöde](plan.jpg)

---

## 1. Händelse (vad användaren gör)

- **Formulärskick (`submit`):** Redan kopplat på `vaderForm` – stoppar sidomladdning och anropar `laddaVader()`.
- **Direkt val i listan (`change` – TODO 4):** En händelselyssnare kopplas till `stadVal` (`<select>`) så att `laddaVader()` körs omedelbart när användaren byter stad, utan att behöva klicka på knappen.
- **Race conditions:** Om användaren byter stad flera gånger i snabb följd startar flera parallella anrop, vilket hanteras av `hamtaVaderSenaste` (TODO 1).

---

## 2. Hämtning (vilka anrop och i vilken ordning)

Hela hämtningskedjan samlas i `laddaVader()` (**TODO 3**):

1. **Slå upp stad:** `hittaStad(stadVal.value)` hämtar stadsobjektet (med namn, `lat` och `lon`).
2. **Sätt laddningstillstånd:** Anropa `tillstand({ typ: "laddar" })`, vilket inaktiverar `vaderKnapp` och visar laddningsindikator i `#vader-resultat` via `visaTillstand`.
3. **Hämta väder (med skydd mot gamla svar):**
   - Kör `await hamtaVaderSenaste(stad)` (som internt anropar `hamtaVader(stad.lat, stad.lon, vaderFetch)`).
   - **Kontroll av aktualitet:** Om `svar.gammal` är `true` har användaren redan hunnit välja en ny stad – funktionen avslutas direkt med `return`.
4. **Hantera resultat eller fel:**
   - **Vid lyckat svar:** Anropa `tillstand({ typ: "klar", data: { stad: stad.namn, vader: svar.data } })`.
   - **Vid fel (`catch`):** Formatera felet (`fel instanceof Error ? fel.message : String(fel)`) och skicka till `tillstand({ typ: "fel", meddelande })`, vilket återställer knappen och visar en _"Försök igen"_-knapp kopplad till `laddaVader`.

---

## 3. Uppdatering (vad som ändras på sidan)

När `tillstand` anropas med `"klar"` körs `visaKlar` (**TODO 3**) som i sin tur anropar `tillampaRekommendation` (**TODO 2**):

- **Väderpanelen (`#vader-resultat`):**
  - `senastVader` uppdateras med det nya väderobjektet (så att `laddaMenyn()` också kan räkna om rekommendationen om menyn laddas in efter vädret).
  - `visaVader(container, stad, vader)` renderar stadens namn och aktuellt väder.
  - `visaRekommendation(vaderResultat, ...)` skriver ut rekommendationsrubriken i anslutning till vädret.
- **Menyn (`#meny-lista`):**
  - `rekommendera(vader, meny)` tar fram matchande rätter och sparar resultatet i `aktuellRekommendation` (vilket gör att markeringen även överlever framtida filtreringar i den redan färdiga `ritaMeny()`).
  - `markeraRekommenderade(lista, ...)` tar emot en array av rätt-ID:n (`ratter.map(...)`) och markerar de rekommenderade rätterna direkt i den befintliga DOM-listan.

# Testa i webbläsaren

## (1) byt stad flera gånger snabbt (Network: Slow 3G hjälper)

Väderinformationen för den senaste staden visas

## (2) Offline i Network och byt stad: du ska få felrutan med Försök igen

Felruta med försök igen

## (3) filtrera på lunch medan en rekommendation är aktiv

Rekommedationerna försvinner och bara luncherna syns

## (4) ladda om

Sidan laddas om med Stocklholm som förvalt samt menyn med 10 rätter och rekommendationer
