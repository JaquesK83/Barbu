# Barbu

Scoreblad voor het kaartspel Barbu, als web-app voor Android en iPhone.

- 2 tot 10 spelers (kolommen), zoveel rondes als je wilt.
- Per ronde 5 rijen minpunten en 1 rij pluspunten. Je typt alleen cijfers; het teken volgt uit de rij.
- Totaal per ronde en de stand over alle rondes worden automatisch berekend.
- Nederlands, Frans en Engels; de app volgt eerst de taal van het toestel en onthoudt je keuze.
- Punten worden op het toestel bewaard en de app werkt offline.

## Online zetten

De app bestaat uit losse bestanden zonder build-stap en kan op elke https-host staan.
Met GitHub Pages: Settings → Pages → Deploy from a branch → `main`, map `/ (root)`.
(Bij een privé-repository vereist Pages een betaald GitHub-abonnement.)

## Installeren

- **Android**: open de link in Chrome → menu → *App installeren*.
- **iPhone**: open de link in Safari → deelknop → *Zet op beginscherm*.

## Lokaal draaien

`python3 -m http.server` en open http://localhost:8000
