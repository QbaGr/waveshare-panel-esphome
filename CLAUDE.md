# Dom – notatki dla Claude

Ten plik Claude Code czyta na starcie każdej rozmowy. Dopisuj tu rzeczy, które mają być pamiętane na stałe.

## Jak rozmawiać
- Zawsze po polsku, krótko i konkretnie.
- Przed usuwaniem czegokolwiek (encje, automatyzacje, dashboardy, dodatki) – pokaż listę i poczekaj na OK.

## Zapisywanie pamięci (rób to sam, bez pytania)
- Po zakończeniu każdej konkretnej rzeczy (nowa/zmieniona automatyzacja, dashboard, urządzenie, naprawa, ważna decyzja) dopisz **jedną linijkę** w sekcji „Historia wcześniejszych rozmów”: data + co zrobiono + nazwy encji/dashboardów, jeśli ważne.
- Nowe stałe fakty (nowe urządzenie, zmiana IP, nowy dodatek, preferencja) wpisz w odpowiednią sekcję wyżej.
- Zapisz commitem i wypchnij od razu na `main` (`git pull --rebase origin main`, commit, `git push origin HEAD:main`). Nie twórz PR do tego pliku.
- Nigdy nie zapisuj tu haseł, tokenów, loginów ani kluczy – wpisz tylko, gdzie są (np. „dane IPTV w input_text w HA”).
- Plik ma być krótki: gdy historia przekroczy ~40 linijek, połącz najstarsze wpisy w zwięzłe podsumowania miesięczne.

## Home Assistant
- Home Assistant OS na komputerze x86 (`generic-x86-64`), IP w sieci domowej: `192.168.0.153`, strefa czasowa Europe/Warsaw, język PL.
- Sterowanie z Claude: złącze **Home Assistant MCP** (działa z chmury, dostęp z zewnątrz przez Cloudflared / Duck DNS).
- Dodatki: ESPHome Device Builder, Frigate (Full Access), Mosquitto (MQTT), Music Assistant, Spotify Connect, Whisper + Piper (głos), HyperHDR, Samba, File editor, Terminal & SSH, Advanced SSH, Cloudflared, Duck DNS, SomfyProtect2MQTT, Home Assistant MCP Server.
- HACS zainstalowany (m.in. Mushroom, Advanced Camera Card, Xiaomi Miot, SpotifyPlus, Sonoff).
- Dashboardy w trybie storage (UI) – jest ich dużo (~50), część to stare testy.

## Strefy / pomieszczenia
Salon, kuchnia, sypialnia, przedpokój, łazienka, toaleta, piętro, pokój dzieci, ganek, wjazd, garaż, ogród (domek), balkon, warsztat.

## Ważne urządzenia
- **Kamery**: Kamera Wjazd (Frigate, rozpoznawanie twarzy i tablic rej.), Kamera ganek, Kamera domek / Ogród Domek, Kamera Somfy garaż, dzwonek do drzwi.
- **Brama wjazdowa i garażowa** – automatyzacje z powiadomieniem na telefon (zdjęcie + przycisk „Otwórz”), lista domowników (twarze, tablice).
- **Alarm**: Somfy Home Alarm.
- **Panele/ekrany**: Panel 1 – Brama i Pogoda, Panel Salon (ESPHome, Waveshare), tablet rk3566 w łazience (dashboard „Kiosk Gold”, url `kiosk-gold-test`).
- **Media**: TV Sony BRAVIA XR-75X90J, Philips TV (Ambilight), Radio – Łazienka, Spotify.
- **Lampa łazienka dół**: Yeelight ceiling4 (`light.yeelink_ceiling4_2d35_main_light`, `..._ambient_light`), tryb nocny = `yeelight.set_mode` moonlight.
- **Inne**: robot odkurzający, kosiarka, klimatyzacja (garaż, pokój Milenki), oświetlenie ganek/przedpokój/domek na czujnikach ruchu.
- **Ogrzewanie podłogowe (łazienka)**: panel Warmtec (oprogramowanie Beca, stara aplikacja WARMTEC wycofana), IP 192.168.0.34, MAC cc:50:e3:4c:b9:e0 (ESP) – **nie jest w HA**, Tuya go nie widzi.
- Tablet rk3566 (Kiosk Gold): kamery tylko jako zdjęcia co ~10 s (`camera_view: auto`) – tryb `live` mocno zamulał tablet, nie włączać.
- Tablet rk3566 w Music Assistant: tylko jako odtwarzacz **Fully Kiosk** (IP tabletu 192.168.0.100; stare wpisy MA miały .115). DLNA tabletu (MediaCenter-bbf458c3, EShare) **nie przywracać**.
- Telefon: Samsung SM-S928B (powiadomienia `notify`).

## Komputer
- Laptop Dell z Windows i Chrome (rozszerzenie Claude in Chrome). Rozmowy „lokalne” w aplikacji Claude działają na nim; rozmowy w chmurze nie mają do niego dostępu.
- Z chmury przez HA MCP **nie da się** czytać/zapisywać plików w `/config` (File editor API zwraca 420, terminal przez MCP nie działa) ani łączyć z urządzeniami w LAN (np. Zgemmy) – nowe skrypty `.py` i instalacja wtyczek na dekoderach tylko z sesji lokalnej.
- Jak przejść na pracę lokalną: aplikacja Claude na laptopie → zakładka **Code** → nowa sesja, środowisko **Lokalnie / Local** (nie Cloud) i wybrany folder. Sesja w chmurze sama się nie przełączy – trzeba zacząć nową.

## Historia wcześniejszych rozmów (skrót)
- **wrz 2026** – podłączenie Home Assistant MCP do Claude; naprawa czujników Aqara (xiaomi_miot, 4/5 odzyskane; Tuya Local zainstalowane, nieskonfigurowane); polskie stacje radiowe w Music Assistant; dashboard „Dom” (17 stref, kamery, media, Kiosk Mode).
- **1 paź** – sprawdzenie sieci i HA.
- **3 paź** – tablet w łazience (rk3566): panel startowy „Kiosk Gold”, kafle responsywne (% ekranu + minimum px).
- **7–9 paź** – IPTV: listy M3U dla dekoderów Zgemma, skrypt „IPTV: Pobierz i przefiltruj listę” (tylko polskie kanały), plik do pobrania w dashboardzie Media (blok „IPTV – download only”); dane dostawcy trzymane w pomocnikach `input_text` w HA.
- **8–9 paź** – automatyzacja drzwi przesuwnych.
- **9 paź** – dashboard `kiosk-gold-test`: kamery 57% wysokości, Wjazd na `camera.kamera_wjazd`.
- **9–10 paź** – światło ganek/przedpokój/domek na czujnikach ruchu; ganek włączał się, gdy słońce było 6° pod horyzontem (od 29 paź bez tego warunku).
- **10 paź** – brama: lista „Ostatnie zdarzenia przy bramie” jako oś czasu z kolorowymi ikonami (panel); problem z przeładowaniem HA (Docker na hoście, pomógł restart zasilania).
- **13 paź** – porządki: złącza Claude (działają Gmail, GitHub, Spotify, Home Assistant MCP), pamięć w ustawieniach włączona, stare rozmowy zarchiwizowane, ten plik.
- **13 paź** – wzór wniosku urlopowego (PDF A4, `wydruki/wniosek_urlopowy.pdf` na gałęzi `ccr-8ed45c88-cs2lg3`); drukarki Epson brak w HA – z chmury drukować się nie da (opcja: e-mail Epson Connect).
- **14 paź** – panel ogrzewania podłogowego Warmtec: nie da się dodać przez Tuya (firmware Beca); opcje: aplikacja My BecaSmart, ESPHome na module ESP albo wymiana sterownika na wersję Tuya.
- **14 paź** – Kiosk Gold (`kiosk-gold-test`): kafel Kosiarka zastąpiony kaflem lampy łazienkowej (`light.yeelink_ceiling4_2d35_main_light` + Ambilight; jasność/barwa + przyciski Jasno/Ciepło/Noc przez skrypt `script.lampa_lazienka_tryb`); potem 2. wiersz „Góra” = Ambilight (jasność + kolor). Automatyka „po wejściu 30%” jest w aplikacji Yeelight, nie w HA.
- **14 paź** – Kiosk Gold: kafel Klima Garaż → „Światła w domu” (grupa `light.swiatla_dom`, licznik + strefy + „Wyłącz wszystkie”); kafel odkurzacza z baterią, ostatnim sprzątaniem i czasem (pomocniki `input_datetime.odkurzacz_*`, `input_number.odkurzacz_czas_ostatniego_sprzatania`, automatyzacja „Odkurzacz – zapisz ostatnie sprzątanie”).
- **14 paź** – Kiosk Gold ucinał dół o ~1 cm: kamery zmniejszone do `calc(100vh - 552px)` (było 512px), nowe kafle zablokowane na 17vh.

- **29 paź** – Kiosk Gold: z kafla Brama Garaż usunięta temperatura/wilgotność garażu (nachodziła na „od X h”). Kafel Kamera ganek (`camera.chuangmi_ipc020_5503_camera_control`, Xiaomi z chmury) pokazuje tylko miniaturę ostatniego nagrania ruchu z Mi Cloud, nie obraz na żywo – stało od 05:54.
- **29 paź** – Kiosk Gold: temperatura garażu wróciła na kafel Brama Garaż (sama °C, prawy górny róg); kafel Piec Garaż → nazwa „Piec”, opis = sama temperatura (stan pokazuje przełącznik).
- **29 paź** – światło ganek (czujniki ganek wejście + schody, gasi gdy oba bez ruchu; bez warunku słońca) i przedpokój osobno; zamknięcie drzwi przesuwnych od razu gasi ganek: zapalanie 7:00–22:30, gaszenie po 5 min do 18:00 / 2 min po 18:00; po restarcie HA / przeładowaniu automatyzacji gaszą światło przy braku ruchu (wcześniej edycja automatyzacji zostawiała ganek zapalony).
- **29 paź** – tryb ręczny ganek + przedpokój pod przycisk Aqara „Włącznik przedpokój światła” (ZHA, automatyzacja „Ganek + przedpokój - przycisk ręczny”): `input_boolean.ganek_tryb_reczny_przycisk`, skrypt `script.ganek_przycisk_reczny` (7:00–22:30 = zgaś oba i blokada automatyki do północy, po 22:30 = oba świecą do północy, 2. wciśnięcie = powrót do automatyki; podwójne wciśnięcie = na zmianę: oba świecą na stałe do północy / gasną i wraca automatyka – skrypt `script.ganek_przedpokoj_2x_przelacz`, działa też z przycisku w sypialni), automatyzacja „Ganek + przedpokój - koniec trybu ręcznego” (00:00 i 7:00).
- **29 paź** – encje „Zajętość” czujników ruchu (ZHA) zawieszają się po restarcie HA – automatyzacje ganek/przedpokój przełączone na główne encje ruchu (`binary_sensor.czujnik_schody`, `..._ganek_wejscie`, `..._przedpokoj_xiaomi`). Drzwi przesuwne: kontaktron raz nie zgłosił zamknięcia i impuls co 5 min otworzył drzwi – teraz po zamykaniu czekanie 30 s na kontaktron, inaczej blokada `input_boolean.drzwi_ganek_kontaktron_nie_zglosil_zamkniecia` (zdejmuje ją automatyzacja „Drzwi ganek – kontaktron zgłosił zmianę”).
- **29 paź** – przycisk w sypialni (Aqara WXKG03LM: tylko 1x/2x/przytrzymanie, brak 3x): przytrzymanie przy zgaszonych LED = cisza w łazience na dole do północy (`script.lazienka_dol_cisza_do_polnocy`, `input_boolean.lazienka_dol_cisza_do_polnocy_przycisk_sypialnia_3x`): pauza Spotify rk3566, blokada startów harmonogramu, watchdogów i wznawiania po restarcie HA; reset o 00:00 w „Lazienka - reset flagi ruchu o polnocy”.
- **4 lis** – kontrola HA (2026.10.4, restart ok. 8:15): pogoda `weather.forecast_dom` niedostępna (met.no zwracało 502) – odświeżona ręcznie, działa; Spotify łazienka o 8:30 „Not found” (rk3566 jeszcze niewidoczny po restarcie), watchdog sprawdza tylko widoczność, nie granie – playlista włączona ręcznie. Frigate po restarcie chwilę nieosiągalny.
- **4 lis** – Music Assistant: dostawca Fully Kiosk przestawiony na 192.168.0.100 (+hasło), nowy odtwarzacz `media_player.fully_kiosk_192_168_0_100` działa (test radio OK); stare wpisy .115 usunięte. ESP garaż (`media_player.garaz_esp_garaz`) jeszcze nie w MA (brak dostawcy „Home Assistant MediaPlayers”).
- **4 lis** – dashboard „Malina – dźwięk” (`malina-dzwiek`): sekcja „Narastanie muzyki” – włącznik automatyzacji `automation.lazienka_gora_plynne_podglasnianie_fade_in`, głośność docelowa `input_number.lazienka_gora_glosnosc_docelowa`, nowy `input_number.lazienka_gora_czas_narastania` (1–30 s, domyślnie 4 s) podpięty do automatyzacji.
- **12 lis** – Kiosk Gold (widok `ramka`): godzina i pogoda stały na tablecie, choć w HA były aktualne (`sensor.kafel_zegar`, `weather.forecast_dom`) – zawieszona przeglądarka (wolne RAM ~450 MB), restart przeglądarki Fully (`button.rk3566_uruchom_ponownie_przegladarke`).
- **12 lis** – prośba: Zgemma .84 bukiet „iptv2” + VOD pod niebieskim + seriale – z chmury niewykonalne (brak dostępu do plików HA i LAN), do zrobienia w sesji lokalnej.
- **19 lis** – przycisk ganek + przedpokój: światło przedpokój 1 (ZHA) gubiło polecenie wyłączenia, więc ganek gasł, a przedpokój zostawał zapalony. Nowy skrypt `script.ganek_przedpokoj_ustaw` (stan on/off dla obu świateł, do 4 prób co 3 s) – używają go `script.ganek_przycisk_reczny` i `script.ganek_przedpokoj_2x_przelacz`. Gaszenie po ruchu w przedpokoju: 5 min do 20:30, od 20:30 1 min (zmienione 19 lis).
- **6 gru** – Łazienka dół: tryb świąteczny – `input_boolean.lazienka_dol_tryb_swiateczny` (włączony od 6 gru): zamiast 500 Hitów/Ballad gra playlista Spotify „Świąteczne Piosenki 2026” (`2rBMa7qGqh9RnjsOuy4L2x`) w tych samych godzinach; podpięte w 4 automatyzacjach dołu (Spotify harmonogram, Music Assistant, wznów w ciągu dnia, wznów po restarcie HA). Góra NIE jest świąteczna (na żądanie) – automatyzacja góry ignoruje świąteczną playlistę z dołu i gra 500 Hitów/Ballady jak dotąd. Wyłączenie po świętach = wyłączyć ten przełącznik.
- **6 gru** – dashboard „Łazienka dół – radio i muzyka” (`lazienka-dol-radio`, w pasku bocznym): przyciski playlist (🎄 świąteczne, kolędy, 500 Hitów, Ballady – skrypt `script.lazienka_dol_zagraj_playlista`), szybkie stacje radiowe (`script.lazienka_zagraj_radio_teraz`), źródło, tryb świąteczny, cisza do północy, głośność, stacje poranna/wieczorna, restart przeglądarki tabletu. Góra bez trybu świątecznego.
- **8 gru** – Łazienka dół: poranna muzyka (Spotify i Music Assistant) startuje nie o 8:30, tylko przy pierwszym wejściu po 8:30 (flaga `input_boolean.lazienka_ruch_wykryty_dzisiaj`, teraz ustawiana dopiero po 8:30), po zakończeniu powitania głosowego (`script.lazienka_komunikat`); na wierzch wraca kiosk Fully (`button.rk3566_przywroc_na_pierwszy_plan` + ADB). Po restarcie HA rano muzyka wraca tylko jeśli flaga włączona.

- **8 gru** – komunikaty w łazience (`script.lazienka_komunikat`, np. „Pod bramą…”) nie pauzowały Spotify, bo encja SpotifyPlus pokazuje `off`, gdy Spotify gra na tablecie w tle, i skrypt tylko podgłaśniał mowę (+35). Teraz skrypt sprawdza granie wprost w Androidzie (`dumpsys media_session`, PlaybackState=3 przez encję ADB `media_player.android_tv_192_168_0_100`), pauzuje klawiszem ADB 127 i wznawia 126; przetestowane na żywo.
- **8 gru** – Garaż: przyczyna „LEDy się nie gaszą” – mrugnięcie LED-ami z ganku (przy włączonym `input_boolean.garaz_wlaczaj_led_y_polek_przy_wejsciu`) zostawiało je zapalone w pustym garażu (gasiła je tylko automatyzacja obecności, 8 min po zmianie radaru na „brak”). Nowa automatyzacja „Garaż – LED-y półek gasną po 10 min bez obecności” (`automation.garaz_led_y_polek_gasna_po_10_min_bez_obecnosci`). Usunięta automatyzacja gaszenia paneli ESP32 w garażu (panele świecą cały czas). Drzwi przesuwne ganek: po nieudanym zamknięciu (kontaktron milczy) blokada `input_boolean.drzwi_ganek_kontaktron_nie_zglosil_zamkniecia` zostaje do zmiany kontaktronu (17:02, drzwi stały otwarte ~2 h) – do ewentualnej zmiany.
- **8 gru** – Garaż (późniejsze zmiany): lampa warsztat + LED-y półek gasną po **10 min** bez obecności (było 8; `automation.garaz_ruch_radar_swiatlo_warsztat_streamer_na_30_min`); ręczne wyłączenie = zostają zgaszone mimo ruchu do 10 min bez obecności. Mrugnięcie LED-ami z ganku (`automation.ganek_ruch_mrugnij_led_ami_polek_w_garazu`) przywraca stan sprzed mrugnięcia – wychodząc z domu LED-y nie zostają zapalone.
- **15 gru** – Łazienka dół, playlisty świąteczne zmienione na bardziej znane: tryb świąteczny gra teraz „World’s Best Christmas Playlist” (`spotify:playlist:1zOEqfxkCekU1Y6nZoeuyI`) zamiast „100 Greatest Christmas Songs Ever” (podmienione w 3 automatyzacjach dołu); dashboard `lazienka-dol-radio`: przyciski „🎄 Świąteczne hity” (ta sama lista) i „🇵🇱 Polskie Święta” (oficjalna playlista Spotify `37i9dQZF1DXad6ROHCtuLO`); góra nadal bez playlisty świątecznej (wykluczenie zaktualizowane o nowe ID).
- **15 gru** – Łazienka dół: playlista świąteczna zmienia się codziennie (dzień roku % 6 z listy 6 znanych: World’s Best Christmas, Popular Christmas Songs, Polskie Święta, Świąteczne Piosenki 2026, Best Christmas Album Ever, Świąteczne Hity). Automatyzacja „Łazienka dół – codzienna zmiana playlisty świątecznej” (00:01 i po starcie HA) zapisuje wybór w `input_text.lazienka_dol_playlista_swiateczna_dzisiaj`; czytają go 3 automatyzacje dołu, przycisk „🎄 Świąteczne (dzisiejsza)” (`script.lazienka_dol_zagraj_playlista_dzisiejsza_swiateczna`) i wykluczenie w automatyzacji góry. Góra: użytkownik mówi, że narazie wyłączona (automatyzacja góry w HA nadal `on`).
## To repozytorium
- `panel.yaml` – konfiguracja ESPHome panelu Waveshare.
