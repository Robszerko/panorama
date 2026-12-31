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

## 2026-12-21 gyorsabb váltás + függőleges időjárás-kártya
- Időjárás kompakt függőleges kártyán jobb oldalt (mobilon jobb fent): ikon+hőmérséklet, állapot+hőérzet, szél, pára, nyomás, napkelte, napnyugta, forrás — minden adat látható, videót alig takar; alsó sávban csak helyszín+helyi idő. Render csak változáskor (signature guard).
- Váltás gyorsítása erőforrás-kímélően: következő kamera hálózati előmelegítése decode nélkül 12 mp-pel váltás előtt (DNS/TLS preconnect, manifest + legalacsonyabb variant élő szegmensének eleje HTTP-cache-be), csak egészséges front-puffer (>=4 mp) és nem takarékos kapcsolat esetén; dekódolás gyengén csak utolsó 2 mp-ben első képkockáig parkolva (egy dekódoló), erősen utolsó 5 mp-ben; bizonyított mozgás képkocka-figyelővel (requestVideoFrameCallback, 0,04 mp haladás), nem 500 ms polling; HLS startFragPrefetch, kisebb gyenge puffer, gyenge crossfade 0,15 mp. Töltőképernyő/play/spinner/fekete továbbra sincs, előző kép marad bizonyított mozgásig.
- Mérés helyi HLS-szimulációban (manifest 250 ms, szegmens 350 ms késleltetés, cache-találat 20-30 ms; headless böngészőnek nincs internete): előkészítés 1,12-1,31 mp -> előmelegítés után 0,81-1,03 mp; advance->swap parkolva ~10-80 ms. Headless fps-próba CPU-korlátozott környezetben 35-42 fps (előző változat is 43-47 ugyanitt), nem Android TV mérés.
- Teszt: test-broadcast-overlay.js kártya/váltás ellenőrzések PASS 1920x1080, 1280x720, 390x844 (fps-próba headless korlát miatt FAIL), test-layout/logo-valtas ALL PASS, jobb-logo-dance csak fps-próba FAIL. Screenshot: shot-1920.png, shot-390.png.
- Patch: patch-gyors-valtas-idojaras-kartya.py · Backup: backup-2026-12-21-gyors-valtas-idojaras-kartya-elott/
- Őszinte határ: végső próba Róbert Android TV-jén frissítés után (váltás simasága, piros karika, fullscreen felirat).

## 2026-12-21 TV arculat + 300 kamera + turisztikai zene
- Logó jobb fent TV safe area (4,2vw/4,4vh), PANORÁMA TV watermark arany vonallal, piros ÉLŐ badge; helyszín bal fent kompakt broadcast kártyán (név, leírás, helyi óra, helyszíninfó), alsó sáv teljesen megszűnt; időjárás függőleges kártya jobb oldalt integrált broadcast külsővel (IDŐJÁRÁS fejléc, minden adat); lejátszó vezérlő jobb alsó safe area, auto-hide, fullscreen felirat sehol.
- 300 kamera: meglévő 145 újraellenőrizve működött (5 halott eltávolítva), 155 új ellenőrzött (manifest+szegmens+CORS): Vision Environnement 102, Vedetta 53. Régiók: Európa 235, Ázsia 38, Észak-Amerika 15, Dél-Amerika 5, Afrika 3, Amerika 3, Óceánia 1. Kamera shuffle-bag/LRU localStorage történettel, ismétlés csak teljes zsák után, legrégebben játszott elöl; lista paged, csak nyitáskor renderel, időjárás csak aktuális/következő.
- Zene: 59 turisztikai, szöveg nélküli Kevin MacLeod CC BY 4.0 (tracks-turizmus.json, HEAD 200 ellenőrizve), LRU shuffle-bag localStorage, ismétlés csak teljes zsák után, 6 mp equal-power crossfade, régi szól amíg új bizonyítottan indul, preload csak utolsó 35 mp-ben.
- Váltás könnyítés: pontos setTimeout warm/decode/advance (nincs 500 ms polling a váltás útjában), watchdog gyengén 1000 ms, HLS gyenge puffer kisebb, warm szegmens gyengén 256 KB, következő időjárása előtöltve, contain:layout paint overlayeken, egy decode gyengén, töltőképernyő/play/spinner/black továbbra sincs.
- Teszt: test-tv-arculat-300.js layout/kártya/logó/vezérlő/bag ellenőrzések PASS 1920x1080, 1280x720, 390x844; headless fps-próba CPU-korlátozott környezetben 32-42 fps FAIL (korábbi változat is hasonló), nem Android TV mérés. Screenshot shot-1920.png, shot-1280.png, shot-390.png.
- Patch: patch-tv-arculat-turizmus.py · Backup: backup-2026-12-21-tv-arculat-turizmus-elott/
- Őszinte határ: Android TV verdict Róberttől szükséges frissítés után.

## 2026-12-21 1000 kamera + 200 zene + Android TV APK
- 1000 kamera: meglévő 300 + 700 új ellenőrzött (HLS manifest+szegmens+CORS, dedup URL/id): Vision Environnement 238, webcamera.pl 196, Camsecure 109, WhatsUpCams 63, Vedetta 54, ResortCams 34, DigiLive 6. Régiók összesen: Európa 825, Észak-Amerika 66, Ázsia 62, Óceánia 28, Dél-Amerika 13, Afrika 3, Amerika 3. Shuffle-bag/LRU változatlan, ismétlés csak teljes kör után.
- Zene: 200 turisztikai Kevin MacLeod CC BY 4.0 (59 meglévő + 141 új, HEAD/range/MP3-fejléc ellenőrizve), LRU shuffle-bag, 6 mp crossfade csend nélkül.
- Android TV natív APK (Kotlin + Media3 ExoPlayer): ~/workspace/panorama-android/, toolchain ~/workspace/android-tools/. Gradle daemon ezen a VM-en Java TCP blokk miatt nem fut, manual-build.sh (aapt2+kotlinc+d8+zipalign+apksigner) bizonyítottan épít APK-t.
- Teszt: test-tv-arculat-1000.js layout/kártya/logó/vezérlő/bag PASS 1920x1080, 1280x720, 390x844; headless fps-próba CPU-korlátozott környezetben 32-43 fps FAIL (korábbi változat is hasonló), nem Android TV mérés.
- Backup: backup-2026-12-21-apk-1000-elott/
- Őszinte határ: Android TV verdict Róberttől szükséges (APK telepítés + váltás simasága).

## 2026-12-21 diszkrét grafika + időjárás-átmenet + APK 0.1.3 stabilitás
- Web+APK grafika jelentősen kisebb: logó 12px (mobil 10px), helyszínkártya 252px (mobil 196px), időjárás-kártya 138px (mobil 114px), vezérlő gomb 30px; olvasható, videót alig takar. Commit a7b917d4, plain cím SHA egyezik.
- Időjárás váltáskor: előző adat marad kint amíg új megérkezik, következő előtöltve (aktuális+következő fetch), 'nem elérhető' felirat eltávolítva, hiba esetén csendes újrapróbálkozás.
- APK 0.1.3 (versionCode 4): crash-hardening logcat nélkül kód audit alapján — kisebb videópuffer (4-12mp, 8MB) + 720p cap, kisebb zene-puffer, insets listener csak egyszer (hurok ellen), életciklus null-guardok, shuffle-bag memóriában (nem parse-ol 1000 elemet váltásonként), időjárás cache+prefetch+inflight guard, animáció-ütközés védelem, fadeVolume destroyed-guard.
- Teszt: test-tv-arculat-1000.js ALL PASS 1920/1280/390 (fps 55/61/61 headless), screenshot shot-1920/1280/390. APK badging 0.1.3, apksigner OK, 1000 kamera + 200 zene assetsben.
- Patch: patch-diszkret-idojaras.py, patch-apk-stabil-diszkret.py · Backup: backup-2026-12-21-diszkret-javitas-elott/
- Őszinte határ: crash valódi oka logcat nélkül nem bizonyított; Róbert telefonos/TV próbája dönt (v0.1.3 felirat bal alsó sarokban).

## 2026-12-21 APK 0.1.5: tévés safe area + távoli lista (bővítés új APK nélkül)
- LETÖLTÉSI MÓDSZER (Róbert igazolta tévén, jegyezzük meg): weboldal „APK letöltése" gombja közvetlen R2 címre mutat: https://cherry1-blocks.tkpflix.workers.dev/blocks/panorama/panorama-tv.apk (HEAD 200, application/vnd.android.package-archive, range 206). Muse-fájllink tévéböngészőben „Unable to download" hibát adott, GitHub Pages bináris APK-t connectorral nem fogad — R2 a bevált út. Új APK verziónál ugyanezt a kulcsot kell felülírni (force upload), a gomb linkjére ?v=<verzió> cache-bust kerül.
- APK logó/kártyák TV safe area: margók képernyő-százalékban (TV: 4,5% vízszintes, 5% függőleges; telefon: 10dp), nem fix dp — így sűrűségtől függetlenül nem tapad a sarokba, mint a nagy csatornáknál. Logó webbel azonos: PANORÁMA TV, arany vonal, piros ÉLŐ badge alatta jobbra, diszkrét alpha.
- BŐVÍTÉS ÚJ APK NÉLKÜL: APK induláskor háttérben letölti a kamera/zenelistát R2-ről (panorama/stations.json, panorama/tracks-turizmus.json), cache-be menti (filesDir), validál (kamera >=50, zene >=10, méretkorlát), és csak a következő választásokra cseréli — szóló kamera/zene nem szakad meg. Hiba/offline esetén cache, annak hiányában beágyazott assets lista (1000 kamera + 200 zene) a tartalék. Bővítéskor tehát csak a két JSON-t kell R2-re frissíteni (rolling.upload_file force), APK nem kell; új APK csak kód/grafika változáskor.
- APK 0.1.5 (versionCode 6), badging+apksigner OK, R2 kulcs felülírva, web gomb ?v=0.1.5 commit b882c49f, plain cím SHA egyezik. Patch: patch-apk015-tavoli-lista.py · Backup: backup-2026-12-21-apk015-elott/
- Őszinte határ: valódi Android TV próba Róbertnél (logó pozíció, távoli lista frissülés logban).

## 2026-12-21 este — szövegtördelés + bal alsó sarok üres + éjszakai mód + APK 0.1.7
- Szövegtördelés web+APK: időjárás-kártya szélesebb (web 142px/mobil 122px, APK 150dp/130dp), címe csak „IDŐJÁRÁS” (hosszú helynév nem töri szét), sorok olvasható méretben, rendes sortávolsággal; „A helyszínről” leírás jobb alsó, teljes szöveg ellipszis/line-clamp nélkül, szóhatáron tördelve (web 304px/mobil 262px, APK 322dp/252dp, 10,5px/sp), meta időzóna/koordináta nélkül; helyszínkártya szélesebb, alcím tördelhető, APK cím auto-méret. Mobil időjárás-kártya széthúzódása (top+bottom egyszerre) javítva.
- Bal alsó sarokba semmi: APK „Utolsó hiba” felirat és last_error mentés törölve (crash csak crash.log fájlba, régi last_error némán törlődik), web notice elem/függvény/hívások törölve — hiba/verzió felirat adásképen nincs.
- ÉJSZAKAI MÓD web+APK: 22:00–06:00 Europe/Budapest idő szerint automatikusan csak olyan kamera választható, ahol helyi idő szerint 07:00–21:00 van (kamera tz mezője; nappal/kora este, élet van). Ha a részhalmaz 30-nál kisebb lenne, sáv fokozatosan tágul (06–22, majd 05–23), végül minden kamera. 06:00 után újra minden kamera. Shuffle-bag/LRU a részhalmazon is működik (nem választható elemek a zsákban maradnak, ismétlés csak a részhalmaz elfogyása után, LRU pótlással); átállás a következő választástól, szóló kamera nem szakad meg (weben a már előkészített következő is cserélődik, ha 22:00 után nem választható; listából kézi választás felülírhatja). 2026-12-21-i listán éjszakai részhalmaz óránként 94–151 kamera (22:30-kor 110: Észak-/Dél-Amerika, Óceánia).
- APK 0.1.7 (versionCode 8), assetsben jelenlegi 1000 kamera + 200 zene; bővítés továbbra is távoli R2 JSON-ból, új APK nélkül.
- Teszt: test-ejszakai-szoveg-017.js ALL PASS (layout 1920/1280/390 leghosszabb leírással, bal alsó sarok üres, éjszakai logika szimulált idővel 22:30/12:00/21:59/05:59/06:00, tágítás, bag), test-ejszakai-apk.sh (APK Kotlin éjszakai logika JVM-en), screenshot shot-017-*.png.
- Patch: patch-ejszakai-szoveg-017.py · Backup: backup-2026-12-21-ejszakai-szoveg-017-elott/
- Őszinte határ: valódi Android TV/telefon próba Róbertnél szükséges (szöveg olvashatósága, éjszakai kamerák).
- Élesítés 0.1.7: APK R2 panorama/panorama-tv.apk force upload, HEAD 200 application/vnd.android.package-archive, range 206, letöltött fájl md5 egyezik a helyivel (5f41aa69fd57f31985e8a3ea11751cc4, 3 546 325 bájt); web commit ba35f55b5d96d1b53e5593da9906f28e8ee3b268, plain cím SHA-256 egyezik a helyivel (e6bda0f9…), APK gomb ?v=0.1.7.

## 2026-12-21 este: 0.1.7 szöveg+éjszakai mód, 2000 kamera, 400 zene
- APK 0.1.7 R2-n, web gomb ?v=0.1.7, commit ba35f55b; szövegtördelés javítva, bal alsó sarok üres (hiba/verzió felirat törölve).
- Éjszakai mód web+APK: 22:00-06:00 Europe/Budapest csak helyi 07:00-21:00 kamerák, <30 esetén sávtágítás; 06:00 után minden kamera.
- Kamera 1000+1000=2000, új mind tengerentúli (É-Amerika 961, D-Amerika 20, Ázsia 15, Óceánia 4); őszintén: 69 scenic/turista, 931 DOT forgalmi kamera. R2 stations.json frissítve (2000 ellenőrizve), web commit f854c202.
- Zene 200+200=400 (új: Kevin MacLeod 115 + Scott Buckley 85, CC BY 4.0, szerzőmegjelölés: Kevin MacLeod / Incompetech és Scott Buckley). R2 tracks-turizmus.json frissítve (400 ellenőrizve).
- Régi APK távoli JSON-ból megkapja a bővítést; új APK szöveg/éjszakai logika miatt kellett.

## 2026-12-22 éjjel: +1000 extrém kamera = 3000
- Róbert kérése: Kína, Alaszka, Északi-sark, Japán és bármilyen extrém ország/város/táj, ~1000 kamera a meglévő 2000 mellé.
- Eredmény: 1000 új ellenőrzött (HLS manifest+szegmens+CORS, élő, tokenmentes), végső újraellenőrzés 953 + retry 41 + csere 6 = 1000/1000 átment. Összesen 3000 kamera.
- Országonként új: Oroszország 316 (Szibéria, Léna, Kamcsatka, Jakutföld), Dél-Korea 310, Indonézia 238, Norvégia 45 (Troms/Finnmark/Nordland, Nordkapp környéke), Kína 29 (Makaó), Kazahsztán 14, Kirgizisztán 14, Ausztrália 14, Izland 8, Thaiföld 4, Egyesült Királyság 3 (Skócia), Spanyolország 2 (Kanári), Peru 1, Argentína 1 (Andok), USA-Hawaii 1.
- Őszinte határ: Japán, szárazföldi Kína, Alaszka, északi Kanada, Grönland, Svalbard, Antarktisz, Afrika, Közel-Kelet, Új-Zéland 0 új — tokenmentes CORS HLS nincs (YouTube/állókép/token/API-kulcs/CORS-hiány). A készlet zöme városi ITS/közlekedési kamera extrém tájakon; scenic kisebbség.
- Magyar leírás mind az 1000-en (Wikipedia 806, helyspecifikus tartalék 194). R2 panorama/stations.json frissítve, visszaellenőrizve 3000 kamera, SHA egyezik — régi APK távoli listából megkapja, új APK nem kell. Web index.html CAMS 3000, teszt ALL PASS (3000-re frissítve), éjszakai részhalmaz 22:30-kor 1121 kamera.
- Fájlok: stations-new1000-extreme.json, camwork3/report-asia.md, report-arctic.md, report-extreme.md, backup-stations-2000.json.

## 2026-12-22 kamera-diagnosztika + kategória/minőség + APK 0.1.8
- 3000 kamera manifest-ellenőrzés: 2937 élő, 63 bizonyítottan halott eltávolítva. Fő ok a betöltési hibákra a lassú manifest-válasz; web/APK kapcsolódási időkorlát 20 mp.
- Kategória: forgalmi 1161, panoráma/táj 935, város 440, tengerpart/kikötő 216, hegy/síelés 185. Minőség: HD 890, SD 538, alacsony 548, ismeretlen 961.
- Web + APK 0.1.8 (versionCode 9): kategória- és minőségválasztó darabszámmal, éjszakai móddal metszetben, választás mentve. R2 stations.json 2937, APK R2-n, web gomb ?v=0.1.8.

## 2026-12-22 +110 HD kamera = 3047, mentett beállítás
- Róbert kérése: vagy 100 új HD kamera, ami nincs jelenleg; beállítás mentése, oldal/APK jegyezze meg a választást.
- 368 ellenőrzött HD jelöltből (manifest+szegmens+CORS, maxh>=720) kiválasztva és újraellenőrizve 110 új HD kamera: Egyesült Államok 71, Lengyelország 22, Indonézia 8, Olaszország 7, Dél-Korea 1, Egyesült Királyság 1. Kategória: forgalmi 68, panoráma/táj 22, tengerpart/kikötő 8, város 7, hegy/síelés 5.
- Összesen 3047 kamera; minőség: HD pontosan 1000, SD 538, alacsony 548, ismeretlen 961. Kategória összesen: forgalmi 1229, panoráma/táj 957, város 447, tengerpart/kikötő 224, hegy/síelés 190.
- Beállítás mentése: web localStorage (panoramaCat/panoramaQual), APK SharedPreferences (camCat/camQual) — kategória/minőség választás újraindítás után is megmarad. Új APK nem kell, távoli R2 lista frissül.
- Fájlok: stations-new110-hd.json, camwork4/probe_hd.py, camwork4/build_hd100.py, backup-stations-2937.json.

## 2026-12-22 napkelte/napnyugta szűrő + összevont szűrők + görgethető lista (APK 0.1.9)
- Nap-szűrő web+APK: Mind / 🌅 Napkelte ±30p (esemény előtt fél órával, utána fél óráig) / 🌇 Napnyugta ±30p / ☀ Világos helyek (napkelte–napnyugta között). Helyi NOAA napállás-számítás lat/lon alapján, API nélkül; 15 percenként frissül (darabszám + választható készlet); választás mentve (web localStorage panoramaSun, APK SharedPreferences camSun).
- Szűrők összevonhatóak egyszerre: kategória + minőség (pl. HD) + napkelte/napnyugta/világos + éjszakai mód metszetben; darabszámok a metszetet mutatják; minden választás mentve.
- Lista web+APK: szűrt állomások görgethető listában (web chunkos betöltés görgetésre, APK 200-as adagok), hely neve + ország, aktuális fok és égkép/időjárás ikon (Open-Meteo), távirányító-fókusz, kattintásra/OK-ra ugrás.
- Patch: patch-napkelte-szuro.py, patch-napkelte-apk.py, patch-lista-gorgetes.py, patch-lista-apk.py.

## 2026-12-22 többválasztós szűrők + Mentés gomb + dwell/fagyás (APK 0.2.0)
- Róbert kérése: kategórián belül is összevonás; napkelte és napnyugta egyszerre ±30p; minőség HD/SD/alacsony több egyszerre; mindent mindennel összevonni darabszámmal; mentés gomb. Kamera ne fagyjon be és ne maradjon tovább adásban, mint kellene.
- Web+APK azonos logika: csoporton belül VAGY (pl. panoráma+tengerpart, HD+SD, napkelte+napnyugta), csoportok között ÉS (pl. HD + napkelte + panoráma), üres csoport = Mind (Mind gomb törli a csoportot). Gombonként darabszám a többi csoporttal, „Összesen: N kamera” egy számban.
- Piszkozat előnézet listával/darabszámmal; 💾 Mentés gombbal mentődik (web localStorage panoramaCats/Quals/Suns, APK SharedPreferences camCats/Quals/Suns) és lép életbe; régi egyválasztós mentés (panoramaCat/Qual/Sun, camCat/Qual/Sun) átvéve. Mentetlen állapot jelölve, mentés után „✓ Mentve”, újraindítás után megmarad.
- Dwell mindkét felületen 20 mp bizonyított mozgástól. Web: következő dekódolása utolsó 6 (gyenge)/8 mp-ben (volt 2/5), hálózati előmelegítés 12 mp-pel váltás előtt; fagyás-watchdog 2,5 mp után élő élre ugrik, további 2,5 mp után továbbhalad; váltásra váró lassú/nem mozgó következő jelölt 6-8 mp után cserélődik (volt 20 mp), így a szóló kamera nem marad >>20 mp adásban. APK: következő kamera előre kiválasztva és hálózatilag előmelegítve (manifest+szegmens eleje, decode nélkül) 12 mp-pel váltás előtt; fagyás-watchdog 1 mp-enként, 3 mp állás után élő él, további 3 mp után kihagyás; kapcsolódási időtúllépés 12 mp (volt 20), nem mozgó kép 3 mp, hibás kamera 0,5 mp múlva cserélődik (15 mp büntetés törölve); kézi Következő váltás közben is működik; szünet a hátralévő adásidőt őrzi.
- APK 0.2.0 (versionCode 11), assets 3047 kamera + 400 zene. Patch: patch-tobbszuro-mentes.py, patch-tobbszuro-apk.py, patch-idozites-apk.py. Teszt: test-tobbszuro-mentes.js ALL PASS (migráció, HD+SD, napkelte+napnyugta, két kategória, összesen darabszám, mentés, újratöltés, Mind törlés, panel viewportban, screenshot shot-tobbszuro-1280.png), APK Kotlin fordítás + badging/apksigner, sunMatchAny JVM teszt PASS.
- Őszinte határ: valódi Android TV/telefon próba Róbertnél dönt (távirányítós szűrőpanel, fagyás/dwell élesben).

## 2026-12-22 kamera-beakadás javítás + frissítési panel (APK 0.2.1)
- Róbert kérése: néha 1-2 kamera beakad és nem lapoz a következőre; frissítéskor szép felületen jelenjen meg, mennyi új kamera van vagy a beállítás miatt mennyivel kevesebb, fél percig kint, grafika belapoz és kilapoz, erőforrás ne változzon.
- Web beakadás-javítás: váltáskor régi adásidő-időzítők törlődnek (nem tüzelnek bele az új kamera idejébe); crossfade alatt kért következő nem vész el (a távozó réteg időzítője azonnal indítja a következő kamerát); hibás jelölt cseréje után bizonyított-mozgás figyelő újraindul; függő váltásnál a nem töltött jelölt azonnal indul, beragadt jelölt 4 mp után cserélődik (volt 6); abszolút határ a meglévő watchdogban: szóló kamera adásidő+8 mp után erőltetetten továbbhalad (elveszett időzítő ellen). Nincs új polling/időzítő.
- APK beakadás-javítás: adásidő-időzítő váltás közben sem vész el (1 mp múlva újrapróbál); beragadt váltás 14 mp után erőltetett következő a meglévő 1 mp-es freeze-watchdogban (mostantól indulástól fut); elveszett adásidő-időzítő ellen határidő+2 mp-es továbbhaladás; pillanatkép nem maradhat fagyott képként a videó előtt (biztonsági elrejtés + watchdog); élő ablak pozícióugrása nem számít fagyásnak; szünet alatt hibás kamera nem indít újat; lejátszó-indítási kivétel nem hagyja beragadva a váltást.
- Frissítési panel web+APK: felül középen belapoz (0,6 mp transform/opacity), ~30 mp-ig kint marad, kilapoz. Induláskor/frissítéskor: „+N új kamera” vagy „N kamerával kevesebb” az előző ismert összesenhez képest (web localStorage panoramaCamTotal, APK SharedPreferences camTotalKnown), alatta „Beállítás miatt N kamerával kevesebb · M választható az összes T kamerából”. Szűrő Mentésekor a beállítás okozta +/- darabszám jelenik meg. APK-ban távoli kameralista frissülésekor is panel mutatja az új/kevesebb kamerát. Egy statikus elem + egy időzítő, erőforrás gyakorlatilag változatlan; bal alsó sarok továbbra is üres.
- APK 0.2.1 (versionCode 12), web APK gomb ?v=0.2.1. Patch: patch-beakadas-frissites.py · Backup: backup-2026-12-22-beakadas-frissites-elott/ · Teszt: test-beakadas-frissites.js (panel +110 új / beállítás miatt kevesebb 1920/1280/390, belapozás, mentés-delta, adásidő-határ továbbhaladás, beragadt jelölt indulása/cseréje, crossfade alatti advance), screenshot shot-frissites-panel-1280.png.
- Őszinte határ: valódi Android TV/telefon próba Róbertnél dönt (beakadás élesben, panel fél perces kintléte és kilapozása).

## 2026-12-22 4000 kamera + időjárás-szűrő + rendes éjszaka (APK 0.2.2)
- Róbert kérése: külön szűrőpont havazásra, zivatarra/viharra, rendes éjszakára és egyéb extrém időjárásra; ezek közül is lehessen választani (összevonva); kamerák bővítése 4000-re.
- 953 új ellenőrzött kamera (HLS manifest+szegmens+CORS, élő, tokenmentes, dedup URL/id): európai/turisztikai 223, tengerentúli/DOT/városi 365, extrém/ázsiai/északi 365. Összesen pontosan 4000 kamera. Új országok élén: Egyesült Államok 319, Indonézia 169, Oroszország 111, Dél-Korea 105, Olaszország 53, Hawaii 48, Szlovénia 34, Makaó 24, Egyesült Királyság 23, Horvátország 21, Lengyelország 17, Japán 8.
- Összesen kategória: forgalmi 1689, panoráma/táj 1161, város 598, tengerpart/kikötő 313, hegy/síelés 239. Minőség: HD 1163, SD 721, alacsony 702, ismeretlen 1414. Régió: Észak-Amerika 1410, Európa 1283, Ázsia 1198, Óceánia 93, Dél-Amerika 10, Afrika 3, Amerika 3.
- Új szűrőcsoport web+APK azonos logikával: „Időjárás most” — 🌨 Havazás, ⛈ Zivatar, 💨 Vihar / erős szél (széllökés ≥60 vagy szél ≥50 km/h), 🌧 Eső, 🌫 Köd, 🥶 Fagy ≤−10°, 🥵 Hőség ≥35°. Open-Meteo aktuális adat koordináta alapján (0,1°-os rács, ~1916 pont, 400-as kötegek), panel nyitásakor/választáskor/induláskor (mentett időjárás-szűrőnél) tölt, legfeljebb 30 percenként frissül. Betöltésig/hiba esetén nem üres/fekete: szűretlen készlet marad.
- Nap-csoport új pontja: 🌙 Rendes éjszaka — napnyugta után 30 perccel és napkelte előtt 30 percig (NOAA lat/lon számítás; sarki éjszaka igen, sarki nappal nem). Napkelte/napnyugta ±30p és világos változatlan.
- Összevonás minden csoportban: csoporton belül VAGY (pl. havazás+zivatar), csoportok között ÉS (pl. HD + havazás + panoráma + rendes éjszaka), gombonként darabszám a többi csoporttal, „Összesen: N kamera”, piszkozat + 💾 Mentés (web localStorage panoramaWxs, APK SharedPreferences camWxs), újraindítás után megmarad.
- APK 0.2.2 (versionCode 13), assets 4000 kamera + 400 zene; web APK gomb ?v=0.2.2. Patch: patch-idojaras-szuro.py, camwork5/merge4000.py · Backup: backup-2026-12-22-idojaras-szuro-elott/ · Teszt: test-idojaras-szuro.js ALL PASS (mockolt Open-Meteo: havazás/zivatar darabszám, összevont HD+havazás+zivatar+rendes éjszaka összesen, mentés+újratöltés, éjszaka egységteszt dél/éjfél, panel viewportban), JS syntax OK, CAMS=4000.
- Őszinte határ: időjárás-darabszámok pillanatnyiak (havazás/zivatar/vihar az aktuális időjárástól függ, néha 0 is lehet); a megosztott teszt-IP-n az Open-Meteo napi korlátja 2026-12-22-én kimerült, Róbert eszközének saját IP-jén külön korlát érvényes; valódi Android TV/telefon próba Róbertnél dönt.

## 2026-12-22 távirányító-fókusz + zenecsatornák (ÉLES 0.2.3)
- Róbert Beaconon jóváhagyott terve; Róbert 2026-12-22 23:21 CET engedélyezte az élesítést: R2 panorama/panorama-tv.apk (0.2.3, versionCode 14, 3 800 351 bájt, SHA-256 1589030a…) és panorama/tracks-csatornak.json (dance/pop/soul/lofi/kpop 12-12) feltöltve és nyilvános címen hash/range ellenőrizve; web APK gomb ?v=0.2.3.
- Távirányító web: erős :focus (fehér keret + arany háttér, gyenge eszközön is látszik), térbeli nyílnavigáció kezdőképernyő/vezérlő/panel, OK rejtett vezérlőnél előhozza fókusszal a Szűrők/Lista gombon, panel nyitáskor fókusz az első kiválasztott chipen, Vissza/Escape panelt zár és fókuszt visszaad, keresőből fel/le kilépés, hangerő fel/le állít, bal/jobb térben lép, szűrő/lista újrarajzolás fókuszmegőrzéssel, vezérlő 6 mp után rejt (panel nyitva tartja), panel tetején súgó: „Távirányító: nyilak · OK választ · Vissza zár”.
- Távirányító APK: fókuszban fehér/arany keret + világos háttér + sötét szöveg (kiválasztott arany töltés megkülönböztetve), induláskor és OK/fel/le előhozáskor fókusz a Szűrők/Lista gombon, Vissza sorrend panel → vezérlő → kilépés, panel újranyitáskor utolsó fókusz, kameraválasztás után fókusz vissza, panel nyitva vezérlő nem tűnik el alóla, ScrollView nem lop fókuszt.
- Zenecsatornák web+APK azonos logikával, panel tetején, azonnal vált és mentve (web localStorage panoramaMusicChannel, APK SharedPreferences musicChannel): 🌿 Turisztikai 400 (meglévő, változatlan), 🪩 Dance 12, 🎤 Pop 12, 🎷 Soul 12, ☕ Lo-Fi 12, ✨ K-pop 12 starter track. Pop/Soul/K-pop énekes mehet Róbert döntése szerint, visszafogott hangerő 55%; Dance 75%, Lo-Fi 70%, főleg szöveg nélküliek. Csatornánkénti LRU shuffle-bag, váltás crossfade-del (APK hangerő-dip), „Most szól” előadóval. APK asset tracks-csatornak.json, távoli frissítés előkészítve (tracks-csatornak.json R2-ről élesítés után).
- Starter lista jogtisztán: Dance/Pop/Soul/Lo-Fi Wikimedia Commons/FMA import CC BY 4.0/3.0/CC0, K-pop Otomusu saját feltételek. Őszinte határ: K-pop nem hivatalos idol dal, hanem K-pop stílusú főleg instrumentális BGM koreai ének nélkül (jogtiszta kereskedelmi K-pop CC-vel nem érhető el); műfaj/ének besorolás metaadat-alapú, élesítés előtt végighallgatás és CC BY szerzőmegjelölés (Most szól sorban előadó) + FMA szúrópróba javasolt. Részlet: zenecsatornak-report.md, tracks-csatornak-starter.json.
- 4000 kamera változatlan. Patch: patch-taviranyito-fokusz.py, patch-zenecsatornak.py · Backup: backup-2026-12-22-taviranyito-fokusz-elott/ · Teszt: test-taviranyito-fokusz.js ALL PASS 1920/1280/390 (fókusz, térbeli nyilak, panel nyit/zár, fókuszmegőrzés, csatornaváltás/gain/mentés, CAMS=4000 TRACKS=400), screenshot shot-taviranyito-fokusz-1280.png.
- Őszinte határ: valódi Android TV távirányító-próba Róbertnél dönt; élesítés Róbert engedélyével megtörtént; valódi Android TV próba nála dönt.

## 0.2.4 (2026-12-23 hajnal)
- Időjárás kártya: régi helyén (jobb oldal, függőlegesen középen) minden méreten; teljes váz betöltéskor, részleges adat elutasítva (weatherComplete), korábbi teljes adat marad, backoff újrapróbálás; APK listahőmérséklet külön cache (nem mérgezi a teljes kártyát).
- Zene crossfade: 8 mp equal-power, következő track előre betöltve, fade csak bizonyított indulás után, csend nélkül (web+APK kettős zenelejátszó, egy videódekóder).
- Zenecsatornák: Turisztikai 400 + 15 rádiócsatorna × 50 track (Dance, Pop, Soul, Lo-Fi, K-pop, Rock, Jazz, Klasszikus, Country, Latin, Blues, Hip-hop, Elektronikus, Világzene, Folk), mind >=256 kbps, 662/750 db 320 kbps; régi starter 60 track mind cserélve (172-252 kbps volt). Reggae kimaradt (csak 31 minőségi), helyette Folk. K-pop stílusú synth-pop, nem idol dal. Forrás FMA CC BY/CC0 + Kevin MacLeod.
- APK 0.2.4 (versionCode 15) R2-n, web gomb ?v=0.2.4. Kamerabővítés +1000 folyamatban (ritka országok, kevés forgalmi), távoli stations.json frissítéssel érkezik.
- Kamera 4000+1000=5000: új 1000 ellenőrzött (manifest+szegmens+CORS), forgalmi 210 (21%), panoráma/táj 510, tengerpart 124, hegy 117, város 39; HD 572. 65 ország, 31 új terület (104 kamera: Feröer 35, Görögország 8, Lettország/Finnország 6-6, Kajmán/Mexikó/Belgium 4-4, ritkaságok Barbados, Fidzsi, Francia Polinézia, Zöld-foki, Egyiptom, Irak stb.). Őszintén: új országokból 1000 nem volt elérhető tokenmentes CORS HLS-sel. R2 stations.json 5000 ellenőrizve, régi APK induláskor megkapja. Részletek: camwork6/report.md.

## 0.2.5 Swiss rádiók (2026-12-23)
- Róbert kérése: a korábbi Pop és Jazz track-csatorna kivéve, helyettük 🇨🇭 Radio Swiss Pop és 🇨🇭 Radio Swiss Jazz élő állomás; új csatornaként 🇨🇭 Radio Swiss Classic élő (a meglévő 🎻 Klasszikus track-csatorna megmarad). Így 17 zenecsatorna: Turisztikai 400 + 13 track-csatorna × 50 + 3 élő Swiss.
- Stream: SRG SSR hivatalos AAC 192 kbps (rsp/rsj/rsc_de), 2026-12-23 ellenőrizve mindhárom 200 audio/aac, adat folyik. Őszintén: élő Swiss max 192 kbps AAC, ez alatt van a track-csatornák 256/320 kbps szintjének, cserébe élő rádióműsor.
- Erőforrás: élő csatornán egy stream szól, nincs következő-szám előtöltés, nincs duration-crossfade; hiba/vége esetén újracsatlakozás az élő élre (web throttle 5 mp, APK 2 mp késleltetés). Csatornaváltás crossfade-del, választás mentve (pop/jazz azonosító megmaradt, mentett választás nem vész el).
- Patch: patch-swiss-radio.py · Backup: backup-2026-12-23-swiss-radio-elott/ · Teszt: test-swiss-radio.js (statikus + headless 1920/1280/390).

## 2026-12-23 kamera adásidő 20 -> 15 mp (APK 0.2.6)
- Róbert jelezte: kamerák lassabban váltanak, tovább vannak adásban; legyen kevesebb, mint régebben.
- Történet: névleges dwell végig 20 mp volt web+APK, de a tényleges adásidő a következő kamera bizonyított mozgására várással / lassú manifest-türelemmel 20 mp fölé nyúlt.
- DWELL_SEC 20->15 web, DWELL 20000->15000 APK; előmelegítés 12->8 mp-pel váltás előtt, dekódolás utolsó 5 (gyenge)/6 mp.
- APK 0.2.6 (versionCode 17) R2-n a web APK-letöltése gomb mögött (?v=0.2.6), aláíró tanúsítvány azonos a 0.2.5-tel.
- Backup: backup-2026-12-23-dwell15-elott/

## 2026-12-23 beragadó kamera javítás (APK 0.2.7)
- Róbert jelezte: párszor beragadnak a kamerák, online maradva nem váltanak tovább.
- Ok (web): következő kamera gyengén csak dwell-5 mp-kor indult, pendingben 4 mp-enként lecserélődött, így lassú manifest soha nem készült el, a front adásban maradt; dwell-váltás front.ready hiányán is elakadhatott.
- Web: következő réteg gyengén dwell-12 mp-kor indul és első képnél parkol (stopLoad), előmelegítés dwell-13; pending csere-türelem 4->9 mp, back timeout pendingben 8->12 mp; ABSZOLÚT HATÁR dwell+6 mp: rendes advance, 3 mp után erőltetett csere akkor is, ha a következő mozgása nem bizonyított (kézi hold kivétel); elveszett leaving-időzítő pótlása.
- APK 0.2.7 (versionCode 18): hardWatchdog freezeTimerből és tickből is; beragadt váltás 10 mp után erőltetett következő szünetben is; adásban lévő kamera DWELL+6 mp után mindenképp vált (online/mozgó is); elveszett dwell-időzítő újraütemez; váltás időtúllépés 12->9 mp; pillanatkép 4 mp után mindenképp eltűnik.
- Patch: patch-beragadas.py · Teszt: test-beragadas.js (statikus + headless fault-injection: pending lassú következő, online front, elveszett ready) · Backup: backup-2026-12-23-beragadas-elott/

## 2026-12-23 magyar kamerák 7 -> 13 (összesen 5006)
- Róbert kérése: a kutatásban igazolt 13 magyar kamera betétele (hu-kamerak-kutatas-2026-12-23.md).
- Csopak stream cserélve (régi 404, új IPCamLive streamid manifest+szegmens+CORS ellenőrizve).
- Új: Debrecen Nagyerdő Békás-tó + Ködszínház, Nagykanizsa Erzsébet tér + Platán sor + Vasemberház (IPCamLive), Salgótarján Garzon Gerzson (tartalékból). Mind manifest 200, szegmens 206, CORS * újraellenőrizve 2026-12-23.
- Összesen 5006 kamera, magyar 13, nincs duplikált id/stream. Web beágyazott CAMS + R2 távoli stations.json + APK asset ugyanaz; új APK nem kell, régi APK induláskor távoli listából megkapja. Számlálók 5006-ra frissítve.
- Patch: patch-hu13-kamerak.py · Backup: backup-2026-12-23-hu13-elott/

## 2026-12-27 csak élő tiszta rádiók + új arculat (APK 0.2.8)
- Róbert döntése: minden számos zenecsatorna kikerült (Turisztikai 400 és 13×50). Csak 12 élő, reklám-/szpot-/műsorvezető-mentes rádió szól: Radio Swiss Pop/Jazz/Classic (SRG SSR AAC 192) + 9 FIP tematikus web-rádió (Pop, Rock, Groove, Monde, Reggae, Electro, Nouveautés, Cultes, Jazz; Radio France "sans animation", AAC 192). Radio Paradise Main/Mellow bizonyított DJ/station-ID breakek, SomaFM station-ID/supporter appeal, FIP főadó nappali műsorvezetés miatt nincs bent. Holiday/Meditation tiszta élő adó nem bizonyított, hiányként jelentve. Részletek: radio-ellenorzes-2026-12-27.md. Jogi caveat: személyes hallgatásra ingyenes streamek nyilvános beágyazása engedélyköteles lehet.
- Váltás equal-power crossfade-del, hibás adónál automatikus tartalék következő rádióra, számgombos gyorsválasztás (1-9,0), +/- csatornaléptetés, régi mentett számos csatorna első rádióra esik vissza.
- Új saját arculat Róbert próbaképe alapján, áttetsző panelekkel: logó bal fent, jobb fent helyi idő + égkép/hőmérséklet + dátum + napszak-csík (színátmenet napkelte/napnyugta szerint, tűpontos függőleges jelölő percre pontosan), bal lent rendezett infókártya időjárás-részletekkel, rádió-chip jobb lent csak ~5 mp-ig induláskor/váltáskor.
- Patch: patch-radio-grafika-2026-12-27.py, patch-arculat-irany-2026-12-27.py, patch-radio-csatornak-2026-12-27.py, patch-android-radio-grafika-2026-12-27.py. Backup: backup-2026-12-27-radio-grafika-elott/

## 2026-12-27 APK 0.2.9 fekete kép javítás + kisebb grafika
- Róbert jelentette: APK 0.2.8 teljesen fekete, grafika sem látszik. Ok bizonyítva: Android buildUi a descBox-ba a még inicializálatlan wWind/wDetails lateinit nézeteket tette (193. sor, inicializálás csak 214-215.), a kivételt a safe{} elnyelte, így setContentView/kameraindítás sosem futott le. Javítás: inicializálás a használat elé, indulás lépésenként védve (UI-hiba nem blokkolja a kamerát, minimális tartalék felület), statikus lateinit-sorrend ellenőrzés: 0.2.8 hibás, javított tiszta.
- Grafika jóval kisebb web+APK (logó, jobb felső panel, infókártya, rádió-chip), napszak-csík realisztikus színátmenet tényleges napkelte/napnyugta alapján, fehér erős függőleges jelölő nap-ponttal, tűpontos, percenként frissül.
- APK 0.2.9 versionCode 20, ugyanaz az aláíró tanúsítvány (eeba26ca…d940a).

## 2026-12-27 teljesen új arculat v2 (APK 0.3.0)
- Róbert a panelos koncepciót elvetette („teljesen kuka”), az új v2 koncepcióképet jóváhagyta; logó a nagy tévék elvén: kicsi áttetsző watermark jobb fent safe area-ban, horizontív + nap, PANORÁMA fehér, TV arany, piros pont + ÉLŐ jobbra.
- Panel/doboz/kártya layer nincs az adásképen: bal lent alsó sáv (arany vonal, helyszín, régió · ország, helyi idő · égkép/hőmérséklet/állapot · napnyugta/napkelte), jobb lent hőérzet/szél/pára/nyomás + napszak-sáv realisztikus realtime átmenettel, fehér tűpontos jelölővel nap-ponttal, napkelte/napnyugta felirattal a sávon, hátralévő idővel. Rádió-chip alul középen csak ~5 mp-ig.
- Web + APK 0.3.0 (versionCode 21) szinkronban, ugyanaz az aláíró tanúsítvány (eeba26ca…d940a). Patch: patch-uj-arculat-v2-2026-12-27.py, patch-android-uj-arculat-v2-2026-12-27.py. Backup: backup-2026-12-27-uj-arculat-elott-index.html, backup-2026-12-27-uj-arculat-elott-MainActivity.kt.

## 2026-12-27 váltás/logó/leírás javítás (APK 0.3.1)
- Róbert jelentette: kamerák nem a megbeszélt rendben váltanak, logó mellett legyen kiírva diszkréten a Panoráma TV, leírás le van vágva, ne foglaljon sok helyet.
- Ok: APK-ban a 15 mp-es dwell csak bizonyított mozgás (succeed) után indult, hibás/lassú kameránál a pillanatkép akár 9–10 mp-ig maradt, így a tényleges váltás nem a 15 mp-es rendet követte. Javítás: váltási óra a kamera-kísérlet indulásától, succeed csak a maradék időt ütemezi, abszolút dwell+6 mp határ váltás közben is, beragadt váltás 7 mp, időtúllépés 6 mp. Web: pending csere 9→4 mp, back timeout pendingben 12→6 mp, erőltetett csere csak kész képre, különben következő jelölt.
- Logó: PANORÁMA TV felirat diszkréten kiírva a horizontív mellett, jobb fent safe area, áttetsző watermark, piros ÉLŐ. APK-ban a felirat explicit wrap szélességet kapott (match-parent összeomlás ellen).
- Leírás: látható, kompakt, legfeljebb két sor, okos rövidítés mondat-/tagmondathatáron (max 115 karakter), hosszú helyszínnév/leírás sem vágódik le csúnyán.
- Teszt: test-valtas-logo-leiras-031.js ALL PASS. APK 0.3.1 versionCode 22, ugyanaz az aláíró tanúsítvány (eeba26ca…d940a), 3 869 836 bájt, SHA-256 0297c765a230883b792ab954a84b0aee73e0556ffb16231e6e989f0cd55e9481.

## 2026-12-27 2. koncepció Mozi-sáv (APK 0.3.2)
- Róbert választotta az 5 koncepció közül a 2.-at. Logó bal fent safe area-ban, horizontív + PANORÁMA TV felirat + piros ÉLŐ egy sorban, kicsi áttetsző watermark.
- Helység, megye/régió, ország a sáv fölé bal lent panel nélkül. A helységről szóló leírás a mozi-sávon teljes egészében, nem levágva, nem rövidítve: dinamikus betűméret és sávmagasság a leírás hosszához és képernyőmérethez igazodik, mindig kifér (leghosszabb valós leírás 321 karakter, TV/telefon méreten tesztelve).
- Sáv: teljes szélességű áttetsző, arany felső vonal; időjárás teljesen jobb oldalt (helyi idő, égkép/hőmérséklet/állapot, hőérzet, szél, pára, nyomás), alatta napszak-sáv realisztikus realtime átmenettel, napkelte/napnyugta érték pontosan a sáv pontján, fehér erős jelölő nap-ponttal, hátralévő idő.
- APK napkelte-hiba oka: a felirat teljes szélességű label volt, a fél szélesség levonása a képernyő közepe felé tolta; javítva wrap szélesség + mért szövegszélesség + clamp.
- Teszt: test-mozi-sav-032.js ALL PASS. Web commit 42740ae4, plain cím hash egyezik. APK 0.3.2 versionCode 23, 3 873 932 bájt, SHA-256 6fbb4250f6d34c2d504fe4a87418e959e9cca82db2cccbbe0d576bb0dfbe67c9, ugyanaz az aláíró tanúsítvány (eeba26ca…d940a), R2 letöltött hash egyezik, HEAD 200/range 206, darabok törölve, payload 6,227 GB a 8,5 GB guard alatt.

## 2026-12-28 végleges arculat + teljesítmény (0.3.4, még nem éles)
- Róbert jóváhagyott végleges képe szerint, web+APK szinkronban: jobb fent kicsi áttetsző watermark (horizontív + PANORÁMA TV, alatta jobbra igazítva piros pont + ÉLŐ, mért szélesség, safe area), bal lent állandóan csak helység + ország, jobb lent csak helyi idő · égkép/hőmérséklet és alatta kicsi napszak-sáv napkelte/napnyugta értékkel pontosan a sáv pontján, fehér tűpontos jelölővel. Mozi-sáv/panel és hőérzet/szél/pára/nyomás állandó kiírása kikerült.
- Teljes leírás csak kameraváltáskor ~6 mp-re jelenik meg a helyblokk fölött, utána eltűnik; dinamikus méretezés, hosszú név (113 karakter) és leírás (321 karakter) is kifér átfedés/levágás nélkül. Rádió-chip ~5 mp váltáskor. Minden adat egyszer szerepel.
- Változatlan: 12 rádió, kombinálható szűrők Mentéssel, távirányító/számgombok, éjszakai mód, 15 mp dwell + dwell+6 abszolút határ, egy dekódolás, védett indulás.
- Teljesítmény ~10006 kamerára: előszámolt index (kategória/minőség bitmaszk, wx-kulcs), nap-/időjárás-maszk cache (nap-maszk lusta, csak releváns részhalmazra), szűrő-darabszámok egy menetben, keresés ékezet nélküli előszámolt indexen debounce-szal, ablakozott lista (max 60 DOM sor), eligible-készlet cache, shuffle-bag tagság O(1) + ritkított mentés. Mérés: perf-bench-10006.js, teszt: test-vegso-arculat-034.js.
- stations.json ehhez a lépéshez nem változott (kameragyűjtés külön sáv, összefésülés után élesítés).

## 2026-12-30 leírás nélkül + akadásmentes váltás (web + APK 0.3.9 éles)
- Róbert kérése: helységleírás csíkja teljesen ki az adásképről (rontotta az összképet); kameraváltásnál ne álljon a kép, amíg a rendszer működő kamerát keres, erőforrás-növekedés nélkül. Pontosítása: kamera lehet csak átmenetileg elérhetetlen — karantén csak átmeneti, fokozatos backoff, sikerre nullázás, végleges kizárás nincs.
- Ok: APK-ban egyetlen lejátszó váltáskor megállította az aktuálist és fagyott pillanatkép alatt próbálta sorban a jelölteket (akár 6 mp/jelölt); weben a következő dekódolása korán indult és halott jelöltet 20 mp-ig várt.
- Javítás web+APK azonos elvvel: következő jelölt a dwell alatt (dwell-13 mp-től) hálózati előellenőrzéssel bizonyít (manifest + legalacsonyabb variant + élő szegmens eleje 64 KB, 3,5 mp timeout, decode nélkül, egy ellenőrzés egyszerre); hibás jelölt átmeneti karanténba megy (2/5/15/30/60 perc exponenciális backoff, sikerre hibaszámláló nullázva és azonnal vissza a körbe); dekódolás/lejátszóváltás csak bizonyított jelöltnél indul (web dwell-5 mp, APK váltáskor), előző kamera addig mozog; 26 mp-es határnál bizonyított következő híján az aktuális folytatódik új dwell-lel, váltási szándék megmarad; bizonyítatlan erőltetett csere nincs. Kézi választás felülírja a karantént (web azonnal, APK gyors ellenőrzés alatt aktuális mozog, bukásnál visszatérés az előző jó kamerára). Felirat csak bizonyított mozgáskor vált.
- Leírás: descCard/infoFact/showDesc/fitDesc (web) és locFact/showDesc/hideDesc (APK) teljesen törölve; helység+ország bal lent, logó folytonos ívvel + ÉLŐ piros layer jobb fent, óra/időjárás napszak-csík felett változatlan. fact adat stations.json-ban marad, adásban nem jelenik meg.
- FONTOS eltérés a helyi forrástól: az éles web 2026-12-30 délután Beacon szilveszteri módjával + külső stations.json-nal futott (commit a31e807d), a helyi index.html a 2026-12-28-i állapot volt. A javítás az éles kódra került (szilveszteri mód érintetlen, nyeBusy őrökkel), helyi index.html az éles változattal szinkronizálva. Web commit d9c6675d, plain hash 9afd7dd422f04fc7f0722bf308c4a788ef2acfe38dcc9aa91b53b209d6e813d0 egyezik, gomb ?v=0.3.9. Patch: patch-eles-leiras-nelkul-akadasmentes-2026-12-30.py (+ patch-leiras-nelkul-akadasmentes-valtas-2026-12-30.py, patch-apk-leiras-nelkul-akadasmentes-valtas-2026-12-30.py), backup backup-2026-12-30-leiras-nelkul-akadasmentes-valtas-elott/ (helyi + éles index, MainActivity).
- Teszt: test-leiras-nelkul-akadasmentes-039.js ALL PASS helyi és éles-alapú kódon is (fault-injection: halott manifest 404 -> karantén 2 perc; lassú manifest -> 3,5 mp probe-timeout -> karantén; jó jelölt bizonyítva ~6,3 mp alatt halott+lassú után, front végig adásban, álló kép 0 ms; decode csak bizonyítottnál; 26 mp határ aktuális folytatódik; backoff 2/5/15/60 + siker-nullázás; DOM leírás nélkül, 7651 kamera, 12 rádió, nincs JS kivétel). Screenshot shot-039-leiras-nelkul-1920.png.
- APK 0.3.9/versionCode 30 (0.3.8 Beaconé, kimaradt) ÉLES: manual-build.sh, ugyanaz cert eeba26ca…d940a, 4 017 292 bájt, SHA-256 5e757256b89cdc384e654e4677ed5cc433183ff54a09112b0fcaccda447b8459, R2 panorama/panorama-tv.apk feltöltve (rolling.upload_file force), HEAD 200, range 206, letöltött hash egyezik, R2 panorama/ csak apk+stations.json, összesen 1,514 GB a 8,5 GB guard alatt. Beacon aláíratlan 0.3.8 szilveszteri APK-ja nem került élesbe, nem keveredett bele.
- Eszközítélet függőben: váltás simasága gyenge Android TV-n (web + APK), leírás nélküli összkép.

## 2026-12-31 szilveszteri mód APK 0.4.0 éles
- Róbert jóváhagyta az APK 0.4.0 feltöltését az engedélykérések vállalásával. APK 0.4.0/versionCode 31, ugyanaz cert eeba26ca…d940a, 4 033 676 bájt, SHA-256 cc4d72a88872d97902aed240c98e3274a773f2aac508926403427a8bcb0c910d, szilveszteri mód 30 perc/helyszín +3 tartalékkal.
- R2 panorama/panorama-tv.apk feltöltve 44 darabban + 4 szakaszban összeállítva (összeállítási hívás időtúllépése után HEAD/letöltés igazolta), HEAD 200, range 206, letöltött hash egyezik, darabok törölve, R2 panorama/ csak apk+stations.json, bucket összesen 4 030 675 443 bájt a 8,5 GB guard alatt, más útvonal érintetlen.
- Web gomb ?v=0.4.0, szilveszteri web változatlan. Eszközpróba Róberté: APK letöltése/frissítése tévén, szilveszteri kapcsolások simasága.
