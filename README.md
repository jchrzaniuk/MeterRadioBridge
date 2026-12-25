# MeterRadioBridge — instrukcja obsługi

**MeterRadioBridge** to gotowe urządzenie do
**nasłuchiwania radiowych liczników** (wodomierzy, ciepłomierzy, gazomierzy,
podzielników kosztów), które nadają w standardzie **wireless M-Bus (868 MHz)** —
tym samym, którego używa większość liczników z odczytem radiowym w Polsce
i Europie.

Urządzenie łapie ich transmisje, odszyfrowuje je (o ile masz klucz) i pokazuje
odczyty w panelu — na telefonie albo komputerze. Dane może też przekazywać dalej:
do Home Assistanta przez MQTT lub do własnego systemu przez webhook.

Firmware jest już wgrany. Ta instrukcja poprowadzi Cię przez uruchomienie i po
kolei przez wszystkie funkcje. Nie instalujesz żadnego programu, nie podłączasz
kabla do komputera — robisz wszystko w przeglądarce.

Masz **MeterRadioBridge ETH** (Ethernet, zasilanie PoE)? Podłączenie, pierwsze
uruchomienie, diodę i RS485 opisuje
[instrukcja ETH](https://meterradiobridge.pl/eth-instrukcja). Liczniki, MQTT
i pozostałe funkcje działają tak samo jak w tej instrukcji.

---

## 1. Co będzie potrzebne

- Urządzenie **MeterRadioBridge** — kompletne, w obudowie, z dołączoną anteną
  (dostajesz gotowy produkt, nie osobne moduły do złożenia).
- Zasilanie **USB-C** (ładowarka telefonu 5 V lub port USB komputera).
- Telefon lub komputer z Wi-Fi i przeglądarką.
- Twoja domowa sieć **Wi-Fi 2,4 GHz** (urządzenie nie obsługuje 5 GHz).
- *Opcjonalnie:* klucze AES-128 do Twoich liczników (jeśli nadają zaszyfrowane)
  — dostajesz je od dostawcy/administratora liczników.

> 📡 **Antena**: upewnij się, że antena jest dokręcona przed włączeniem.
> Zasięg jest najlepszy, gdy urządzenie stoi centralnie, z dala od powierzchni
> metalowych.

---

## 2. Pierwsze uruchomienie

### Krok 1 — podłącz zasilanie
Podłącz urządzenie kablem USB-C. Po chwili odezwie się dioda LED: dwa błyski,
dwie sekundy przerwy i znowu dwa — to znaczy, że urządzenie wystartowało
i utworzyło własną sieć konfiguracyjną. Co oznaczają pozostałe sposoby mrugania, opisuje rozdział 3.

### Krok 2 — połącz się z jego siecią konfiguracyjną
Przy pierwszym uruchomieniu (lub gdy nie zna jeszcze Twojego Wi-Fi) urządzenie
tworzy **własną sieć Wi-Fi**:

| | |
|---|---|
| Nazwa sieci (SSID) | **`MeterRadioBridge-Setup`** |
| Hasło | **`meterbridge`** |

Na telefonie/komputerze połącz się z tą siecią. Większość urządzeń od razu
otworzy stronę konfiguracji. Jeśli nie — wpisz w przeglądarce adres:

```
http://192.168.4.1
```

### Krok 3 — wskaż swoje Wi-Fi
W panelu wejdź w **Ustawienia → WiFi**:
1. Kliknij **Skan otoczenia → Skanuj**, żeby zobaczyć sieci w zasięgu.
2. Wybierz swoją sieć (pole **Sieć (SSID)**) i wpisz **Hasło**.
3. Zapisz. Urządzenie połączy się z Twoim Wi-Fi i zrestartuje.

> Jeśli sieci nie ma na liście — sprawdź, czy to pasmo **2,4 GHz** (5 GHz nie jest
> obsługiwane). Niektóre routery rozgłaszają oba pod tą samą nazwą; to w porządku.

### Krok 4 — wejdź do panelu na swoim Wi-Fi
Po połączeniu urządzenie jest dostępne w Twojej sieci pod adresem:

```
http://meterradiobridge.local
```

Gdyby `meterradiobridge.local` nie działało (część routerów tego nie wspiera), sprawdź adres
IP urządzenia na liście klientów routera i wejdź pod `http://<adres-ip>`.

> 📱 **Dodaj do ekranu domowego**: na iPhonie otwórz `meterradiobridge.local` w Safari →
> *Udostępnij* → *Dodaj do ekranu początkowego*. Panel będzie się otwierał jak
> normalna aplikacja.

---

## 3. Przycisk i dioda LED

Na urządzeniu jest **jeden przycisk** i **jedna dioda LED**.

### Co pokazuje dioda LED

| Dioda | Co się dzieje |
|---|---|
| powoli rozjaśnia się i przygasa (cykl ok. 6 s) | praca normalna — urządzenie jest w Twoim Wi-Fi i nasłuchuje liczników |
| dwa błyski, potem ok. 2 s ciemno — i tak w kółko | urządzenie wystawia własną sieć `MeterRadioBridge-Setup`: albo nie zna jeszcze Twojego Wi-Fi, albo nie potrafi się do niego połączyć |
| szybkie miganie, kilka razy na sekundę | trzymasz przycisk — trwa odliczanie do przywrócenia ustawień fabrycznych |
| trzy szybkie błyski i restart | ustawienia fabryczne przywrócone |

Dioda **nie sygnalizuje odbioru ramek** — mruga tak samo, gdy liczniki nadają,
jak i wtedy, gdy w eterze jest cisza. To, czy urządzenie coś słyszy, sprawdzisz
w zakładce **Logi**.

### Co robi przycisk

Krótkie naciśnięcie nie robi nic. Przycisk służy wyłącznie do
**przywrócenia ustawień fabrycznych**.

### Przywrócenie ustawień fabrycznych (factory reset)

Przydaje się, gdy zapomnisz hasła do panelu, przenosisz urządzenie do zupełnie
innej sieci albo oddajesz je komuś dalej i chcesz zabrać z niego swoje dane.

1. Urządzenie ma być **zasilone i normalnie pracować**. Nic nie odłączasz, nie ma
   żadnego trybu serwisowego.
2. **Wciśnij przycisk i trzymaj.** Po pół sekundy dioda zacznie szybko migać —
   to znak, że odliczanie ruszyło.
3. **Trzymaj przez 5 sekund.** Gdy czas minie, dioda błyśnie trzy razy,
   a urządzenie samo się zrestartuje. Wtedy możesz puścić przycisk.
4. Po restarcie urządzenie znów wystawia sieć **`MeterRadioBridge-Setup`**
   (hasło `meterbridge`) — konfigurujesz je od nowa, tak jak w rozdziale 2.

Puszczenie przycisku przed upływem 5 sekund przerywa procedurę: nic nie zostaje
skasowane, dioda wraca do zwykłego mrugania. Przypadkowe naciśnięcie jest więc
nieszkodliwe.

> ⚠️ **Reset kasuje wszystkie ustawienia.** Przepadają: nazwa i hasło Twojego
> Wi-Fi, hasło do panelu, lista liczników razem z nazwami i **kluczami AES**,
> ustawienia MQTT, webhooka, REST API i strefy czasowej oraz historia odczytów.
> Zostaje wgrane oprogramowanie — reset **nie cofa** wersji firmware ani nie
> przywraca tej, z którą urządzenie wyszło z fabryki.

> 💾 **Zanim zresetujesz, zrób kopię.** *Ustawienia → Zarządzanie → Eksport
> konfiguracji* zapisuje liczniki i klucze do pliku, a po resecie wracają jednym
> kliknięciem (*Import konfiguracji*). Eksport wymaga zalogowania — bez hasła
> panelu kopii nie zrobisz i klucze AES trzeba będzie wpisać ponownie.

Jeśli chcesz tylko zrestartować urządzenie, a nie czyścić ustawień, użyj
*Ustawienia → Zarządzanie → **Uruchom ponownie***. Przycisk takiej funkcji nie ma.

---

## 4. Panel — przegląd

Na dole są trzy zakładki:

- **Liczniki** — lista wykrytych urządzeń i ich odczyty.
- **Logi** — strumień ostatnich odebranych ramek radiowych (podgląd i diagnostyka).
- **Ustawienia** — Wi-Fi, integracje, radio, dostęp do panelu, informacje o
  systemie i zarządzanie urządzeniem.

---

## 5. Zakładka „Liczniki”

Każdy licznik, który urządzenie usłyszy, **pojawia się tu automatycznie** — nie
musisz nic konfigurować, żeby go zobaczyć. Konfiguracja przydaje się, by nadać
mu nazwę i (dla zaszyfrowanych) odczytać wartości.

Lista ma dwie grupy (od firmware 1.17.162):

- **Skonfigurowane** — liczniki zapisane w urządzeniu: z nazwą, kluczem albo
  wybranym sterownikiem. Urządzenie zapisze najwyżej 64 liczniki i nigdy nie
  usuwa ich samo. Do MQTT, Home Assistanta, webhooka i eksportu Prometheus
  trafiają odczyty liczników z nazwą.
- **Wykryte** — wszystko inne, co słychać w okolicy, także liczniki sąsiadów.
  Przy każdym widać numer, rodzaj, sygnał i odczyt główny, jeśli licznik nadaje
  jawnie. Po nim poznasz swój licznik. Wykryte nie mają historii ani
  szczegółowych rekordów. Urządzenie pamięta ich najwyżej 128. Gdy przychodzi
  nowy, z listy wypada ten, który najdawniej się odezwał. Po restarcie ta grupa
  jest pusta i wypełnia się w miarę, jak liczniki nadają. Licznik nadający
  rzadko pojawi się dopiero po swojej ramce.

### Wyszukiwanie i filtry
Na górze listy jest pole **„Szukaj”** (filtruje po nazwie lub numerze licznika)
oraz **filtry** — „pigułki” z liczbą sztuk: **Wszystkie**, **Skonfigurowane**
i wg rodzaju: **Woda**, **Ciepła woda**, **Ciepło**, **HCA** (podzielniki),
**Energia**, **Gaz**, **Czujniki**. Filtry rodzajowe pokazują się tylko wtedy,
gdy masz takie liczniki. Kliknij pigułkę, by zawęzić listę.

Filtr **Alarmy** (od firmware 1.17.243) pokazuje liczniki, które same coś
zgłaszają: trwający alarm (np. wyciek), błąd albo słabą baterię. Gdy nikt nic nie
zgłasza, pigułki nie ma. Zdarzenia zapamiętane w liczniku, które już minęły, się
nie liczą. Zły klucz AES też nie, bo to nie jest alarm licznika. Alarm trwający
widać tylko u liczników, których kody alarmów mostek zna, a przy zaszyfrowanych
dopiero po wpisaniu klucza.

Przy każdym liczniku zobaczysz:

| Symbol / pole | Znaczenie |
|---|---|
| 🔒 kłódka | Transmisja jest zaszyfrowana — potrzebny klucz AES, by odczytać wartości |
| 🔋 ikona baterii | Licznik zgłasza niski poziom baterii |
| ⚠️ trójkąt | Licznik zgłasza błąd/alarm; po najechaniu kursorem widać jaki |
| pasek sygnału (RSSI) | Siła odbioru — im bliżej 0, tym lepiej (np. −60 jest lepsze niż −90) |
| czas | Kiedy ostatnio słyszano licznik |

Kliknij licznik, żeby otworzyć jego szczegóły: aktualny odczyt, zużycie,
ostatnie pomiary i zakres min–max, a niżej **konfigurację**.

**Odczyty z ostatniej ramki** to wszystkie wartości z ostatniej ramki licznika.
Znak **?** przy wartości oznacza, że licznik dołożył do niej własne rozszerzenie
producenta, którego mostek nie rozpoznaje. Wartość jest prawdziwa, ale nazwa
wielkości to przybliżenie, więc taki odczyt nie trafia do MQTT ani Home
Assistanta. **Szczegóły (JSON)** pokazują to, co mostek zdekodował z ostatniej
ramki: pola nazwane tak jak w MQTT i Home Assistancie, warstwę ramki
(`telegram`) i rekordy DIF/VIF.

### Numer licznika a jego zapis w telegramie
Panel i logi pokazują numer licznika **normalnie** — tak, jak czytasz go z
tarczy. Ale jeśli zajrzysz w **surową ramkę** (hex w zakładce „Logi” lub przy
analizie), ten sam numer wygląda inaczej: jest zapisany **bajtami w odwrotnej
kolejności** (kodowanie BCD, little-endian). To normalne dla wM-Bus, nie błąd.

Numer dzieli się na pary cyfr (bajty), a w telegramie idą one **od końca**:

```
numer na liczniku:   12 34 56 78
w surowej ramce:     78 56 34 12
```

Żeby odczytać numer z ramki, robisz to samo wstecz — bierzesz cztery bajty
adresu i odwracasz ich kolejność. Urządzenie robi to za Ciebie, więc na liście
i w odczytach masz już numer w czytelnej postaci; odwrócony zapis zobaczysz tylko
patrząc bezpośrednio w bajty telegramu.

> U niektórych liczników za nadawanie odpowiada osobny
> moduł radiowy z własnym numerem — wtedy na liście jako `id` widać numer
> nadajnika, a numer z tarczy bywa przenoszony **w środku** telegramu (firmware
> pokazuje go w logach jako „↳ licznik …”). Jeśli numery się nie zgadzają, to
> może być właśnie ten przypadek — porównaj, zanim uznasz licznik za obcy.

### Wodomierze Techem — dwie ramki z jednego licznika

Wodomierze **Techem** to najczęstszy przypadek, w którym jeden licznik nadaje
**dwie różne ramki**: jedną **niekodowaną** (jawną) i jedną **zaszyfrowaną**.
To nie błąd ani duplikat. Jeden licznik ma dwa numery:

| Numer | Skąd | Gdzie go widać |
|---|---|---|
| **Numer z tarczy** | wydrukowany na liczniku wody | na liście jako `dial` / „numer z tarczy” |
| **ID modułu radiowego (DLL)** | nadany fabrycznie modułowi-nadajnikowi | na liście jako `id`, adres w nagłówku ramki |
| — | (payload zaszyfrowany) | niedostępny bez klucza |

Moduł radiowy jest **fizycznie osobnym urządzeniem** doczepionym do wodomierza,
więc ma **własny numer**, inny niż ten z tarczy. Stąd biorą się dwa numery dla
jednego licznika.

**Jak wyglądają obie ramki — na przykładzie dwóch prawdziwych wodomierzy:**

```
                          ┌─ RAMKA NIEKODOWANA (jawna) ────────────────┐
                          │  tryb T1 · sterownik mkradio3              │
                          │  adres w ramce = ID MODUŁU                 │
   Zimna woda             │  NIESIE: odczyt objętości                 │
   tarcza 35205528  ──────┤  numer z tarczy NIE występuje w tej ramce │
   moduł  01411489        └───────────────────────────────────────────┘
                          ┌─ RAMKA KODOWANA (zaszyfrowana) ────────────┐
                          │  tryb C1 · typ 0x37 „konwerter radiowy”   │
                          │  adres w ramce = ID MODUŁU (ten sam)      │
                          │  jawny nagłówek: NUMER Z TARCZY 35205528  │
                          │  payload: zaszyfrowany (mode 5) 🔒        │
                          └───────────────────────────────────────────┘
```

Ten sam schemat dla ciepłej wody: tarcza **34541205** ↔ moduł **10279416**.

**Zależności między numerami — o co tu chodzi:**

- **ID modułu** (`01411489`, `10279416`) to numer, którym licznik przedstawia
  się w eterze — w **obu** ramkach jest taki sam. To jego adres na liście.
- **Numer z tarczy** (`35205528`, `34541205`) — ten, który znasz z licznika —
  **nie pojawia się w ramce jawnej w ogóle**. Występuje **tylko** w jawnym
  nagłówku ramki zaszyfrowanej. Dlatego urządzenie potrafi go pokazać przy
  liczniku (para moduł ↔ tarcza), mimo że sam klucz jest nieznany.
- **Odczyt** (objętość wody) niesie **wyłącznie ramka niekodowana**. To na niej
  stoi cały odczyt Techema — dlatego liczniki działają automatycznie, sterownik
  `mkradio3`, **bez żadnego klucza**.
- **Ramka zaszyfrowana** jest przydatna z jednego powodu: to z niej wyciągamy
  **numer z tarczy** do sparowania. Co niesie jej payload — nie wiadomo i bez
  klucza się nie dowiemy (patrz niżej).

> 🔒 **Klucza do ramki zaszyfrowanej Techem nie da się odzyskać** — każdy
> licznik ma własny, losowy klucz. Nie jest potrzebny: **cały odczyt masz
> z ramki jawnej**.

> **W skrócie:** jeśli na liście zobaczysz przy jednym wodomierzu Techem numer
> `id` inny niż numer z tarczy — tak ma być. `id` to moduł radiowy, numer z
> tarczy urządzenie dokłada z osobnej, rzadszej ramki zaszyfrowanej. Nie kasuj
> „obcego” licznika, zanim nie sprawdzisz, czy to nie moduł Twojego własnego.

### Konfiguracja licznika

W szczegółach licznika (lub przyciskiem **+ Dodaj licznik**, jeśli chcesz dodać
go ręcznie, zanim się odezwie) ustawiasz:

- **ID licznika (8 cyfr)** — numer urządzenia (przy ręcznym dodawaniu).
- **Nazwa** — przyjazna etykieta, np. „Zimna woda · łazienka”.
- **Sterownik** — sposób dekodowania odczytów:
  - **auto (generyczny DIF/VIF)** — dobry domyślny wybór, działa dla większości
    standardowych liczników.
  - konkretny sterownik — wybierz, jeśli wiesz, jakiego producenta jest licznik
    i „auto” nie pokazuje sensownych wartości.
- **Typ urządzenia** — np. Wodomierz (zimna/ciepła woda), Ciepłomierz, Gazomierz,
  Licznik energii elektrycznej, Podzielnik kosztów (HCA), Czujnik/inne. Wpływa
  tylko na ikonę i opis; jeśli zostawisz „Nieznany”, dostroi się z odebranej ramki.
- **Klucz AES-128** — 32 znaki szesnastkowe (0–9, A–F). Wpisz, jeśli licznik
  nadaje zaszyfrowany (kłódka 🔒). Bez prawidłowego klucza wartości nie zostaną
  odczytane. Przycisk **Usuń zapisany klucz** czyści wcześniej zapisany klucz.

> **Wodomierze Sensus iPerl (i pokrewne Itron)** — na tarczy numer bywa
> wydrukowany z prefiksem, np. „8 SEN 2086 3703”. Do pola **ID licznika** wpisz
> po prostu osiem cyfr po oznaczeniu „SEN” (tu: `20863703`) — firmware sam
> dopasuje je do ramki (nie odwracasz bajtów, nie przeliczasz na hex). iPerl ma
> **wbudowany klucz fabryczny**, więc najpierw zostaw pole **Klucz AES** puste
> (sterownik `iperl`). Klucz ten nie pasuje do każdego egzemplarza: jeśli mimo
> odbioru ramek nie ma odczytu, poproś wodociągi o klucz AES do tego licznika
> i wpisz go w tym polu.

Zapisz przyciskiem **Dodaj licznik**. Urządzenie od razu odczytuje ostatnią
ramkę tego licznika, więc wartości albo komunikat o złym kluczu zobaczysz bez
czekania na kolejną transmisję. Licznik do usunięcia: **Usuń licznik**.
Licznika sparowanego z modułem MRB-P1 nie usuniesz z panelu — najpierw trzeba
odparować moduł lokalnie.

Pod historią odczytów panel pokazuje **Min** i **Max**: najmniejszą i największą
wartość od startu urządzenia albo od chwili, gdy bufor historii się zapełnił
i najstarsze punkty wypadły.

Gdy zapisanych liczników jest już 64, panel pokaże komunikat „Limit zapisanych
liczników” i nie doda kolejnego. Usuń licznik, którego nie potrzebujesz,
i spróbuj ponownie.

> 🔑 **Skąd wziąć klucz AES?** Od administratora/dostawcy liczników (spółdzielnia,
> firma rozliczeniowa, producent). Urządzenie samo nie złamie szyfrowania —
> bez klucza zobaczysz, że licznik istnieje i jak mocny ma sygnał, ale nie odczyty.
> Czy Twój model w ogóle potrzebuje klucza, sprawdzisz w
> [macierzy zgodności](https://meterradiobridge.pl/zgodnosc) — część liczników nadaje jawnie, a część ma klucz
> wbudowany w urządzenie.

---

## 6. Zakładka „Logi”

Strumień **ostatnich odebranych ramek radiowych**. Najprostszy sposób sprawdzić,
czy urządzenie w ogóle coś słyszy. U góry jest licznik ramek i przycisk
**Wyczyść** (czyści tylko podgląd — nie kasuje liczników ani historii). Kropka
przy ikonie zakładki sygnalizuje nowe ramki od ostatniego wejścia.

Przycisk **Kopiuj** umieszcza w schowku wersję firmware i wszystkie ramki z
listy, gotowe do wklejenia w mailu do pomocy technicznej. Kopia nie zawiera
kluczy AES ani haseł, ale zawiera numery liczników odebranych w okolicy, także
cudzych.

Gdy lista jest pusta, urządzenie jeszcze nic nie odebrało — sprawdź antenę
i ustawienie urządzenia względem liczników.

---

## 7. Zakładka „Ustawienia”

Sekcje opisane w kolejności od góry panelu.

### Dostęp do panelu (ustaw hasło!)
Ustaw **Użytkownik** i **Hasło**, żeby panel wymagał logowania. Puste pole
użytkownika = brak hasła (każdy w sieci ma dostęp do podglądu i ustawień).
Zmiana loginu albo hasła działa po restarcie urządzenia.

> 🔐 **Operacje wrażliwe wymagają ustawionego hasła.** Dopóki nie ustawisz hasła
> panelu, **zablokowane** są (zwracają błąd 403):
> - **Aktualizacja firmware (OTA)** — żeby nikt z Twojej sieci nie wgrał obcego
>   oprogramowania na świeżym urządzeniu,
> - **Eksport i import konfiguracji** — bo plik zawiera **klucze AES** Twoich
>   liczników.
>
> Podgląd liczników i pierwsza konfiguracja Wi-Fi działają bez hasła, ale by
> aktualizować firmware lub robić kopie — **najpierw ustaw hasło tutaj**. Tym
> bardziej, jeśli wpisujesz klucze AES.

> 🛡️ **Ochrona przed zgadywaniem hasła:** po kilku błędnych próbach logowania
> urządzenie chwilowo blokuje kolejne (na ok. minutę). To normalne — odczekaj
> i wpisz poprawne hasło.

> 🛡️ **Ochrona przed obcymi stronami.** Od wersji 1.17.175 urządzenie przyjmuje
> zmiany z przeglądarki tylko z własnego panelu: zapis ustawień, wgranie firmware,
> usunięcie licznika i pozostałe. Inna strona otwarta w tej samej przeglądarce
> niczego nie zmieni, nawet jeśli w drugiej karcie masz otwarty panel po
> zalogowaniu. Home Assistant, skrypty i `curl` działają jak dotąd.

### WiFi
Sieć, z którą łączy się urządzenie. Tu też zmienisz ją na inną (**Skan otoczenia**
pomaga wybrać). Po zmianie urządzenie się zrestartuje.

### MQTT (integracja z Home Assistantem)
Pozwala wysyłać odczyty do **Home Assistanta** lub innego brokera MQTT.
- **Włącz MQTT** — przełącznik.
- **Host / IP**, **Port** (zwykle 1883; z TLS zwykle 8883), **Użytkownik**, **Hasło** — dane brokera.
- **TLS / SSL** i **Certyfikat CA (PEM)** — szyfrowanie połączenia, opis niżej.
  Z certyfikatem CA mostek sprawdza też tożsamość brokera; bez CA połączenie jest
  tylko szyfrowane.
- **Prefix** — początek tematów MQTT (np. `wmbus`).
- **Site ID** — drugi człon tematów, `{prefix}/{site_id}/…`; rozróżnia mostki na
  jednym brokerze. Puste pole = MAC urządzenia bez separatorów. Pod polem panel
  pokazuje wynikowy prefiks tematów.
- **Minimalny odstęp publikacji [s]** — `0` publikuje każdy odczyt. Większy
  odstęp zmniejsza ruch MQTT kosztem aktualności danych w Home Assistancie.
- **Język nazw w Home Assistancie** — zmiana odświeża nazwy encji;
  identyfikatory i historia zostają.
- **Alert „licznik zaginął” — godziny** — po ilu godzinach ciszy wysłać alert,
  że licznik przestał nadawać (`0` = wyłączone). Pole jest widoczne po włączeniu
  MQTT. Dotyczy liczników z nadaną nazwą; alert idzie na temat
  `{prefix}/{site_id}/{id}/alert`.

Po włączeniu liczniki z nadaną nazwą pojawią się w Home Assistancie automatycznie
(autodiscovery) jako encje — nie trzeba nic dopisywać w konfiguracji HA.

Encja licznika pokazuje ostatni odczyt także wtedy, gdy licznik długo milczy.
Niektóre moduły nadają tylko w dni robocze w godzinach pracy (tak ustawiają je
wodociągi albo administrator), więc w nocy i w weekend nowych odczytów nie ma.
Od firmware 1.17.156 encje takich liczników nie przechodzą wtedy w stan
„niedostępne”. Gdy wyłączy się sam mostek, Home Assistant oznaczy jego encje
jako niedostępne.

Zmiany ustawień MQTT stosują się **od razu, bez restartu urządzenia** — mostek
sam rozłącza się i łączy z nowymi parametrami.

### Zużycia okresowe a stan liczydła (statystyki w Home Assistancie)

Część liczników Techem nie nadaje przez radio stanu liczydła wprost, tylko dwie
liczby związane z okresem rozliczeniowym — a mostek publikuje ich sumę. Co ta
suma znaczy, zależy od rodzaju licznika:

- **Wodomierze Techem** (sterowniki `mkradio3`/`mkradio4`) nadają **stan
  liczydła w dniu rozliczenia** oraz **zużycie od tego dnia**. Suma to po
  prostu bieżący stan liczydła — rośnie płynnie przez cały rok, także w dniu
  rozliczeniowym. Statystyki i panel Energia działają bez niespodzianek.
- **Ciepłomierze Techem** (sterowniki `compact5`/`vario451`) nadają **zużycie
  poprzedniego okresu** i **zużycie bieżącego okresu** — stanu liczydła w ogóle
  nie ma w ramce. W dniu rozliczenia suma **spada**: stare zużycie wypada,
  bieżące startuje od zera. Home Assistant traktuje spadek sumy narastającej
  jak wymianę licznika i tego jednego dnia dopisze do statystyk zawyżone
  zużycie.

Jeśli taki ciepłomierz jest dodany do panelu Energia, raz w roku — po dniu
rozliczeniowym — trzeba poprawić statystykę ręcznie: **Narzędzia deweloperskie →
Statystyki → wybierz encję → Dostosuj sumę**. Encje „Energia poprz. okresu”
i „Energia bież. okresu” są tylko informacyjne: mostek celowo nie tworzy dla
nich statystyk długoterminowych, więc nie da się ich (błędnie) dodać do panelu
Energia.

Osobna sprawa to aktualizacja z wersji sprzed 1.16.79. Zmieniła się wtedy
tożsamość encji, więc Home Assistant założył je od nowa, a panel Energia bywa
zatrzymany w dniu aktualizacji, choć odczyty lecą normalnie. Historia nie
przepada — zostaje pod starą nazwą i da się do niej wrócić. Procedura z gotowym
skryptem jest na [meterradiobridge.pl/ha-statystyki](https://meterradiobridge.pl/ha-statystyki).

### MQTT po TLS (szyfrowanie i weryfikacja brokera)

Włączenie **TLS / SSL** szyfruje połączenie z brokerem (podsłuch w sieci nie
zobaczy danych ani hasła MQTT). Przełącznik sam podpowie port **8883**.

Samo szyfrowanie nie sprawdza jednak, **z kim** rozmawiasz. Do tego służy pole
**Certyfikat CA (PEM)** — wklej tu certyfikat urzędu (CA), który podpisał
certyfikat Twojego brokera:
- **broker w chmurze** (np. HiveMQ Cloud) — certyfikat CA znajdziesz
  w dokumentacji dostawcy;
- **własny broker** (np. Mosquitto) — plik `ca.crt` z przepisu poniżej.

Z ustawionym CA mostek weryfikuje certyfikat brokera (podpis, adres, daty
ważności) i **odmówi połączenia z podszywającym się serwerem**. Pod polem
widać, komu mostek ufa: nazwę CA, wystawcę, datę ważności i **odcisk SHA-256**
— możesz go porównać z odciskiem na serwerze
(`openssl x509 -in ca.crt -noout -fingerprint -sha256`).

Zasady pola: puste przy zapisie = zachowaj obecny certyfikat; wklejony tekst =
ustaw nowy; **Usuń CA** = wróć do samego szyfrowania bez weryfikacji.

> Weryfikacja certyfikatu wymaga poprawnego czasu — urządzenie musi mieć
> synchronizację NTP (sekcja System pokaże `NTP: ✓ OK`).

#### Własny broker Mosquitto z TLS (przepis)

Na maszynie z brokerem (przykład: Linux, mosquitto 2.x):

> ⚠️ **Łączysz się po adresie IP?** Wpisz ten adres w certyfikacie **dwa razy**:
> raz jako `IP.1` i raz jako `DNS.1`. Mostek (mbedtls w ESP32) sprawdza adres
> tylko po wpisach `DNS` — bez tego drugiego odrzuci certyfikat, a w logu brokera
> zobaczysz `bad certificate`. Widać to w polu `[alt]` poniżej.

```bash
# 1. Własny urząd (CA) — 10 lat; klucz ca.key trzymaj w tajemnicy
openssl genrsa -out ca.key 2048
openssl req -x509 -new -key ca.key -sha256 -days 3650 \
  -subj "/CN=MQTT-CA-MOJDOM" -out ca.crt

# 2. Certyfikat serwera — w SAN adresy, którymi łączą się klienci
#    (adres IP jako IP.x ORAZ DNS.x — patrz uwaga nad blokiem)
cat > san.cnf <<EOF
[req]
distinguished_name = dn
req_extensions = ext
prompt = no
[dn]
CN = MQTT-MOJDOM
[ext]
subjectAltName = @alt
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
[alt]
IP.1  = 192.168.1.100
DNS.1 = 192.168.1.100
DNS.2 = localhost
EOF
openssl genrsa -out server.key 2048
openssl req -new -key server.key -config san.cnf -out server.csr
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 3650 -sha256 -extensions ext -extfile san.cnf -out server.crt

# 3. Konfiguracja mosquitto — dodatkowy listener TLS (jawny 1883 może zostać)
sudo install -m 644 server.crt /etc/mosquitto/certs/
sudo install -m 640 -g mosquitto server.key /etc/mosquitto/certs/
sudo tee /etc/mosquitto/conf.d/tls.conf >/dev/null <<EOF
listener 8883
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key
EOF
sudo systemctl restart mosquitto
```

W panelu mostka: **Port** `8883`, **TLS / SSL** włączone, do pola
**Certyfikat CA (PEM)** wklej zawartość `ca.crt` — i Zapisz. Test z innego
komputera: `mosquitto_sub -h 192.168.1.100 -p 8883 --cafile ca.crt -v -t 'wmbus/#'`.

### Webhook
Wysyła odczyt jako **HTTP POST (JSON)** pod wskazany adres przy każdym pomiarze
nazwanego licznika — przydatne do własnych skryptów/systemów.
- **Włącz webhook**, **URL (HTTP POST)** — np. `http://serwer:5678/webhook`.

### REST API
**Włącz REST API**, by odpytywać urządzenie z własnych skryptów/systemów. Adresy
zaczynają się od `http://meterradiobridge.local` (lub adresu IP), a odpowiedzi są w formacie
**JSON**. Jeśli panel ma hasło, zapytania też go wymagają (HTTP Basic Auth,
np. `curl -u użytkownik:hasło ...`).

Najważniejsze endpointy:

| Metoda | Adres | Opis |
|---|---|---|
| GET | `/api/status` | Stan urządzenia: wersja, czas pracy, Wi-Fi, NTP oraz `diag` (liczniki ramek, błędów, CRC, nieudanych deszyfrowań, duplikatów, resetów) |
| GET | `/api/meters` | Lista liczników z ostatnimi odczytami, sygnałem i statusem. Pole `saved` odróżnia zapisane od wykrytych |
| GET | `/api/drivers` | Lista dostępnych sterowników (do pola „Sterownik”) |
| GET | `/api/frames` | Ostatnie surowe ramki radiowe (podgląd/diagnostyka) |
| GET | `/api/settings` | Bieżące ustawienia urządzenia |
| GET | `/api/wifi_scan` | Skan sieci Wi-Fi w zasięgu |
| GET | `/api/config/export` | Pobranie kopii konfiguracji liczników (JSON) |
| POST | `/api/config/import` | Wgranie zapisanej konfiguracji liczników |
| POST | `/api/meter` | Dodanie/zmiana licznika — `{id, name, driver, key, active}` |
| GET / DELETE | `/api/meter/<id>` | Odczyt / usunięcie pojedynczego licznika |
| POST | `/api/restart` | Restart urządzenia |

Od firmware 1.17.162 `/api/meters` zwraca dla wykrytych liczników najwyżej
jeden rekord (odczyt główny) i nie podaje surowej ramki `raw_hex`. Pełny wpis
z ramką zwraca `/api/meter/<id>`. Zapisane liczniki mają w liście wszystkie
rekordy, jak wcześniej. `/api/status` podaje w `diag` liczby `meters_saved`,
`meters_saved_max`, `meters_discovered` i `meters_discovered_max`.

Przykład — szybki podgląd statusu z komputera:

```
curl http://meterradiobridge.local/api/status
```

### Radio (tryb nasłuchu)
**T1 + C1 (868.95 MHz) — automatycznie.** Tryby T1 i C1 nadają na tej samej
częstotliwości (różni je tylko sposób kodowania), więc urządzenie nasłuchuje
ich **jednocześnie** i samo rozpoznaje tryb każdej odebranej ramki. Nie musisz
nic wybierać ani przełączać — liczniki T1 (np. wodomierze) i C1 (np. podzielniki
ciepła Qundis) są łapane razem, bez utraty ramek.

W wariancie z modułem **MRB-P1** panel pokazuje też jego konfigurację. Tryb C2
służy tylko do zabezpieczonej komunikacji mostka z modułem. Parowanie
i przekazywanie kluczy wymagają hasła panelu; sekrety nie są później
pokazywane ani zapisywane w kopii konfiguracji. Numer urządzenia, DEVICE ID
i kod parowania są na karcie dołączonej do modułu; mostek sparuje tylko moduł
zgodny z tą kartą. Zapisanych kluczy EK i AK nie da się odczytać — zostają
w module, a pola w panelu służą wyłącznie do przekazania nowych („Pokaż” działa
tylko dla właśnie wpisanej wartości). Nowe klucze trafiają najpierw do slotu
testowego; dotychczasowa konfiguracja działa dalej, dopóki moduł nie odczyta
poprawnej ramki nowymi kluczami. Moduł okresowo wysyła
zabezpieczony heartbeat; **Sprawdź teraz** robi świeży test w obie strony i nie
zmienia konfiguracji. Zapis ramki z licznika P1 czeka na jedną pełną ramkę
i zapisuje ją do pliku diagnostycznego; w tym czasie można opuścić ekran. Plik
może zawierać dane o zużyciu — udostępniaj go tylko zaufanej osobie.

**Filtr odbiornika.** Do wyboru są cztery szerokości: 156 kHz (domyślna),
187 kHz, 234 kHz i 312 kHz. Najwięcej odczytów daje 156 kHz. Jeśli szerszy
filtr jest potrzebny, zacznij od 187 kHz. Szerszy filtr wybierz
tylko wtedy, gdy licznik jest w zasięgu, a odbiera się rzadko: może nadawać
trochę obok swojej częstotliwości. Szerszy filtr przepuszcza też więcej szumu,
więc najsłabsze liczniki mogą odbierać się gorzej. Po zapisaniu zmiany
urządzenie się restartuje. Wynik porównaj po dobie w kolumnie ramek licznika.

### Strefa czasowa
- **Strefa** — żeby czasy w panelu były lokalne. Do systemów zewnętrznych dane
  wychodzą zawsze w UTC.

### System (informacje)
Pola **tylko do odczytu** — bieżący stan urządzenia: **Wersja** oprogramowania,
**IP**, **WiFi RSSI** (siła sygnału), **Wolny heap** (wolna pamięć), **Uptime**
(czas pracy), liczba **Liczników**, **Odbiór radiowy** oraz status **NTP**
(synchronizacja zegara z internetu — daje poprawne znaczniki czasu). Te same
liczniki diagnostyczne są też dostępne pod
`http://meterradiobridge.local/api/status` (pole `diag`).

Dwa z tych pól ostrzegają, zanim zauważysz brak odczytów:

- **Liczniki** pokazują obie grupy, np. `zapisane 12 / 64 · wykryte 87`.
  Pomarańczowe pole oznacza, że zapisanych jest już 64. Usuń wtedy liczniki,
  których nie potrzebujesz. Grupa wykrytych nie ma takiego ostrzeżenia, bo sama
  robi miejsce dla nowych liczników.
- **Odbiór radiowy** pokazuje `✓ OK`, dopóki spływają ramki. Gdy przez pół
  godziny nie przyjdzie żadna, pojawi się `cisza …` — urządzenie samo
  przestawia wtedy odbiornik co 30 minut. Jeśli cisza nie mija, sprawdź
  antenę i to, czy licznik jest w zasięgu.

### Aktualizacja

Urządzenie z dostępem do internetu **samo sprawdza** mniej więcej co 6 godzin,
czy jest nowe wydanie — ale **nigdy nie instaluje go bez Twojej zgody**.
O instalacji zawsze decydujesz Ty.

- **Sprawdzaj automatycznie** — gdy pojawi się nowa wersja, zobaczysz ją
  w tej sekcji panelu, a przy włączonym MQTT urządzenie wyśle alert
  `update_available` na temat `{prefix}/bridge/alert`.
- **Sprawdź teraz** — sprawdza od razu i pokazuje wynik z krótkim opisem
  wydania. Gdy sprawdzenie się nie uda (brak internetu, serwer chwilowo
  niedostępny), panel pokazuje pomarańczowe ostrzeżenie; urządzenie działa
  dalej normalnie i spróbuje ponownie przy następnym sprawdzeniu.
- **Zainstaluj teraz** — pojawia się, gdy jest dostępna nowsza wersja.
  Po potwierdzeniu urządzenie pobiera wydanie, instaluje je i restartuje się
  na kilkanaście sekund; odczyty i ustawienia zostają. Instalacja wymaga
  ustawionego hasła panelu.

Każde wydanie jest **podpisane cyfrowo** — urządzenie odrzuci obraz uszkodzony
albo podmieniony.

> 💾 **Przed aktualizacją zrób kopię zapasową** (*Ustawienia → Zarządzanie →
> Eksport konfiguracji*). Firmware starsze niż 1.17.162 przy ponad 23
> zapisanych licznikach mogło nie zapisać konfiguracji trwale. Klucze AES były
> wtedy tylko w pamięci roboczej i znikają przy każdym restarcie, także przy
> aktualizacji. Po takim restarcie liczniki mają nazwy, ale pokazują błąd
> klucza, a w *Ustawienia → System* pamięć konfiguracji ma stan „odbudowana”.
> Wczytaj wtedy kopię (*Import konfiguracji*). Od 1.17.162 urządzenie zapisuje
> trwale wszystkie 64 zapisane liczniki.

> 🌐 **Urządzenie w sieci bez internetu?** Od 6 września 2026 starsze mostki
> aktualizują się wyłącznie przez OTA, a pliki do pobrania są tylko dla mostków
> gen-2 ([meterradiobridge.pl/firmware](https://meterradiobridge.pl/firmware)). Jeśli
> mostek nie ma dostępu do internetu, napisz do nas; pomożemy zaktualizować go
> w inny sposób. Pole *Zarządzanie → Aktualizacja z pliku* zostaje w panelu
> i działa, ale plik musisz otrzymać od nas.

Od wersji 1.16.85 instalacja OTA uruchamiana z panelu pobiera razem firmware i
pasujący do niego interfejs, więc panelu nie aktualizujesz osobno. Pole
**interfejs** w *Zarządzanie → Aktualizacja z pliku* służy przy aktualizacji
z plików (ze strony dla gen-2 albo otrzymanych od nas). Przy
aktualizacji z plików wgraj najpierw firmware, a po restarcie interfejs.
Odczyty i ustawienia zostają.

---

### Zarządzanie (kopie, aktualizacja, reset)

> 🔐 **Eksport, import i aktualizacja firmware wymagają ustawionego hasła panelu**
> (*Ustawienia → Dostęp do panelu*). Bez hasła te funkcje są zablokowane (błąd
> 403) — to ochrona kluczy AES i przed wgraniem obcego oprogramowania.

Na dole zakładki Ustawienia:

- **Eksport konfiguracji** — pobiera plik z ustawieniami liczników (nazwy,
  sterowniki, klucze). Trzymaj go jako kopię zapasową.
- **Import konfiguracji** — wgrywa wcześniej zapisany plik (np. po wymianie
  urządzenia lub przywróceniu).
- **Aktualizacja z pliku (.bin)** — ręczne wgranie wydania otrzymanego
  bezpośrednio od nas (dla mostków gen-2 pliki są na [meterradiobridge.pl/firmware](https://meterradiobridge.pl/firmware)):
  wskaż plik `firmware.bin` **i** podpis `.sig`, urządzenie zweryfikuje podpis
  wydania i po wgraniu się zrestartuje. Strona ma też drugie pole — **interfejs**
  (`littlefs.bin`, sam panel web) — używane przy aktualizacjach interfejsu.
  Ustawienia (liczniki, MQTT, hasło…) są zachowane.
- **Uruchom ponownie** — zwykły restart.

### Kopia zapasowa i bezpieczeństwo

Konfiguracja liczników (nazwy, sterowniki, **klucze AES**) leży w trwałej pamięci
urządzenia i **przeżywa restart oraz aktualizację firmware**. Kopia przyda się,
gdy urządzenie się zepsuje, zginie albo przywrócisz ustawienia fabryczne. Masz
trzy sposoby; pierwszy wystarcza większości użytkowników.

**1. Eksport i import ręczny (zalecane).** W *Ustawienia → Zarządzanie*:
*Eksport konfiguracji* pobiera plik `.json` (na telefon/komputer), *Import
konfiguracji* go przywraca — jednym kliknięciem. Plik trzymaj w bezpiecznym
miejscu (zawiera klucze AES). **Wymaga ustawionego hasła panelu** (*Dostęp do
panelu*) — bez niego eksport/import są zablokowane (ochrona kluczy).

**2. Przypominanie o kopii (przełącznik „Przypominaj o kopii”, domyślnie WŁ.).**
Po dodaniu/zmianie licznika panel przypomni Ci o zrobieniu kopii. Możesz wyłączyć
w *Ustawienia → Kopia zapasowa*.

**3. Kopia do MQTT (retained) — opcjonalne, domyślnie WYŁĄCZONE.**
Po włączeniu urządzenie publikuje całą konfigurację jako wiadomość *retained* na
temat `{prefix}/_backup/config`. Broker przechowuje ostatnią wersję, więc kopia
żyje poza urządzeniem i przetrwa nawet jego wymianę (przywracasz, wczytując tę
wiadomość z brokera albo z Home Assistanta i importując).

> ⚠️ **ZAGROŻENIE BEZPIECZEŃSTWA — przeczytaj przed włączeniem.**
> Konfiguracja zawiera **klucze AES Twoich liczników**. Włączając kopię do MQTT:
> - **klucze AES opuszczają urządzenie** i trafiają na broker, i to **trwale**
>   (wiadomość retained zostaje, dopóki jej nie skasujesz),
> - **każdy z dostępem do brokera uzyskuje te klucze** — a więc może odczytywać
>   dane Twoich liczników (zużycie), a w niektórych sytuacjach podszyć się pod licznik,
> - na **publicznym lub źle zabezpieczonym brokerze oznacza to wyciek kluczy**.
>
> Włączaj **wyłącznie** na **własnym, zaufanym, zabezpieczonym** brokerze:
> z uwierzytelnianiem i listami ACL, najlepiej po **TLS**, **niedostępnym z
> internetu**. Przy włączaniu panel poprosi o potwierdzenie tego ryzyka.
>
> **Wyłączenie:** po wyłączeniu przełącznika i restarcie urządzenie czyści
> wiadomość retained (publikuje pustą). Pamiętaj jednak, że broker mógł ją wcześniej
> zalogować/zreplikować — w razie wątpliwości rozważ wymianę kluczy w licznikach.

Jeśli nie masz pewności — **nie włączaj kopii do MQTT** i korzystaj z eksportu
ręcznego. Kopia jest ta sama, a klucze nie trafiają na broker.

### Przywrócenie ustawień fabrycznych (factory reset)
W panelu nie ma takiego przycisku. Ustawienia fabryczne przywraca **przycisk na
urządzeniu**, wciśnięty przez 5 sekund. Reset kasuje ustawienia, liczniki
(z kluczami AES) i historię. Krok po kroku — **rozdział 3**.

---

## 8. Rozwiązywanie problemów

| Problem | Co zrobić |
|---|---|
| Nie widzę żadnych liczników | Daj kilka–kilkanaście minut (niektóre liczniki nadają rzadko, nawet raz na godzinę). Sprawdź, czy antena jest dokręcona, i ustaw urządzenie bliżej liczników. T1 i C1 są nasłuchiwane jednocześnie — trybu nie trzeba zmieniać. |
| Licznik widoczny, ale bez odczytów, z kłódką 🔒 | Jest zaszyfrowany — wpisz **Klucz AES-128** w jego konfiguracji. |
| Wartości wyglądają bez sensu | Zmień **Sterownik** z „auto” na właściwy dla producenta, albo sprawdź **Typ urządzenia**. |
| `meterradiobridge.local` nie otwiera się | Wejdź po adresie IP urządzenia (znajdziesz go na liście klientów routera). |
| Nie pamiętam hasła do panelu | Przywróć ustawienia fabryczne: trzymaj **przycisk** na urządzeniu przez **5 s**, aż dioda błyśnie trzy razy (rozdział 3). Skasuje to również liczniki i klucze AES — trzeba je wpisać na nowo. |
| Dioda mruga „dwa błyski i przerwa”, choć urządzenie ma być w moim Wi-Fi | Nie udało mu się połączyć, więc utworzyło sieć `MeterRadioBridge-Setup` — połącz się z nią i sprawdź nazwę sieci oraz hasło (rozdział 2). Częsta przyczyna: sieć jest na paśmie 5 GHz albo router jest za daleko. |
| Nie mogę zaktualizować firmware / wyeksportować konfiguracji (błąd 403) | Te funkcje **wymagają ustawionego hasła panelu** — ustaw je w *Ustawienia → Dostęp do panelu* i spróbuj ponownie. |
| Wgrywam firmware z pliku i dostaję błąd 409 „same_version” | Ta wersja już działa na urządzeniu. Wgraj nowszą. |
| Panel za serwerem pośredniczącym (np. dostęp z internetu po HTTPS) pokazuje odczyty, ale zapis ustawień kończy się błędem 403 | Ustaw serwer pośredniczący tak, żeby przekazywał do urządzenia nagłówek `Host` albo `X-Forwarded-Host` z adresem, który wpisujesz w przeglądarce, razem z portem, jeśli go podajesz. Po tym nagłówku urządzenie rozpoznaje własny panel. W nginx wystarczy wiersz `proxy_set_header Host $http_host;`. |
| „Za dużo prób logowania” (błąd 429) | Zbyt wiele błędnych haseł pod rząd — odczekaj ok. minutę i wpisz poprawne hasło. |
| Słaby sygnał (RSSI ~ −90) | Przesuń urządzenie bliżej liczników / wyżej / z dala od powierzchni metalowych i innych nadajników. |
| Urządzenie zgubiło Wi-Fi (zmiana routera) | Urządzenie po pewnym czasie samo wystawi awaryjną sieć `MeterRadioBridge-Setup` — połącz się i skonfiguruj nowe Wi-Fi. |
| MQTT z TLS nie łączy się (a bez TLS działa) | 1) Sprawdź port (TLS zwykle **8883**). 2) Sprawdź NTP (*System* → `NTP: ✓ OK`) — weryfikacja certyfikatu wymaga poprawnego czasu. 3) Jeśli łączysz się **po adresie IP** z własnym CA: adres musi być w certyfikacie serwera wpisany w SAN **także jako DNS** (patrz przepis w sekcji MQTT po TLS); objaw po stronie brokera to `bad certificate` w logu. 4) Sprawdź, czy w polu jest CA **brokera**, nie inny certyfikat — pod polem widać nazwę i odcisk zaufanego CA. |

---

## 9. Nierozpoznany licznik? Pomóż ulepszyć dekodowanie

Czasem licznik jest **widoczny** (urządzenie odbiera jego ramki), ale:
- pokazuje **„Inny”/brak sterownika** i żadnych odczytów, albo
- pokazuje **bezsensowne wartości** mimo wybranego sterownika.

Dla tego modelu nie ma jeszcze dekodera. Do jego napisania potrzebne są
**ramki z licznika wraz ze stanem z jego tarczy**.

> 💡 **Najważniejsza rzecz:** odczyt **z tarczy/wyświetlacza licznika** (np.
> `123,456 m³`) zapisany razem z **datą i godziną**. Bez niego ramki nie da się
> zinterpretować. Jeśli licznik ma kilka pól (np. stan bieżący i rozliczeniowy),
> spisz wszystkie.

Zanim zbierzesz materiał, zajrzyj do [macierzy zgodności](https://meterradiobridge.pl/zgodnosc). Część modeli ma
tam opisany status — od „potrzebny klucz indywidualny” po „format własnościowy,
nieobsługiwany” — więc od razu widać, czy brakuje dekodera, czy tylko klucza.

### Najprościej: zbierz ramki w panelu

Od firmware 1.17.180 mostek sam przygotuje plik do zgłoszenia. Zbiera ramki
jednego licznika, dokłada ich treść po odszyfrowaniu i to, co z nich odczytał.
Na starszym firmware pobierz ramki ręcznie, jak w części „Jak pobrać ramki”.

Funkcja działa, gdy panel ma hasło (Ustawienia → Dostęp do panelu) i włączone
REST API (Ustawienia → REST API).

Co musisz zrobić:

1. W zakładce **Liczniki** otwórz licznik, którego dotyczy zgłoszenie.
2. Jeśli licznik jest zaszyfrowany (kłódka 🔒) i masz do niego klucz, wpisz go
   w konfiguracji licznika. Bez klucza w pliku będą tylko zaszyfrowane dane.
3. Kliknij **Zbierz ramki do zgłoszenia** i potwierdź.
4. Zaczekaj. Postęp widać na górze listy liczników. Mostek kończy po 6 ramkach
   albo po 20 minutach, zależnie od tego, co nastąpi wcześniej. Licznik, który
   nadaje rzadko, może nie zdążyć z kompletem. Plik przygotujesz i tak, a
   zbieranie wcześniej przerwiesz przyciskiem **Zatrzymaj**.
5. Spisz stan z wyświetlacza albo tarczy licznika. Bez niego trudno sprawdzić,
   czy mostek odczytuje licznik poprawnie.
6. Kliknij **Przygotuj plik**. Wpisz stan, jednostkę i godzinę odczytu.
   W polu **Uwagi** podaj producenta i model z naklejki licznika.
7. Kliknij **Pobierz plik**. Plik `mrb-zgloszenie-<numer>-<data>-<godzina>.json`
   trafi do folderu Pobrane.
8. Wyślij plik e-mailem na **pomoc@meterradiobridge.pl**. Adres pod formularzem
   w panelu otwiera nową wiadomość z wpisanym tematem. Plik dołącz sam.

W pliku są:

- surowe ramki wybranego licznika (najwyżej 6), z godziną odbioru i siłą
  sygnału,
- treść tych ramek po odszyfrowaniu, jeśli mostek ma klucz,
- to, co mostek z ramek odczytał, i rodzaj licznika, który rozpoznał,
- wersja firmware i statystyki odbioru radia,
- stan licznika i uwagi, które wpiszesz.

W pliku nie ma klucza AES, nazwy licznika nadanej w panelu, ramek innych
liczników (na przykład sąsiadów), nazwy sieci Wi-Fi, adresów IP ani haseł.

Zebrane ramki mostek trzyma tylko w pamięci. Restart je kasuje, a przycisk
**Usuń** usuwa je od razu.

### Co zebrać

1. **Kilka ramek tego licznika** (im więcej, tym lepiej — najlepiej zebrane
   w **różnym czasie**, np. co kilka godzin/dni, żeby wartości się zmieniły).
2. **Odczyt z tarczy** licznika + **data i godzina** odczytu (patrz ramka wyżej).
3. **Oznaczenia z naklejki/tabliczki** licznika: producent, model, numer seryjny.
4. *(opcjonalnie)* **Klucz AES**, jeśli licznik jest zaszyfrowany (kłódka 🔒)
   i chcesz, żeby dało się go zdekodować — patrz uwaga o prywatności niżej.

### Jak pobrać ramki

Ta część dotyczy firmware starszego niż 1.17.180. Na nowszym wystarczy plik
z panelu (patrz wyżej).

**Sposób A — jedna ramka, najprościej.** Włącz **REST API** (Ustawienia →
REST API) i pobierz szczegóły licznika — z komputera w tej samej sieci
(`<numer>` = numer licznika z panelu):

```
curl http://meterradiobridge.local/api/meter/<numer>
```

W odpowiedzi pole `raw_hex` to **surowa ramka w hex** — skopiuj cały ten ciąg.
Wystarczy na początek, ale do dekodera lepiej zebrać kilka.

**Sposób B — wiele ramek, zalecane.** Pobierz ostatnie ramki do pliku:

```
curl http://meterradiobridge.local/api/frames > ramki.json
```

Plik zawiera listę ostatnich ramek; każda ma m.in. pola:
- `id_str` — numer licznika (po nim rozpoznasz „swój”),
- `mfr`, `type` — producent i typ urządzenia,
- `enc` — czy zaszyfrowana, `parsed` — czy się zdekodowała,
- `raw_hex` — **surowa ramka** (to jest najważniejsze).

Powtórz pobranie po kilku godzinach i dołącz kilka plików, żeby wartości
się różniły.

> Jeśli `meterradiobridge.local` nie działa, użyj adresu IP urządzenia (lista klientów
> routera albo Ustawienia). Gdy panel ma hasło, dodaj `-u użytkownik:hasło`.

### Gdzie zgłosić — e-mail albo issue na GitHubie

Plik z panelu i ramki pobrane ręcznie wyślij e-mailem na
**pomoc@meterradiobridge.pl**. Taka wiadomość nie jest publiczna.

Jeśli wolisz zgłoszenie publiczne, załóż **issue** w repozytorium projektu:

> 🐙 **[github.com/jchrzaniuk/MeterRadioBridge/issues](https://github.com/jchrzaniuk/MeterRadioBridge/issues)**
> → przycisk **New issue**. Potrzebne jest darmowe konto GitHub.

W zgłoszeniu dołącz:

1. **Ramki hex** — wklej zawartość pliku `ramki.json` albo same wartości `raw_hex`
   (najlepiej w bloku kodu Markdowna).
2. **Odczyt z tarczy** licznika **+ data i godzina** odczytu.
3. **Model licznika** z naklejki: producent, model, numer seryjny.
4. *(opcjonalnie)* **klucz AES**, jeśli licznik jest zaszyfrowany — patrz uwaga
   o prywatności niżej (issue jest **publiczne**, więc klucza i numeru seryjnego
   nie podawaj, jeśli traktujesz je jako wrażliwe).

### Prywatność — zanim założysz issue

> ⚠️ **Issue na GitHubie jest PUBLICZNE** — widzi je każdy. Wszystko, co tam
> wkleisz, staje się jawne. Przemyśl to:

- **Ramka nieszyfrowana** zawiera **bieżący odczyt** Twojego licznika (zużycie).
  Jeśli traktujesz to jako dane wrażliwe — rozważ, zanim wkleisz publicznie.
- **Klucza AES NIE wklejaj do publicznego issue.** To sekret Twojego licznika —
  pozwala odczytać wszystkie jego transmisje. Bez klucza też pomożesz (ramka +
  model i odczyt z tarczy). Jeśli dekoder będzie wymagał klucza, poprosimy
  o przesłanie go **kanałem prywatnym** (np. e-mailem na kontakt@meterradiobridge.pl).
- **Numer seryjny** bywa wrażliwy — możesz go pominąć lub zamazać; producent
  i model wystarczą do rozpoznania.

---

## 10. Dobre praktyki

- **Ustaw hasło panelu** (Dostęp do panelu) — zwłaszcza z kluczami AES.
- **Zrób eksport konfiguracji** po skonfigurowaniu liczników.
- Postaw urządzenie **centralnie** względem liczników, z dobrą widocznością radiową.
- Zasilaj ze **stabilnego źródła** (dobra ładowarka USB) — urządzenie pracuje 24/7.

---

## 11. Wspierane liczniki (sterowniki)

Urządzenie ma wbudowany zestaw **sterowników** rozpoznających liczniki różnych
producentów. Dla większości standardowych liczników (Kamstrup, Landis+Gyr, Sensus,
Diehl i inne nadające zgodnie z normą EN 13757) wystarcza **auto (generyczny
DIF/VIF)** — po odszyfrowaniu czyta je bez osobnego sterownika. Konkretny
sterownik z listy poniżej wybierz dopiero wtedy, gdy „auto” nie pokazuje sensownych
wartości (sekcja 5 → *Sterownik*). Pełną, aktualną listę masz zawsze w panelu (pole
*Sterownik*) oraz pod `GET /api/drivers`.

> 🔑 **Szczegółowa macierz zgodności jest na stronie.** Tabele poniżej to skrót.
> Pod adresem [meterradiobridge.pl/zgodnosc](https://meterradiobridge.pl/zgodnosc) znajdziesz to samo z wersjami
> telegramów, rodzajem wymaganego klucza i informacją, co jest potwierdzone
> prawdziwą ramką, a co dopiero czeka na próbkę. Jest tam też osobna tabela
> B METERS oraz lista urządzeń, których dziś nie odczytamy.

### ✅ Czytane automatycznie (sterownik „auto”, bez wyboru)

Liczniki nadające zgodnie z normą **EN 13757** urządzenie czyta **samo**, bez
wybierania sterownika — jawne od razu, **zaszyfrowane po wpisaniu klucza AES**
(sekcja 5). Poniżej rodziny i modele potwierdzone, że działają na „auto” (większość
zweryfikowana realnymi ramkami). To **nie wymaga** żadnego z osobnych
sterowników z dalszej części.

| Medium | Producent / model | Klucz |
|---|---|---|
| 💧 Woda | **Minol / Zenner** (Minomess), **Sontex** (Supercom 587) | bez klucza |
| 💧 Woda | **Qundis / Zenner** (QWater 5.5) | jawne: bez; szyfrowane: 🔒 |
| 💧 Woda | **Axioma** (Qalcosonic), Kamstrup, Sensus, Diehl i inne EN 13757 | jawne: bez; szyfrowane: 🔒 |
| 💧 Woda | **Apator Naxom** (OP-04, OP-04-1a, OP-04-1b) | indywidualny 🔒 |
| 💧 Woda | **Itron** (moduły radiowe ITW, m.in. we wodomierzach Allmess), **GWF** | jawne: bez; szyfrowane: 🔒 |
| 💧 Woda | **Ultrimis** (telegram z kodem producenta APA), **Maddalena** (EVO868 i starszy moduł) | jawne: bez; szyfrowane: 🔒 |
| 💧 Woda | **Engelmann** (wodomierz FAW) | jawne: bez; szyfrowane: 🔒 (od 1.17.217) |
| 🔥 Ciepło | **Landis+Gyr** (UltraHeat T550 / UH50) | bez klucza |
| 🔥 Ciepło | **Qundis** (QHeat 5.5) | jawne: bez; szyfrowane: 🔒 |
| 🔥 Ciepło | **Engelmann** (SensoStar), **Itron** (m.in. Allmess UltraMaXX z modułem EquaScan hMIU) | jawne: bez; szyfrowane: 🔒 |
| ❄️ Ciepło i chłód | **Axioma** (Qalcosonic, ciepłomierze i chłodomierze) | jawne: bez; szyfrowane: 🔒 |
| 🔥 Ciepło | Kamstrup (Multical), Techem / L+G (OEM) i inne EN 13757 | jawne: bez; szyfrowane: 🔒 |
| 🔥 Gaz | **Elster / Honeywell**, **Diehl** (Aerius) | bez klucza |
| 🔥 Gaz | **GWF** | jawne: bez; szyfrowane: 🔒 |
| ⚡ Energia | **ABB** (B23 / B24) i inne EN 13757 | jawne: bez; szyfrowane: 🔒 |
| 🌡️ HCA | **Sontex** (868) | bez klucza |
| 🌡️ HCA | **Qundis** (Q Caloric, Caloric 5.5) | jawne: bez; szyfrowane: 🔒 |
| 📡 Czujniki | **Lansen** (temperatura i wilgotność, czujnik drzwi, impulsator, czujnik dymu) | jawne: bez; szyfrowane: 🔒 |

> Jeśli Twojego producenta nie ma na liście, a licznik nadaje wg EN 13757 (większość
> nowych liczników radiowych) — i tak zostanie odczytany na „auto”. Osobne
> sterowniki poniżej są tylko dla formatów **własnościowych**, gdzie sam EN nie
> wystarcza.

---

Osobne sterowniki w podziale na medium. **Pogrubione = potwierdzone na realnych licznikach.**
🔒 = wymaga klucza AES licznika (od dostawcy/administratora).

### 💧 Woda (wodomierze)
| Sterownik | Producent / linia | Klucz |
|---|---|---|
| **`mkradio3`, `mkradio3a`, `mkradio4`, `mkradio4a`** | Techem MK Radio 3/4 | bez klucza |
| **`izar`** | Diehl / IZAR / Sappel (SAP) / Hydrometer (PRIOS) | bez klucza; nakładka przeprogramowana: klucz PRIOS 🔒 |
| **`apator162`** | Apator AT-WMBUS-16-2 | klucz zerowy wbudowany |
| **`apatorna1`** | Apator NA-1 | indywidualny klucz AES 🔒 |
| **`apator_water_b6`** | Apator AT-WMBUS (wodomierz, format 05/07 lub 08/07) | klucz zerowy wbudowany |
| **`apator172`** | Apator AT-WMBUS-17-2 (nakładka wodomierza SV-RTK 2,5) | bez klucza w potwierdzonym wariancie |
| **`iperl`** | Sensus iPerl | klucz fabryczny (wbudowany); część egzemplarzy 🔒 |
| **`hydrus`** | Diehl Hydrus | klucz fabryczny (auto); per-instalacja 🔒 |
| **`bmt`** | B METERS Hydrodigit | bez klucza (auto) |
| **`rfmtx1`** | B METERS RFM-TX1 (starsza nakładka, BMT 05/07) | bez klucza |
| `istawater` | ista | 🔒 |

### 🔥 Ciepło (ciepłomierze)
| Sterownik | Producent / linia | Klucz |
|---|---|---|
| **`compact5`, `vario451`** | Techem | bez klucza |
| **`sharky`** | Diehl Sharky | klucz fabryczny |
| **`bmt`** | B METERS (Hydrocal M3) | bez klucza |
| `rfmtx1` | B METERS RFM-TXH (BMT 06/04) | bez klucza |
| standard EN | Techem / Landis+Gyr (OEM) | jawne: bez; szyfrowane: 🔒 |

### 🌡️ Podzielniki kosztów ciepła (HCA)
| Sterownik | Producent / linia | Klucz |
|---|---|---|
| **`fhkvdataiii`, `fhkvdataiv`** | Techem FHKV | iii: bez; iv: 🔒 |
| **`bfw240radio`** | BFW (podzielnik radiowy) | bez klucza |
| **`apatoreitn`** | Apator EITN (podzielnik elektroniczny) | bez klucza |
| **`apatoreitn40`** | Apator E-ITN 40 (wersje 09 i 0D) | bez klucza |
| **`hydroclima34`** | B METERS HYDROCLIMA (wersja 34) | bez klucza |

> **Podzielniki Techem FHKV wersji 94** nadają pod jednym numerem dwie ramki:
> jawną (stan bieżący, poprzedni i temperatury) oraz zaszyfrowaną (stan
> bieżący, klucz od Techem). Bez klucza urządzenie czyta ramkę jawną. Po
> wpisaniu klucza obie ramki składają się w jeden licznik: stan główny pochodzi
> z ramki zaszyfrowanej, a temperatury i stan poprzedni z jawnej. Działa od
> firmware 1.17.156; wcześniej druga ramka była odrzucana jako „inny licznik
> o tym samym numerze”, a wynik zależał od tego, która przyszła pierwsza. Po
> aktualizacji stan główny takiego podzielnika z kluczem może się jednorazowo
> zmienić, bo teraz zawsze pochodzi z ramki zaszyfrowanej.

> **Podzielniki Techem FHKV wersji 6A** (telegram `TCH 6A/08`, sterownik
> `fhkvdataiv`) mają dwa klucze od Techem: OMS-S i OMS-A. Krótką ramkę, nadawaną
> co 4 minuty, szyfruje klucz OMS-S. Długą ramkę, nadawaną tylko w ciągu dnia,
> szyfruje klucz OMS-A. Urządzenie przyjmuje jeden klucz na licznik i nie
> rozwija profilu miesięcznego z długiej ramki, więc wpisz klucz **OMS-S**. Z
> kluczem OMS-A odczyt przestaje się odświeżać w nocy. Od firmware 1.17.158
> panel nie pokazuje „BŁĄD KLUCZA”, jeśli w ciągu ostatnich 15 minut
> odszyfrowała się ramka drugiego rodzaju od tego samego licznika. Gdy
> komunikat świeci dłużej, klucz jest zły albo wpisano OMS-A i jest noc.

### ⚡ Energia elektryczna
| Sterownik | Producent / linia | Klucz |
|---|---|---|
| **`amiplus`** | Iskra IE.5 / Apator / Elgama GAMA / Sanxing S34U28 (Tauron) | 🔒 od OSD |
| `omnipower` | Kamstrup OmniPower | 🔒 |

### 🔥 Gaz (gazomierze)
| Sterownik | Producent / linia | Klucz |
|---|---|---|
| **`unismart`** | Apator UniSmart / Amiteq | bez klucza (auto) |
| **`apator08`** | Apator (gazomierz/wodomierz, format 08) | bez klucza |
| standard EN „1A” | Apator / Apt (jawne) | bez klucza |

> **Klucze:** część liczników (Diehl/Sappel PRIOS, wodne Apatora, B METERS, niektóre
> Techemy) nadaje **nieszyfrowane** mimo własnościowego formatu — urządzenie odczyta
> je **bez klucza**. Pozostałe wymagają **klucza AES** (🔒), który dostajesz od
> dostawcy/administratora liczników.
>
> **Diehl IZAR z własnym kluczem.** Nakładki IZAR fabrycznie działają bez
> klucza. Wodociągi albo instalator mogą jednak ustawić w nich własny klucz
> PRIOS. Licznik jest wtedy widoczny na liście, ale nie pokazuje stanu. Klucz
> PRIOS ma 16 znaków hex, a pole w panelu przyjmuje 32, więc wpisz go **dwa
> razy pod rząd** (np. `C0FFEE0123456789C0FFEE0123456789`). Wpisany klucz
> zastępuje fabryczny. Jeśli jest zły, przy liczniku na liście pojawi się
> czerwony trójkąt („Deszyfrowanie nieudane — sprawdź klucz”), a stan przestanie
> się odświeżać — zostaje ostatni odczytany. Działa od firmware 1.17.97.
>
> **Diehl IZAR z modułem DME.** Część nakładek IZAR nadaje jako producent DME,
> a numer modułu zaczyna się w ramce od bajtów `78 07` albo `78 06`. Od firmware
> 1.17.156 urządzenie rozpoznaje je samo i odczytuje, bez wybierania
> sterownika i bez klucza. Wcześniej były widoczne na liście bez stanu.
>
> **Liczniki z dwoma rodzajami ramek.** Niektóre liczniki nadają na zmianę dwie
> ramki o różnej zawartości, np. jedną ze stanem bieżącym, drugą ze stanem na
> dzień rozliczenia. Od firmware 1.17.156 urządzenie łączy wartości z obu: nowa
> ramka podmienia tylko swoje pola, a pola z drugiej ramki zostają, dopóki są
> świeże (do 72 godzin). U podzielników kosztów (HCA) stanem głównym jest
> odczyt bieżący. Wartość na dzień rozliczenia nie zostaje stanem głównym.
>
> **Wzmacniak w sieci?** Urządzenia infrastruktury (np. wzmacniak Fidelix)
> MeterRadioBridge rozpoznaje i oznacza — nie pomyli ich z licznikiem.
>
> Jeśli Twojego licznika brakuje, patrz sekcja 9.

---

## 12. Słowniczek

- **wM-Bus** — radiowy standard liczników mediów (woda, ciepło, gaz) na 868 MHz.
- **T1 / C1** — warianty trybu nadawania liczników; oba na 868.95 MHz, łapane
  jednocześnie. T1 to najczęstszy tryb wodomierzy, C1 m.in. podzielniki Qundis.
- **id (adres nadawcy)** — numer identyfikujący nadawcę w telegramie. Zwykle
  równy numerowi na liczniku; gdy nadaje osobny moduł radiowy, to numer modułu,
  a numer z tarczy bywa w środku telegramu (patrz „↳ licznik” / `tplid`).
- **AES-128** — szyfrowanie transmisji; klucz to 32 znaki szesnastkowe.
- **Sterownik (driver)** — sposób interpretacji danych konkretnego producenta.
- **RSSI** — siła odbieranego sygnału w dBm (bliżej 0 = mocniejszy).
- **MQTT** — protokół do przesyłania danych m.in. do Home Assistanta.
- **OTA** — aktualizacja oprogramowania przez sieć, uruchamiana z panelu.

---

*Wersję oprogramowania i czas pracy sprawdzisz w **Ustawienia → System**. Przy
problemach technicznych pomocne są liczniki diagnostyczne — w tej samej sekcji
oraz pod adresem `http://meterradiobridge.local/api/status` (pole `diag`).*
