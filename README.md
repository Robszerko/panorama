# Panoráma TV

Élő: https://robszerko.github.io/panorama/
Repo: Robszerko/panorama, main, index.html
Commit 2026-12-21: broadcast overlay (profi lower-third + ÉLŐ badge, töltőképernyő nélkül)
(előző: a207adc4c11bbeddfdc0f6365ebf3900f9f50c76)

- 150 kamera, nincs scroll, kameralista lapozós
- Jobb felső óra/dátum törölve; helyén pici, kép nélküli szöveges logó: PANORÁMA TV, alatta ÉLŐ szürke téglalapban fehér betűvel
- Zene: korábbi dallamok törölve, 8 pörgős szöveg nélküli dance szám random crossfade-del (Raving Energy, Laserpack, Brain Dance, Voxel Revolution, Realizer, Dance Monster, Ether Disco, Stringed Disco), Kevin MacLeod / Incompetech CC BY 4.0; lista: tracks-dance.json
- Fekete „TELJES KÉPERNYŐ” felirat ellen: szöveg sehol nincs a kódban, fullscreen gombnak nincs aria-label/title felirata és nem fókuszálható, vezérlés rejtve display:none + blur, videókon natív fullscreen/PiP affordance tiltva
- Vajpuha gyenge eszközön: egyszerre egy kamera dekódol és tölt; következő kamera csak 3 mp-pel váltás előtt készül elő első képkockáig, majd megáll (stopLoad), váltáskor indul; animáció/árnyék/filter kikapcsolva, időzítők 500 ms, időjárás csak aktuális/listaoldal kameráira, zene-előtöltés csak az utolsó 35 mp-ben, HLS max 480p és kisebb puffer gyenge eszközön
- Képfagyás-figyelő, natív play-jel elrejtve, váltás bizonyítottan futó képre
- Időjárás-ikon nappali/éjszakai a helyszín helyi ideje és napkelte/napnyugta alapján; helyszín pontos ideje alsó sávban, layer nélkül
- Teszt: test-jobb-logo-dance.js, test-layout.js, test-logo-valtas.js ALL PASS 1920x1080, 1280x720, 390x844; rAF próba 61 fps, max frame gap 17 ms (headless, nem Android TV)
- Patch: patch-jobb-logo-dance-60fps.py
- Backup: backup-2026-12-20-jobb-logo-dance-elott/
- Őszinte határ: plain cím crawler-másolata deploy után még régi változatot mutatott; GitHub main fájl tartalma ellenőrizve új. Végső próba Róbert Android TV-jén frissítés után (piros karika/fullscreen felirat).

## 2026-12-21 broadcast overlay
- Profi broadcast arculat: jobb fent PANORÁMA TV watermark (TV arany), alatta piros ÉLŐ badge fehér ponttal, jobbra igazítva
- Alsó lower-third sáv: helyszín neve nagyban, alatta helyszín/ország és helyi idő arannyal; jobb oldalt MINDEN időjárási adat jól láthatóan: ikon, hőmérséklet, állapot + hőérzet, szél, pára, nyomás hPa, napkelte/napnyugta, forrás — mobilon is minden kifér két sorban, semmi nincs elrejtve; sáv csak alul áttetsző gradiens, arany felső él, videót alig takar
- Helyszín-információ kompakt strap a sáv felett balra, arany éllel, olvasható háttérrel
- Töltőképernyő teljesen törölve: nincs connecting elem/felirat, kamera-hiba és fagyás némán vált, előző kép marad elöl, következő csak bizonyított képmozgás (currentTime halad) után úszik át — natív play/spinner/fekete soha
- Könnyű: időjárás/helyszín csak változáskor renderel (signature guard), óra csak változott szöveg, gyenge eszközön egy dekód, következő 3 mp-pel váltás előtt első képkockáig parkolva stopLoad-dal, animáció/filter/árnyék ki
- Teszt: test-broadcast-overlay.js ALL PASS 1920x1080, 1280x720, 390x844 (váltás közbeni screenshot shot-*.png), rAF 61 fps max gap 17 ms headless; régi tesztek is ALL PASS
- Patch: patch-broadcast-overlay.py · Backup: backup-2026-12-21-broadcast-overlay-elott/
- Őszinte határ: Android TV verdict Róberttől szükséges frissítés után (piros karika/fullscreen felirat/váltás).
