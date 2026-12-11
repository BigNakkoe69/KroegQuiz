# Kroegquiz 🍺

Speel je eigen pubquiz uit Canva of PowerPoint. De laptop is het grote scherm en speelt de muziek; iedereen doet mee op z'n eigen telefoon met een code. Fout antwoord = slok.

**Bestanden:** `index.html` (de hele app), `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.

## Online zetten (eenmalig, 5 minuten)

1. Maak op github.com een nieuwe **public** repository, bijvoorbeeld `kroegquiz`. Gebruik niet de repository van Hitster, maar een nieuwe.
2. **Add file → Upload files**: sleep alle vijf bestanden erin → **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch**, branch **main**, map **/ (root)** → Save.
4. Na een minuutje staat hij op `https://JOUWNAAM.github.io/kroegquiz/`.

Spotify-instellingen of een Client ID zijn niet nodig.

## Een quiz maken

1. Maak je quiz zoals altijd in Canva. Exporteer hem als **PDF** (Canva: Delen → Downloaden → PDF standaard).
2. Open de app op je laptop in **Chrome of Edge** en sleep de PDF in het vak *Sleep je PDF hierheen*. 94 dia's duurt zo'n halve minuut.
3. Je komt in de **controlestap**. De app heeft al gezocht naar:
   - **rondes** (rondetitels en je "4 rondes"-overzicht),
   - **vragen en antwoorden** (de "VRAAG"-dia's en de "ANTWOORD"-dia's erna),
   - **puzzels** zoals de Slimste Mens-ronde (de verbanden worden de antwoorden),
   - **dia's die bij elkaar horen** (opbouw-dia's worden één onderdeel met meerdere stappen).
4. Loop het na:
   - **Vraagtype**: open vraag, meerkeuze, waar/niet waar, aanwijzen op het plaatje, volgorde, schatten, 🍺 wie drinkt?, of alleen tonen.
   - **Goede antwoorden**: één per regel. Alternatieven zet je achter elkaar met `|` (`Luka Modric | Modric`). Kleine typfouten rekent de app goed.
   - **Tik op een dia** om aan te geven waar spelers beginnen met antwoorden of welke dia het antwoord laat zien, om te splitsen, om een nieuwe ronde te beginnen of om media toe te voegen.
   - **Per ronde**: individueel of 👯 teams, hoeveel slokken een fout kost, punten per goed antwoord, ⚡ snelheidsbonus, en de stijl (eigen dia's of app-stijl).
5. Alles wordt meteen bewaard op deze laptop.

### Muziek en filmpjes

Een PDF uit Canva bevat geen geluid of video. Voeg ze daarom in de controlestap toe:
- **Sleep een mp3/mp4 op de dia** waar hij moet starten, of tik op de dia → **Muziek of filmpje toevoegen**.
- Een **link** werkt ook: YouTube, SoundCloud of Spotify. Zet bij YouTube **Beeld verbergen** aan voor muziekvragen, anders zie je de titel.
- Vragen waar waarschijnlijk geluid bij hoort, staan in het **rood** met een 🎵-melding.
- Spotify-links spelen in de browser alleen het hele nummer als je op die laptop bent ingelogd bij Spotify; anders hoor je 30 seconden. Een mp3 of YouTube is het betrouwbaarst.

Tip: je filmpjes en audio uit Canva kun je downloaden door in Canva alleen die pagina als **MP4** te downloaden (Delen → Downloaden → MP4 → kies de pagina).

## Spelen

1. Klik bij je quiz op **▶ Spelen**. Je ziet een **code van 4 letters** en een QR-code.
2. Iedereen opent de link op z'n telefoon (of scant de QR), tikt **Meedoen met een code** en vult de code en een naam in. Later instappen kan ook.
3. Klik **Start de quiz**. De laptop gaat schermvullend (zet hem op de tv of beamer).
4. Bedienen: **→ / spatie** volgende, **←** vorige, **F** volledig scherm, **M** muziek pauzeren. Een presentatie-clicker werkt ook.

Hoe een vraag verloopt:
- Op de **vraag-dia** gaan de antwoorden open. De laptop laat zien wie al heeft geantwoord ✓. Met **🔒 Sluiten** sluit je eerder; een timer per vraag kan ook.
- Klik je door naar de **antwoord-dia**, dan gaan de antwoorden dicht.
- Daarna komt het **nakijkscherm**: iedereen ziet de antwoorden, en de app heeft al nagekeken. Tik op een antwoord of vakje om goed/fout om te zetten. ❓ betekent dat de app het niet weet (bijvoorbeeld bij plaatjes): tik het goed of fout. Onderaan staat **wie er moet drinken**, en elke telefoon laat het groot zien.
- Na elke ronde komt een **tussenstand** met ⭐ punten en 🍺 slokken, en aan het eind de **eindstand** met podium en de **🍺 dorstigste speler**.

Extra:
- **🍺 Slok** (bovenin): geef iemand op elk moment een extra slok, bijvoorbeeld in de lach-ronde. Zijn telefoon trilt en laat het zien.
- **🍺 Wie drinkt?** als vraagtype: geen antwoorden, jij tikt aan wie er moet drinken.
- **Teamronde**: de app maakt willekeurige teams met grappige namen. Je kunt husselen, het aantal teams aanpassen of spelers verplaatsen door op hun naam te tikken. Eén antwoord per team telt; iedereen in het team krijgt de punten (en de slokken).
- **Stoppen of laptop per ongeluk ververst?** De stand blijft bewaard. Klik op het startscherm op **↩ hervatten**; de telefoons verbinden vanzelf opnieuw.

## Goed om te weten

- Je quizzen staan in de browser van **die ene laptop** (inclusief media). Wis je je browsergegevens, dan zijn ze weg. Bewaar dus je PDF en mp3's.
- De verbinding met de telefoons loopt rechtstreeks via WebRTC (gratis dienst PeerJS). Op een streng school- of bedrijfsnetwerk kan dat haperen; zet dan iedereen op hetzelfde wifi-netwerk of op mobiele data.
- Animaties uit Canva (iets dat pas na een klik verschijnt) maak je zoals je al deed: als aparte dia's. De app ziet ze als stappen van één vraag.
