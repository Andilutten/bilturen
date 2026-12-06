# Bilturen

Ett litet 3D-bilspel i webbläsaren, byggt för Alma och Molly.

- Gå omkring i en blockig stad, kliv in i bilarna och kör, samla stjärnor.
- Klädskåp med frisyrer, kläder och prylar.
- Egna hus att gå in i och möblera (bara ägaren kan ändra, alla kan titta).
- Bensinmack, glasskiosk, café, affär, skola, brandstation, lekpark och bondgård.
- Spela tillsammans på varsin platta: öppna sidan på båda och välj vem du är i klädskåpet.

## Köra

Allt ligger i `index.html`. Öppna den via GitHub Pages (eller valfri statisk webbserver).
Lägg till på hemskärmen i Safari för helskärm.

## Spela tillsammans

Kopplingen görs med [PeerJS](https://peerjs.com). Deras gratis signalserver används bara för att
plattorna ska hitta varandra, sedan går spelet direkt mellan dem. `FAMILY_CODE` i koden avgör
vilka enheter som hamnar i samma stad.
