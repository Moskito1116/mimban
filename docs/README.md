# Clip Snapper

`ClipSnapper.exe` (wersja 0.3.2-beta) – szybkie cięcie wideo, split-screen 2–3 wideo, napisy, eksport klipów,
a od 0.3.0 także narzędzia do dłuższych prac: transkrypt pliku, multicam po dźwięku, rytm muzyki, opis ujęć.

## Zasady

- Pliki dodajesz przeciągnięciem na okno (pliki lub folder, bez podfolderów) albo przyciskami.
- Oryginały nigdy nie są zmieniane ani nadpisywane. Wyniki trafiają do podfolderu obok oryginałów
  albo do wybranego folderu.
- Każdy plik powstaje najpierw jako `.part`, jest sprawdzany i dopiero wtedy dostaje właściwą nazwę –
  przerwana konwersja nie zostawia uszkodzonych plików.
- „Preset” to rozwijana lista gotowych zestawów ustawień; „Brak (własne ustawienia)” niczego nie zmienia.
  Gdy ręcznie ustawisz to samo co w presecie, lista pokaże jego nazwę.
- Program potrzebuje `bin\ffmpeg.exe` obok siebie. Gdy go nie ma, proponuje pobranie (ok. 114 MB) i instaluje go sam.
- „Opcje” (u góry okna) otwierają okno ustawień: po lewej lista kategorii, po prawej zawartość wybranej
  kategorii. Kategorię wybiera kliknięcie albo strzałki góra/dół (`Home`/`End` – pierwsza/ostatnia).
  Okno zamyka krzyżyk w prawym górnym rogu, `Esc` albo kliknięcie obok okna. Kategorie to między innymi
  „Ogólne”, „Logi”, „Wygląd” (skórka, rozmiary paneli, kolory klipów, pasek narzędzi osi czasu), „Podgląd”, „Eksport”,
  „Dostępność” (skala interfejsu, wielkość tekstu, widzenie kolorów), „Skróty”, „Rozpoznawanie mowy”, „Cache” i „Aktualizacje”.
  W kategorii wiersze: opis po lewej, przycisk, lista lub przełącznik po prawej. Wynik akcji
  (np. ile plików usunięto) pokazuje się pod nagłówkiem.
- „Opcje” → „Ogólne” → „Język programu”: lista z flagami (Polski / English). Zmiana działa od razu
  (plik `%LOCALAPPDATA%\Mimban\settings.json`). Dopóki nikt nie wybrał języka, program przyjmuje język systemu:
  polski w polskim Windows, angielski w każdym innym (od 0.3.0-beta; wybór z listy ma pierwszeństwo i jest zapisywany).
- „Opcje” → „Logi”: ile miejsca zajmują logi, folder z przyciskiem „Pokaż folder”
  i „Wyczyść logi” (zostaje log bieżącej sesji).
  „Czyść logi przy zamykaniu” zostawia 3 ostatnie sesje i każdą, w której był błąd, ostrzeżenie
  albo awaria – to te logi pomagają znaleźć przyczynę problemu.

## Clip Snapper

Mały montaż do szybkiego cięcia: wrzucasz wideo, wybierasz fragmenty, tniesz na osi czasu i eksportujesz.

**Edycja**

1. Dodaj wideo, dźwięk albo obrazy (JPG, PNG, WebP, BMP, TIFF, GIF) (przeciągnij na okno albo „Dodaj pliki” w zakładce „Pliki robocze”). Po kilku sekundach oś czasu
   ma miniatury i falę dźwięku. W tle powstaje kopia do podglądu (540p albo 360p, 30 kl./s, postęp widać przy
   pliku: „Podgląd …%”; powstaje równocześnie z miniaturami) i dźwięk do podglądu. Pliki MP4 i MOV (H.264,
   HEVC, AV1 – np. nagrania NVIDIA i Xbox Game Bar) podgląd sekwencji odtwarza od razu z oryginału; inne
   pliki też od razu – prosto z filmu (program dekoduje oryginał w miejscu kursora), a gdy kopia jest gotowa,
   z kopii. Podgląd „Źródło” pokazuje i odtwarza każdy plik od razu.
   Plik MP4 z uszkodzoną strukturą (na przykład z danymi dopisanymi za końcem filmu) też jest odtwarzany
   z oryginału, o ile ma cały spis klatek. Plik, którego okno nie potrafi odczytać samo, dostaje kopię podglądu
   od razu po dodaniu; dźwięk, miniatury i fala są gotowe wcześniej niż obraz, bo kopia długiego filmu powstaje
   kilka minut (dwugodzinny film 1080p: około 4 minut na karcie graficznej).
2. Kliknij plik, żeby zobaczyć go w podglądzie „Źródło”. Zaznacz fragment uchwytami na pasku albo
   klawiszami `I` / `O` – albo zostaw cały.
3. Przeciągnij plik (z listy lub z podglądu źródła) na oś czasu albo prosto na podgląd sekwencji.
   „Dodaj” / `Enter` wstawia go na koniec.
4. Na osi czasu: przesuwaj klipy, skracaj je za krawędzie, tnij (`S` w miejscu kursora albo nożyczki
   i kliknięcie), usuwaj (`Delete`; z `Shift` reszta się dosuwa), kopiuj (`Ctrl+C/X/V`), duplikuj
   (`Alt` + przeciągnięcie). Jest cofanie (`Ctrl+Z`) i „Historia” na górnym pasku: lista kroków, kliknięcie
   wraca do wybranego. Przeciągnięcie po pustym miejscu ścieżek zaznacza klipy ramką.
   **Usuwanie cięcia:** gdy obie części przeciętego klipu są nadal dokładnie obok siebie (niczego nie
   przesunięto ani nie skrócono), na górnej krawędzi ścieżki w miejscu cięcia widać mały znacznik.
   Kliknij go (albo zaznacz klawiszem `Enter`) i naciśnij `Delete` – cięcie znika, a klip znowu jest
   w całości; połączony obraz i dźwięk scalają się razem. Gdy części różniły się głośnością albo
   ułożeniem obrazu, całość dostaje ustawienia lewej części. Po przesunięciu albo skróceniu części
   znacznik znika – takiego cięcia nie da się już cofnąć inaczej niż przez `Ctrl+Z`.
5. Obraz i dźwięk klipu są połączone. `Ctrl+L` je rozłącza (i łączy z powrotem). Głośność klipu: 0–200%.

**Split – 2 lub 3 wideo w jednym kadrze**

- Właściwości → „Podział kadru”: 2 lub 3 kolumny (obok siebie) albo 2 lub 3 wiersze (jeden nad drugim).
- W podglądzie pojawiają się puste boksy. Przeciągnij wideo na boks – ten, w który trafisz, podświetla się.
  Upuszczenie nowego wideo na zajęty boks podmienia klip, który jest tam w miejscu kursora.
- Każdy boks ma własną ścieżkę wideo i audio (V1/A1, V2/A2, V3/A3; podział tworzy brakujące), więc
  każdy klip tnie się, skraca i ma dźwięk oraz głośność osobno.
- Klipów nie przenosi się między ścieżkami przeciąganiem w pionie – upuść plik na docelową ścieżkę lub boks.
- Podgląd zawsze pokazuje to, co jest pod kursorem – także w trakcie przesuwania i skracania klipów.

**Ścieżki**

- Ścieżki wideo (V) i audio (A) są liczone osobno – najwyżej 4 wideo i 4 audio. Układ:
  ścieżki wideo rosną w górę (najwyższa na górze, V1 tuż nad A1), audio w dół (A1, pod nią A2…).
  Wyższa ścieżka wideo jest też wyżej w obrazie – jej klipy leżą nad klipami ścieżek pod nią.
- „+” w rogu nagłówków otwiera menu: **Wideo + audio** (nowa para), **Tylko wideo** albo **Tylko audio**.
  Przy każdej pozycji widać, jakie ścieżki powstaną (np. „V2 + A2”). „×” w nagłówku usuwa dowolną
  ścieżkę (ścieżki o wyższych numerach zsuwają się o jeden); jeśli leżą na niej klipy, program najpierw pyta.
- Całą ścieżkę (klipy i jej ustawienia: ukrycie, wyciszenie, solo, głośność, zwinięcie) przenosi się,
  przeciągając jej nagłówek w górę albo w dół – podświetla się ścieżka, na której miejsce trafi, a te
  pomiędzy przesuwają się o jedną. To samo krok po kroku: „Przesuń wyżej” / „Przesuń niżej” w menu ścieżki
  (przy szerokich nagłówkach strzałki w nagłówku). „Zaznacz klipy ścieżki” w tym menu zaznacza wszystkie
  jej klipy – przeciągnięcie jednego przesuwa w czasie całą zawartość ścieżki.
- Przeciągając plik na oś czasu, upuszczasz go na wybrany wiersz. Obraz trafia na ścieżkę V, a dźwięk
  na ścieżkę A o tym samym numerze – o ile taka istnieje. Ścieżka bez pary (np. A3, gdy nie ma V3)
  przyjmuje więc tylko swoją część pliku: upuszczony na nią plik daje sam dźwięk (muzyka, lektor),
  a na samotną ścieżkę wideo – sam obraz. Podczas przeciągania zaznaczają się dokładnie te wiersze,
  na które trafi klip.
- Pasek „Upuść tutaj, żeby utworzyć ścieżki…” u góry osi tworzy nową ścieżkę wideo i (gdy plik ma
  dźwięk) nową ścieżkę audio, połączone ze sobą.
- Ścieżki ponad liczbę boksów (bez podziału: V2 i dalsze) są warstwami na cały kadr, rysowanymi nad
  niższymi – klip można zmniejszyć uchwytami (obraz w obrazie).
- Nagłówek ścieżki: oko ukrywa obraz, `M` wycisza dźwięk, `S` to solo (słychać tylko ścieżki z `S`).
  Pod `M` i `S` jest suwak głośności ścieżki (0–200%, dwuklik przywraca 100%); mnoży się z głośnością
  klipu ustawianą we Właściwościach i działa także w eksporcie. Suwak przeciągany myszą zatrzymuje się
  na 100% w zakresie od 93% do 107%; klawisze strzałek zmieniają głośność co 1%.
- Dźwięk wielokanałowy (na przykład 5.1) jest sprowadzany do stereo tak samo w podglądzie i w eksporcie,
  więc głośność podglądu odpowiada wyeksportowanemu filmowi i odtwarzaczom.
- Klip można przenieść na inną ścieżkę: przeciągnij go w górę albo w dół (obraz między ścieżkami V, dźwięk
  między A) albo zaznacz i naciśnij `Alt`+`↑` / `Alt`+`↓` (w górę i w dół tak, jak widać na ekranie:
  `Alt`+`↑` na V1 daje V2). Połączony dźwięk zostaje na swojej ścieżce.
- Znaczniki: `Z` albo przycisk z zakładką dodaje lub usuwa znacznik w miejscu kursora; `,` i `.` skaczą
  do poprzedniego i następnego. Kursor i klipy przyciągają się do znaczników. Znaczniki zapisują się
  z projektem.
- Właściwości klipu z dźwiękiem (albo menu klipu): „Wyrównaj głośność” mierzy zaznaczone klipy i ustawia im
  głośność około −14 LUFS (najwyżej 400%). Pojedyncze głośniejsze momenty, które przekroczyłyby
  pełną skalę, przycisza na chwilę ogranicznik – w podglądzie i w eksporcie tak samo. Żeby wyrównać całą sekwencję,
  zaznacz wszystko (`Ctrl`+`A`). Gdy odtwarzany klip jest bardzo cichy (poniżej około −20 LUFS), raz na plik pojawia się podpowiedź „Ten klip jest cichy” z przyciskiem „Wyrównaj”.
- Właściwości klipu z obrazem, „Ułożenie obrazu”: Pozycja (poziomo i pionowo), Skala, Szerokość (po
  wyłączeniu „Proporcje”), Obrót (dowolny kąt, wokół środka obrazu) i Kadrowanie. Wartości to same liczby:
  przeciąga się je w lewo lub w prawo (`Shift` – dziesięć razy szybciej, `Ctrl` – dziesięć razy dokładniej),
  klika i wpisuje albo zmienia strzałkami. Przyciski −90° / +90° obracają o ćwierć obrotu.
  Od 0.3.1-beta romb przy „Obrocie” i przy „Szerokości” stawia klatkę kluczową, tak jak przy pozycji i skali.
- „Czas na osi” (zakładka „Klip”): „Miejsce na osi” to czas, w którym klip zaczyna się na osi czasu – w sekundach od
  początku sekwencji, do wpisania; obok ten sam czas jako minuty, sekundy i klatki (do 0.3.0-beta pole nazywało się
  „Początek s”). „Utnij”: „Do kursora” i „Od kursora” (z ikonami od 0.3.1-beta).
- Kadrowanie na podglądzie: „Kadruj” włącza ramkę z siatką trójpodziału – przeciągnij krawędź albo róg,
  żeby obciąć obraz, albo środek, żeby przesunąć wycięcie po obrazie; obcięta część jest przyciemniona.
  `Enter`, `Esc` albo „Gotowe” kończy. Te same wartości widać w wierszu „Obcięte %” (L, G, P, D).
  Podgląd, eksport i zapis klatki dają ten sam wynik.
- Zmiana kadru sekwencji tylko docina obraz: klipy zachowują wielkość w pikselach i odległość od środka.
  Opcja „Dopasuj obraz przy zmianie kadru” pod listą „Kadr” dopasowuje zamiast tego obrazy ułożone
  automatycznie.
- Pliki robocze można układać w foldery: przycisk z folderem obok „Dodaj pliki” tworzy folder, plik przeciąga
  się na folder (albo wybiera folder z listy przy pliku), a wyjmuje, upuszczając na pole „Upuść tutaj,
  żeby wyjąć z folderu”. Foldery to tylko porządek na liście i zapisują się z projektem.
- Panel „Właściwości” ma dwie zakładki: „Sekwencja” i „Klip”. Zaznaczenie klipu samo przełącza na „Klip”,
  a odznaczenie – z powrotem na „Sekwencja”.
- Kolory klipów: kolor klipu ustawia się w menu klipu (prawy przycisk → „Kolor klipu”: 16 kolorów albo „Domyślny”).
  Klipy wideo i audio mają kolory osobno – kolor wybrany na klipie wideo nie zmienia połączonego z nim dźwięku.
  Kolory domyślne klipów wideo i audio ustawia się w „Opcjach” → „Wygląd” → „Domyślne kolory klipów”. Tam też wybiera
  się paletę: „Stonowana” (domyślna) uspokaja oś czasu, „Kontrastowa” ułatwia odróżnianie klipów. Obie mają te same
  16 kolorów w innych odcieniach, więc wybór zrobiony na klipach zostaje.
- Menu klipu: prawy przycisk myszy na klipie na osi czasu (albo `Shift`+`F10` na zaznaczonym klipie).
  Polecenia: Wytnij, Kopiuj, Wklej, Połącz obraz z dźwiękiem / Rozłącz obraz i dźwięk, Wyrównaj głośność,
  Kanały audio (rozwijana lista: Oba kanały, Lewy kanał w obu głośnikach, Prawy kanał w obu głośnikach, Tylko lewy głośnik, Tylko prawy głośnik),
  Kolor klipu (rozwijana lista 16 kolorów i „Domyślny”), Usuń, Usuń i dosuń resztę.
  Działa na całym zaznaczeniu; klip, który nie był zaznaczony, zostaje zaznaczony jako jedyny. Kolor zmienia się
  tylko klipom tego rodzaju (wideo albo audio), na którym otwarto menu.
- Kanały audio: gdy dźwięk jest nagrany tylko z jednej strony (np. mikrofon w jednym kanale), „Lewy kanał na oba”
  albo „Prawy kanał na oba” kopiuje ten kanał na obie strony – w podglądzie i w eksporcie (także WAV i MP3).
  Ustawia się w menu klipu albo we „Właściwościach” klipu (pole „Kanały” pod głośnością); prawy przycisk na klipie
  wideo zmienia połączony z nim dźwięk. Klip z takim ustawieniem ma na osi czasu znaczek „L” albo „P”.
- „Nadpisywanie” (przycisk obok przyciągania, klawisz `B`): gdy włączone, przeciągnięty klip ucina to, na co nachodzi.
  Od 0.3.1-beta tak samo działa plik upuszczony z listy na zajęte miejsce osi czasu: ląduje tam, gdzie został upuszczony,
  i ucina klipy pod sobą na ścieżkach, na które trafia (komunikat podaje, ile klipów ucięto; `Ctrl`+`Z` cofa). Bez
  „Nadpisywania” taki plik trafia na koniec ścieżki z komunikatem „Brak miejsca – klip dodany na końcu.” Dalej –
  klip przykryty w całości znika, częściowo przykryty zostaje przycięty, przykryty w środku dzieli się na dwa
  Klipy, które zostaną ucięte, są przygaszone w trakcie przeciągania. Gdy wyłączone
  (domyślnie), klip nie wejdzie na inny – po puszczeniu trafia w najbliższe wolne miejsce. `Ctrl`+`Z` cofa.
- **Lista czcionek** (napisy i ramki tekstowe): przycisk „Czcionka” otwiera listę wszystkich
  rodzin zainstalowanych w systemie; przy każdej słowo „Przykład” napisane tą czcionką. Strzałka przy nazwie
  (albo `→`) rozwija rodzinę do jej stylów (Thin, Light, Regular, Medium, SemiBold, Bold, Black, z kursywami –
  tyle, ile ma rodzina), każdy też z próbką. Pole szukania (pisanie od razu po otwarciu), `↑` `↓` i `Enter`
  wybierają, `Esc` zamyka. Gwiazdka (albo `Ctrl`+`Enter`) dodaje rodzinę do ulubionych, gwiazdka obok pola
  szukania pokazuje tylko ulubione (zapamiętane w ustawieniach). Wybranie rodziny zostawia najbliższy styl
  (Light zostaje Light), a pole „Styl” zmienia sam styl.
- **Przełączniki tekstu**: pogrubienie i kursywa (dodatkowe, na każdym stylu – także takim, który ich nie ma),
  wersaliki, kapitaliki, indeks górny, indeks dolny, podkreślenie; „Odstęp liter” w tysięcznych częściach
  rozmiaru (jak w programach graficznych), „Kerning” automatyczny albo wyłączony, „Interlinia %”.
  Podgląd, eksport i zapis klatki pokazują je tak samo.
- Ramki tekstowe: przycisk „T” na pasku osi czasu albo `Ctrl`+`T` dodaje w miejscu kursora ramkę z tekstem (3 s)
  na najniższej wolnej ścieżce V2 lub wyższej (gdy żadna nie jest wolna, powstaje nowa ścieżka). Ramka jest klipem
  wideo: przesuwa się, skraca, tnie i kopiuje jak inne klipy i leży nad ścieżkami pod nią (V2 nad V1). Tekst
  wpisujesz wprost na podglądzie: po dodaniu ramki od razu się pisze, później wystarczy dwuklik na ramce
  (`Esc` albo kliknięcie obok kończy; to samo pole jest też w zakładce „Klip”). Wygląd w zakładce „Klip”:
  czcionka i styl (lista czcionek opisana niżej), rozmiar (% wysokości kadru), przełączniki tekstu, odstęp liter,
  kerning, kolor, wyrównanie, interlinia, obrys (grubość i kolor), tło pod tekstem (krycie i kolor), cień. Uchwyty ramki na podglądzie zmieniają jej kształt – tekst zawija się do
  szerokości ramki („Dopasuj do tekstu” wraca do ramki tak dużej jak tekst); z `Shift` uchwyty skalują całość.
  Pozycja, skala i obrót także w „Ułożeniu obrazu”. Eksport i zapis klatki pokazują tekst tak samo jak podgląd.
  Projekt otwarty na komputerze bez danej czcionki pokaże ją jako brakującą i użyje zastępczej.
- Napisy: przycisk z ikoną napisów na pasku osi czasu, `Shift`+`T` albo dwuklik na ścieżce napisów dodaje napis
  w miejscu kursora (2 s albo do następnego napisu). Ścieżki napisów N1–N6 leżą nad wideo (dodaje się je też
  w menu „+” nad nagłówkami ścieżek); napis przesuwa się, skraca, tnie (`S`), kopiuje i usuwa jak każdy klip.
  Zakładka „Napisy” we Właściwościach (otwiera się po zaznaczeniu napisu albo kliknięciu nazwy ścieżki): u góry
  lista „Ścieżka” wybiera ścieżkę napisów (jej ostatnia pozycja dodaje nową), niżej
  lista napisów z polem tekstu i czasami do wpisania (np. `1:02.50`), podświetlony napis pod kursorem,
  ostrzeżenia (ponad 20 znaków na sekundę, więcej niż 2 wiersze, krócej niż 0,8 s), podział w miejscu kursora,
  łączenie z następnym, usuwanie, `Ctrl`+`Enter` – następny napis (na końcu nowy), szukaj i zamień,
  przesunięcie wszystkich napisów ścieżki o podaną liczbę sekund, „Wczytaj napisy z pliku” (na nową ścieżkę
  albo w miejsce obecnych; kodowanie UTF-8, UTF-16 albo Windows-1250) i zapis ścieżki jako .srt.
  „Wczytaj napisy z pliku” przyjmuje pliki .srt i .vtt oraz pliki tekstowe .txt i .sub w formatach MicroDVD
  (`{klatka}{klatka}tekst`), MPL2 (`[czas][czas]tekst`, w dziesiątych częściach sekundy) i TMPlayer
  (`0:00:12:tekst`), a także plik .txt z zapisem SRT. Znak `|` oznacza nowy wiersz, znaczniki stylu są pomijane.
  Czasy zapisane numerami klatek program przelicza według liczby klatek na sekundę podanej w pierwszym wierszu
  pliku, a gdy jej nie ma – według filmu na osi czasu, i podaje tę liczbę w komunikacie. Napis bez czasu końca
  trwa tyle, ile potrzeba na przeczytanie (1,2–6 s), najdłużej do następnego. Plik bez czasów jest odrzucany.
  Wygląd ustawia się dla całej ścieżki: czcionka i styl, rozmiar, kolor, tło (obrys, cień, pole
  z kryciem, bez tła), położenie, odstęp od krawędzi, wyrównanie, szerokość, przełączniki tekstu, odstęp liter,
  kerning, interlinia, „Słowa”: cały
  napis naraz, „Podświetlenie słowa” (słowo, które właśnie pada, ma „Kolor słowa”) albo „Słowo po słowie”
  (słowa pojawiają się w chwili, gdy padają; miejsce reszty jest zostawione, tekst nie skacze). Czasy słów
  pochodzą z rozpoznawania mowy; po poprawieniu tekstu słowa, które zostały, trzymają swój czas, a nowe
  lub zmienione dostają czas między sąsiadami. W napisach wpisanych ręcznie albo wczytanych z pliku słowa
  rozkładają się równo w czasie napisu. W eksporcie wszystkie napisy wtopione w obraz rysuje biblioteka libass
  z ffmpeg, tym samym stylem czcionki co podgląd (bez libass – prostszy filtr, bez przełączników i stylu słów);
  w pliku .srt są zwykłe napisy. Podgląd pokazuje
  napisy tak, jak trafią do pliku (te same podziały wierszy). Oko przy nazwie ścieżki ukrywa jej napisy
  w podglądzie i w eksporcie. W eksporcie pole „Napisy”: wtopione w obraz, osobny plik .srt (obok filmu;
  druga i trzecia ścieżka jako `nazwa.N2.srt`), oba albo bez napisów. Zapis klatki zawiera napisy.
- Rozpoznawanie mowy: „Rozpoznaj mowę” w zakładce „Napisy” zamienia dialog z sekwencji na napisy. Działa na
  komputerze, bez wysyłania nagrań. Przy pierwszym użyciu program pokazuje listę plików do pobrania z rozmiarami
  i polami wyboru: silnik rozpoznawania mowy (wymagany), „Model szybki” (`large-v3-turbo`, około 0,55 GB), „Model
  dokładniejszy” (`large-v3`, około 1,1 GB), „Rozpoznawanie mówców”, a na komputerze z kartą NVIDIA także „Obsługa
  karty graficznej NVIDIA” (około 0,65 GB). Pod listą jest suma do pobrania; „Pobierz zaznaczone” pobiera wszystko
  naraz do folderu `speech\` obok programów. Oba modele można mieć pobrane równocześnie i przełączać je w oknie
  bez pobierania. Pobieranie można anulować
  i dokończyć później – zaczyna od miejsca, w którym stanęło. Potem: wybór języka nagrania („Wykryj
  automatycznie” albo konkretny – pewniejsze przy krótkich nagraniach), przełącznik „W nagraniu występuje drugi język”
  (po zaznaczeniu pojawia się lista „Drugi język”; mowa w tym języku zostaje w oryginale, a rozpoznawanie trwa około
  dwa razy dłużej), model („Szybki” albo „Dokładniejszy”), pasek postępu z krokiem i czasem do końca, „Anuluj”. Rozpoznawany
  jest dźwięk całej sekwencji tak, jak go słychać (wyciszone ścieżki są pomijane). Napisy trafiają na ścieżkę
  napisów; jeśli są już na niej napisy, program pyta: nowa ścieżka czy zastąpienie. Całość cofa jedno `Ctrl`+`Z`.
  Gdy karta graficzna nie da się użyć, rozpoznawanie przechodzi samo na procesor (wolniej) i mówi o tym.
  Tekst warto przejrzeć: nazwy własne bywają błędne, a przy muzyce lub ciszy zdarzają się zmyślone słowa.
  Napisy są dopasowane do słów: każde słowo ma swój czas, napis zaczyna się tuż przed pierwszym słowem, kończy
  chwilę po ostatnim i dzieli się na pauzach – także przy głośnym tle (silnik, muzyka), które nie ma przerw.
  „Opcje” → „Rozpoznawanie mowy”: zajęte miejsce, folder, ta sama lista plików (pobrane są oznaczone „pobrany”,
  brakujące mają rozmiar i pole wyboru), „Pobierz zaznaczone” / „Usuń pliki”.
  Opcja „Rozpoznaj mówców po głosie” w tym samym oknie oznacza, kto mówi: kolorem napisu, osobnymi ścieżkami albo
  imieniem przed tekstem. Głosy podobne do siebie albo nakładające się rozmowy mogą zostać pomylone – wynik warto
  sprawdzić. Rozpoznane napisy są dopasowane do chwil, w których słychać mowę.
- Odtwarzanie: `Spacja` na końcu sekwencji zaczyna od początku. Przycisk pętli na pasku osi czasu (`L`)
  włącza odtwarzanie w kółko.
- Znaczniki usuwa się wszystkie naraz przyciskiem „Usuń wszystkie” we Właściwościach sekwencji albo
  `Shift`+`Z` (da się cofnąć).
- Przycisk z aparatem obok przycisków klatek zapisuje bieżącą klatkę jako JPG – z oryginalnych plików,
  w pełnym rozmiarze kadru (w podglądzie „Źródło”: w rozmiarze pliku). Plik trafia do folderu ustawionego
  na stronie „Eksport”, nazwa to nazwa sekwencji albo pliku z czasem klatki.
  Działa w podglądzie i w eksporcie.

**Kadrowanie klipu (free transform)**

- Kliknij klip na osi czasu albo w podglądzie: pojawia się ramka z 8 uchwytami. Środek przesuwa obraz,
  uchwyty skalują – domyślnie z zachowaniem proporcji, z `Shift` bez.
- Przyciski z ikonami: Wypełnij (strzałki na zewnątrz), Zmieść (strzałki do środka), Wyśrodkuj (celownik)
  – nazwa pojawia się po najechaniu; do tego pola Skala / Poziomo / Pionowo we Właściwościach;
  „Resetuj” przywraca domyślne ułożenie i skalę klipu.
- Kliknięcie obok obrazu w podglądzie (poza kadrem) odznacza klip.
- Kadr sekwencji: gotowe rozmiary (1920×1080, 1080×1920, 1080×1080, 1080×1350, 1280×720, 2560×1440,
  3840×2160) albo własny.
- Klatki/s sekwencji (we „Właściwościach” sekwencji, pod „Kadrem”): „Jak w plikach” (najwięcej z plików wideo
  sekwencji, do 60) albo 23,976 / 24 / 25 / 29,97 / 30 / 48 / 50 / 59,94 / 60. Dotyczy podglądu, cięć na granicy
  klatek i eksportu; ustawienie „Klatki/s” na stronie eksportu może je tylko zmniejszyć.

**Podgląd**

- Powiększenie: lista „Dopasuj / 10%…800%” albo `Alt` + kółko myszy (do 1600%); środkowy przycisk
  myszy przesuwa obraz.
- Jakość: „Pełna” (oryginał – pełny rozmiar i liczba klatek; plik, którego okno nie umie odtworzyć, dostaje
  osobną kopię do 1080p i 60 kl./s, robioną w tle przy pierwszym wyborze „Pełnej” – do tego czasu obraz jest
  w „1/2”, a obok listy stoi informacja „Na razie 1/2, kopia pełna N%”), „1/2” i „1/4” (plik, który karta graficzna dekoduje i odtwarza płynnie, gra z oryginału; kopia podglądu 540 linii – przy „1/4” jej mniejsza wersja – powstaje, gdy oryginał nie nadąża, gdy karta pliku nie dekoduje albo do przewijania filmu z rzadkimi klatkami kluczowymi). Dotyczy tylko
  podglądu, nie eksportu. Kopia pełna powstaje tylko przy wybranej jakości „Pełna”: po zmianie jakości na inną
  albo po usunięciu pliku z projektu jej przygotowanie jest zatrzymywane. Powstaje w tle, jedna naraz, z niskim
  priorytetem i nie wstrzymuje kopii podglądu innych plików.
- „Pełna” na komputerze bez kodowania na karcie graficznej (karta inna niż NVIDIA albo sterownik za stary dla
  kodowania): kopia pełna nie powstaje, bo na samym procesorze trwałaby dziesiątki minut. Plik, którego okno nie
  odtwarza samo, gra wtedy z kopii podglądu, a gdy film stoi, po chwili (zwykle 0,3–1,5 s) widać klatkę odczytaną
  wprost z filmu w pełnej rozdzielczości, z kolorami klipu; odtwarzanie w 1/2, pauza w pełnej
  jakości. Obok listy jakości stoi wtedy „Odtwarzanie 1/2, w pauzie pełna”. Gotowa kopia pełna z wcześniejszej
  sesji jest używana.
- **MKV bez kopii (od 0.3.0-beta).** Plik MKV z obrazem H.264, HEVC albo AV1 gra od razu z oryginału, tak jak MP4:
  program raz czyta plik, żeby znaleźć jego klatki (spis trafia do cache, plik `…_vidx.gob`; kolejne otwarcie jest
  natychmiastowe), a okno dekoduje je na karcie graficznej. Kopia podglądu nie powstaje i nie zajmuje dysku.
  Warunek: karta dekoduje kodek pliku. Okno mówi to programowi przy starcie; gdy karta kodeka nie dekoduje
  (np. HEVC na starszej karcie), plik dostaje kopię jak dotąd. To samo dotyczy HEVC i AV1 w MP4: gdy okno
  dekoduje je na karcie, kopia nie jest już robiona w tle „na wszelki wypadek”. Kopia powstaje nadal, gdy
  oryginał nie nadąża albo ma klatki kluczowe co kilka sekund (przewijanie). Pliki MKV zapisane nietypowo
  (skompresowana ścieżka, klatki sklejone w paczki, kodek inny niż trzy wymienione) dostają kopię.
- Kopia podglądu długiego pliku, którego okno nie odtwarza samo (na przykład AVI albo HEVC bez dekodowania na karcie, od 45 sekund), powstaje
  w kawałkach po około 2 sekundy (pliki `…_e5t00000.mp4`, `…_e5t00001.mp4`…). Pierwszy jest początek filmu, potem kawałek spod kursora i kolejne za nim; po
  przejściu w inne miejsce filmu jego kawałek powstaje jako następny. Gdy powstają kopie kilku plików, pierwszeństwo
  ma plik widoczny w podglądzie, potem pierwszy kawałek każdego nowego pliku, a na końcu reszta: kopia innego pliku
  ustępuje po kawałku, który właśnie robi, i wraca do pracy później. Każdy gotowy kawałek można od razu oglądać
  i odtwarzać, w każdej jakości podglądu. Gdy wszystkie kawałki są gotowe, program składa je w jeden plik kopii
  (bez ponownego kodowania) i dodaje dźwięk; kawałki są wtedy usuwane. Dźwięk kopii program koduje w tle, gdy tylko
  jest gotowy dźwięk podglądu – równolegle z kawałkami – więc samo składanie to kopiowanie (od 0.2.1-beta). Krótsze pliki dostają kopię w jednym kawałku.
- Do dekodowania przy kopiach podglądu i przy obrazie prosto z filmu program używa karty graficznej, gdy ta jest
  wyraźnie szybsza od procesora; sprawdza to sam, raz dla każdego rodzaju pliku, i zapisuje wynik w logu. Pojedyncza
  klatka (pauza, przesuwany kursor) jest zawsze dekodowana procesorem – uruchomienie dekodera karty trwa dłużej.
- **Obraz prosto z filmu.** Miejsce filmu, którego kopia jeszcze nie powstała (albo plik, dla którego kopia się nie
  udała), jest pokazywane i odtwarzane prosto z filmu: ffmpeg programu dekoduje oryginał od miejsca kursora i podaje
  klatki do podglądu na bieżąco, bez kodowania i bez plików na dysku. Działa od razu po dodaniu pliku, w każdym
  miejscu i w każdej jakości („1/2” – 540 linii, „1/4” – 270, „Pełna” – 720 przy odtwarzaniu i pełny rozmiar
  w pauzie), w podglądzie sekwencji i w „Źródle” (tam z dźwiękiem podglądu; zakres zaznacza się jak zwykle).
  Kopia powstaje dalej w tle i przejmuje obraz w tym samym miejscu, gdy jest gotowa. Gdy kursor stoi, program ma
  już przygotowane kolejne klatki tego miejsca, więc „Odtwórz”, wznowienie po pauzie i następna klatka działają bez
  czekania. Przesuwany kursor pokazuje po drodze najbliższą wcześniejszą klatkę kluczową (przychodzi szybciej),
  a po zatrzymaniu – dokładną klatkę. Pierwszy obraz po przejściu w nowe miejsce przychodzi zwykle po ułamku
  sekundy; w filmie z klatką kluczową co kilka sekund – do około sekundy na wolniejszym komputerze. Dekodowanie idzie
  na karcie graficznej, gdy pomiar (niżej) pokazał, że jest szybsza. Na cięciu do innego miejsca tego samego filmu
  obraz następnego klipu jest czytany przed cięciem. Kopie podglądu i pełne powstają z niższym priorytetem niż ten
  obraz, więc nie spowalniają odtwarzania. Zatrzymany obraz nad podglądem z „Przygotowuję płynny podgląd… N%” zostaje
  tylko na wypadek, gdy dekodowanie prosto z filmu trzy razy się nie uda (wtedy przez pół minuty).
- Kolejność przygotowania pliku: odczyt (od razu, także gdy inny plik jest w trakcie), miniatury i dźwięk podglądu,
  z niego wykres dźwięku; kopie podglądu i kopie pełne powstają po kolei, nie obok siebie.
- **Silnik podglądu (v6).** Podgląd sekwencji nie odtwarza już plików w kilku odtwarzaczach okna naraz.
  Program sam dekoduje klatki (na karcie graficznej, jeśli się da) i rysuje każdą ścieżkę w jej miejscu kadru;
  dźwięk wszystkich ścieżek idzie jednym zegarem, a obraz jest rysowany dla czasu tego zegara – obraz i dźwięk
  nie rozjeżdżają się, kilka ścieżek gra naraz, a przełączenie sekwencji czy skok kursora nie otwiera plików
  od nowa. Po zatrzymaniu widać dokładnie tę klatkę, na której stoi kursor. Gdy komputer nie nadąża (bardzo
  wiele ścieżek w „Pełnej”), obraz przechodzi do najbliższej klatki kluczowej zamiast stawać. Dźwięk każdej
  ścieżki składa osobny odtwarzacz w wątku dźwięku – kawałki łączą się co do próbki.
- Głośność aplikacji u góry okna: 0–100% i przycisk wyciszenia (`M`). Nie wpływa na eksport. Domyślnie 100% – dźwięk
  filmu ma wtedy ten sam poziom co w pliku (do 0.1.10 domyślnie było 80%). Kliknięcie w pasek suwaka ustawia głośność
  w tym miejscu. Cichy film podgłaśnia się przyciskiem „Wyrównaj głośność” (wyżej), nie tym suwakiem.
- Dźwięk przy przewijaniu: przy przeciąganiu kursora i przechodzeniu o klatkę słychać krótki fragment (80 ms)
  z miejsca kursora. Wyłącza się w „Opcjach” → „Podgląd” → „Dźwięk przy przewijaniu”.
- Gdy podgląd nie nadąża (przez 10 s odtwarzania ponad jedna trzecia klatek spóźniona; pauzy i pierwsze 2 s po
  starcie albo po przejściu w inne miejsce się nie liczą), program proponuje komunikatem
  niższą jakość; zmienia ją dopiero przycisk w komunikacie. Plik, którego karta graficzna nie dekoduje, dostaje
  kopię podglądu od razu po dodaniu.
- **Cięcia w trakcie odtwarzania.** Obraz klipu, który zaczyna się w ciągu najbliższej sekundy, jest dekodowany
  z wyprzedzeniem, więc na cięciu pojawia się bez przestoju – także wtedy, gdy kolejne klipy pochodzą z różnych
  miejsc tego samego pliku (na przykład po „Usuń ciszę…”). Klipy z różnych miejsc jednego pliku korzystają na
  zmianę z dwóch dekoderów, a przy klipach krótszych niż sekunda – z trzech. Zwykłe cięcie (`S`), po którym
  druga część zaczyna się tam, gdzie skończyła pierwsza, zostaje przy jednym dekoderze. W pliku z klatką
  kluczową co kilka sekund (filmy, nagrania ekranu) przygotowanie obrazu trwa dłużej i przy bardzo krótkich
  klipach obraz może się spóźnić o ułamek sekundy; log podaje wtedy liczbę takich cięć.
- **Start po przejściu w inne miejsce filmu.** W pliku z klatką kluczową co kilka sekund oryginał musi przed
  pokazaniem obrazu zdekodować klatki od poprzedniej klatki kluczowej – nawet kilka sekund filmu. Przy jakości
  „Pełna” odtwarzanie rusza wtedy od razu z kopii podglądu (klatka kluczowa co 0,6 s), a oryginał przejmuje obraz,
  gdy jego dekoder dojdzie do bieżącego miejsca – zwykle po ułamku sekundy do kilku sekund. Przez ten czas obraz
  jest mniej ostry, ale się nie zacina. To samo po cięciu, którego następny klip nie zdążył się przygotować.
  Dopóki kopia podglądu nie powstała, start działa jak dotąd (z oryginału).
- Kopia w pełnej jakości (dla pliku, którego okno nie odtwarza samo) zaczyna powstawać po kopii podglądu,
  nie równocześnie z nią.

**Oś czasu**

- `Alt` (lub `Ctrl`) + kółko: powiększenie; samo kółko: przewijanie w poziomie. Oś da się oddalić tak,
  żeby zmieściło się nawet kilka godzin (przycisk „Pokaż całą sekwencję” albo `\`).
- „Ścieżki” (`T`): wysokość ścieżek – małe / średnie / duże. Gdy panel osi czasu jest wyższy
  (rozciągnięty uchwytem albo przez układ), ścieżki rozciągają się, żeby go wypełnić.
  Fale dźwięku są normalizowane do najgłośniejszego miejsca pliku.
- Głowicę i widok można przesuwać także na pustej osi czasu.
- Przyciąganie (`N`): kursor przyciąga najmocniej. Nożyczki blisko kursora „zatrzaskują się” na niej
  (linia zmienia kolor i pokazuje „w miejscu kursora”); `S` tnie zawsze dokładnie w kursora.
  Kursor i cięcia trzymają się siatki klatek.
- „Przyciąganie do rytmu” (od 0.3.1-beta; przycisk z kreskami obok przyciągania, `Shift`+`N`, domyślnie włączone): klipy,
  krawędzie, kursor i nożyczki trafiają w uderzenia muzyki – także wtedy, gdy zwykłe przyciąganie (`N`) jest wyłączone.
  Działa dla plików, w których wykryto rytm (patrz „Rytm muzyki”).
- Cięcie zaznaczonego klipu (`S`): po cięciu obie części zostają zaznaczone (od 0.3.1-beta), więc następne cięcie dalej
  na osi znów tnie tylko ten klip, a nie wszystkie ścieżki pod kursorem.

**Krycie, zanikanie i mieszanie** (zakładka „Klip” → „Krycie i zanikanie”)

- „Krycie %”: 100 = klip w pełni widoczny, 0 = niewidoczny.
- „Wejście s” i „Wyjście s”: czas, w którym klip pojawia się na początku i znika na końcu.
- „Mieszanie”: sposób łączenia obrazu klipu z obrazem na niższych ścieżkach – „Zwykłe”, „Mnożenie” (przyciemnia),
  „Ekran” (rozjaśnia), „Nakładka” (zwiększa kontrast) oraz od 0.3.1-beta „Ostre światło”, „Ciemniejsze”, „Jaśniejsze”,
  „Rozjaśnianie”, „Ściemnianie”, „Różnica” i „Wykluczenie”. Działa na klipie, który leży na ścieżce nad innym obrazem;
  gdy pod klipem nie ma żadnego obrazu (najniższa ścieżka albo puste miejsce pod spodem), lista jest nieaktywna, a pod
  nią stoi powód. Tryb ustawiony wcześniej można zawsze zmienić z powrotem na „Zwykłe”. Krycie i zanikanie działają razem z mieszaniem. Podgląd
  i eksport dają ten sam wynik.
- „Resetuj” przywraca krycie 100, brak zanikania i mieszanie „Zwykłe”.

**Prędkość** (zakładka „Klip” → „Prędkość”)

- „Prędkość %”: od 25 do 400, przyciski 50 / 100 / 200. Długość klipu na osi czasu zmienia się razem z prędkością;
  połączony dźwięk dostaje tę samą prędkość.
- „Zachowaj wysokość dźwięku”: dźwięk przyspieszonego albo zwolnionego klipu brzmi na tej samej wysokości.
- **Prędkość zmienna w czasie:** panel klatek kluczowych (`K`), wiersz „Prędkość %”. Każda klatka ustawia prędkość
  w swojej chwili, między klatkami prędkość zmienia się płynnie, a długość klipu przelicza się sama. Dźwięk zmienia
  wtedy wysokość razem z prędkością (jak przewijana taśma), w podglądzie i w eksporcie. Pole „Prędkość %”
  w zakładce „Klip” pokazuje średnią i jest nieaktywne; „Resetuj” usuwa klatki prędkości.
- Ograniczenie: eksport dźwięku klipu ze zmienną prędkością korzysta z dźwięku podglądu w cache; gdy go tam nie ma,
  dźwięk tego klipu dostaje średnią prędkość.

**Klatki kluczowe** (przycisk z rombem na pasku osi czasu albo `K`)

- Od 0.3.2-beta klatki kluczowe mają też **przycięcie** (lewo, góra, prawo, dół – romb przy polach „Przytnij”) i **kolory**
  (romb przy każdym suwaku „Koloru”). Wiersze przycięcia i kolorów są w panelu wtedy, gdy mają klatki. Podgląd i eksport
  liczą je tak samo; w eksporcie kolory między klatkami przechodzą płynnie (tabele kolorów co 0,25 s, mieszane klatka po
  klatce). „Montaż do Premiere” nie przenosi klatek przycięcia ani kolorów i wypisuje to w raporcie.

- Od 0.3.1-beta klatki kluczowe mają też „Obrót °” (stopnie dodawane do kąta klipu; obraz obraca się wokół środka) oraz
  „Szerokość %” (sama szerokość; wiersz jest w panelu, gdy przy „Skali” wyłączone są „Proporcje”). Podgląd i eksport
  liczą je tak samo jak skalę i pozycję. „Montaż do Premiere” przenosi obrót w czasie; szerokości w czasie nie przenosi
  i wypisuje to w raporcie.

- Panel pod osią czasu pokazuje zaznaczony klip rozciągnięty na całą szerokość. Wiersze: „Skala %”, „Pozycja X”,
  „Pozycja Y”, „Krycie %”, „Prędkość %” oraz – dla dźwięku – „Głośność %”. Liczby są te same co w zakładce „Klip”.
- Dodanie klatki: ustaw kursor, kliknij romb w wierszu albo zmień wartość w polu. Strzałki przy rombie przenoszą
  kursor na poprzednią i następną klatkę (`[` i `]` także przy zamkniętym panelu). Przed pierwszą klatką obowiązuje
  jej wartość, po ostatniej – wartość ostatniej.
- Gdy wartość ma klatki, pole w zakładce „Klip” pokazuje wartość pod kursorem, a jego zmiana ustawia klatkę w tym
  miejscu. Romb przy polach „Pozycja”, „Skala”, „Krycie” i „Głośność” dodaje albo usuwa klatkę bez otwierania panelu.
- Klatki na torze: przeciąganie, strzałki (o jedną klatkę obrazu, z `Shift` o 10), `Delete`, zaznaczanie kilku
  (`Ctrl` / `Shift` + klik, ramka, `Ctrl`+`A`), `Ctrl`+`C` / `Ctrl`+`X` / `Ctrl`+`V` (także na inny klip).
- „Rodzaj ruchu do następnej klatki”: Równo, Łagodnie, Łagodny start, Łagodny koniec, Bez przejścia.
- Kosz w wierszu usuwa wszystkie klatki tej wartości. Klip z klatkami ma na osi czasu mały romb przy prawej krawędzi.
- Cięcie i skracanie klipu zostawia klatki w tych samych chwilach filmu.
- Ograniczenie: przeciąganie obrazu w podglądzie zmienia położenie całego klipu (wszystkie klatki razem),
  a nie klatkę pod kursorem.

**Kolor** (zakładka „Klip” → „Kolor”)

- Suwaki i krzywe zmieniają kolory klipu; „Tabela LUT” → „Wczytaj plik .cube…” nakłada tabelę kolorów z pliku
  (zapisuje się w projekcie, najwyżej 12 na projekt), „Siła LUT %” miesza ją z oryginałem. Kolejność: tabela LUT,
  potem suwaki i krzywe. Podgląd i eksport liczą kolory tak samo.

**Polecenia klipu i ścieżki**

- „Wklej właściwości” (`Ctrl`+`Alt`+`V`): przenosi ze skopiowanego klipu ułożenie, obrót, kadrowanie, krycie,
  zanikanie, kolor, głośność i klatki kluczowe.
- „Podmień plik” (`Ctrl`+`Alt`+`R`): podkłada pod klip plik wybrany w „Plikach roboczych”; cięcia, miejsce
  i wygląd zostają.
- „Stopklatka w miejscu kursora” (`Shift`+`F`): zapisuje klatkę jako JPG w folderze eksportu i kładzie ją nad
  klipem na 5 s (dźwięk gra dalej). Po usunięciu tego pliku z dysku klip zostaje bez obrazu.
- „Zablokuj ścieżkę” (menu ścieżki; kłódka przy nazwie odblokowuje): klipów zablokowanej ścieżki nie da się
  zaznaczyć, przesunąć, przeciąć ani usunąć i nic na nią nie trafia. Dotyczy ścieżek wideo i audio.
- „Porównanie” (lista pod podglądem): „wyłączone”, „prześwit 50%” (wyższe ścieżki półprzezroczyste), „różnica”.
  Nieaktywne przy jednej ścieżce wideo. Dotyczy tylko podglądu.

**Usuwanie ciszy** (menu „Edycja” → „Usuń ciszę…”)

- Program pyta o trzy wartości: „Cisza poniżej (dB)” (domyślnie −40), „Najkrótsza przerwa (s)” (0,7) i margines
  zostawiany na brzegach przerwy (0,15 s).
- Potem szuka cichych fragmentów w dźwięku całej sekwencji (tak, jak ją słychać) i pokazuje ich listę z czasami.
  Zaznaczone fragmenty usuwa przycisk „Usuń z filmu”; reszta sekwencji dosuwa się, a napisy i znaczniki przesuwają
  się razem z nią.
- Wynik: „Cisza usunięta: N, film krótszy o X s.” Całość cofa jedno `Ctrl`+`Z`.
- Ograniczenia: zablokowane ścieżki są pomijane; napis przechodzący przez usunięty fragment jest skracany,
  nie dzielony.

**Znaczniki i rozdziały** (zakładka „Sekwencja” → „Znaczniki”)

- Lista znaczników sekwencji z czasem i polem nazwy. Nazwy zapisują się z projektem.
- „Kopiuj rozdziały” kopiuje do schowka listę „czas nazwa” (po jednym znaczniku w wierszu) do wklejenia w opis filmu;
  gdy brakuje znacznika na początku, dopisuje wiersz 0:00. YouTube wymaga co najmniej 3 rozdziałów, każdy od 10 s –
  program o tym przypomina.
- „Usuń wszystkie” (albo `Shift`+`Z`) usuwa znaczniki; da się to cofnąć.

**Bezpieczne strefy** (zakładka „Sekwencja” → „Kadr” → „Bezpieczne strefy”)

- Tylko dla kadru pionowego 9:16 – przy innym kadrze wiersza nie ma. Przełącznik włącza strefy, pod nim ikony
  aplikacji (jak przy „Podziale kadru”): TikTok, Instagram Reels, YouTube Shorts albo wszystkie naraz; pod ikonami
  napis, której aplikacji strefy widać (od 0.2.0-beta; wcześniej lista). Podgląd pokazuje
  czerwone pola w miejscach, które zasłania interfejs aplikacji, i ramkę obszaru bezpiecznego dla napisów i tekstu.
- Strefy widać tylko w podglądzie – nie trafiają do eksportu ani do zapisanej klatki.
- Wartości są przybliżone: aplikacje zmieniają interfejs, a ich wytyczne różnią się między sobą.

**Zakres eksportu i własne skróty**

- `I` i `O` przy podglądzie sekwencji ustawiają zakres (żółty pas na podziałce), `X` go usuwa. „Jeden plik” eksportuje
  wtedy tylko zakres; strona „Eksport” to pokazuje i ma przycisk „Usuń zakres”.
- „Opcje” → „Skróty”: kliknij skrót i naciśnij nowe klawisze. Skróty systemowe (`Ctrl`+`Z`, `Ctrl`+`C`, `Spacja`,
  strzałki, `Delete`…) są stałe. Podpowiedzi i „Pomoc” pokazują skróty domyślne.

**Aktualizacje i okno programu**

- Kilka sekund po uruchomieniu program sprawdza, czy w repozytorium `github.com/Moskito1116/mimban-clip-snapper` (dawniej `mimban`; stary adres nadal działa) jest nowsza
  wersja. Gdy jest, pyta „Pobrać ją teraz?” i pokazuje listę zmian: „Pobierz”, „Później” (zapyta przy następnym
  uruchomieniu) albo „Pomiń tę wersję”. Po pobraniu pyta „Uruchom ponownie” / „Później”; po „Później” nowa wersja
  instaluje się przy zamknięciu programu. Poprzedni plik programu zostaje w `update\`.
- „Opcje” → „Aktualizacje”: „Szukaj aktualizacji” (zawsze pokazuje wynik), „Aktualizuj automatycznie”,
  „Powiadamiaj o nowej wersji” (wyłączenie obu wyłącza sprawdzanie) i „Lista zmian” w języku programu. Lista zmian
  pokazuje przy każdej wersji datę (RRRR-MM-DD) i grupy „Zmieniono”, „Dodano”, „Usunięto”, „Poprawiono” – po jednym
  krótkim zdaniu na zmianę. Każda wersja jest w osobnej ramce; wersje, które otwierają nową linię programu (x.y.0,
  np. 0.2.0), mają znaczek „Duże wydanie” i wyróżnioną ramkę (od 0.3.0-beta).
- Okno programu zapamiętuje rozmiar, położenie i maksymalizację. Gdy ekranu, na którym stało, już nie ma,
  otwiera się na środku.
- Gdy brakuje `bin\ffmpeg.exe`, po uruchomieniu pojawia się okno „Program potrzebuje FFmpeg” z przyciskami „Pobierz (… MB)”
  i „Później” (od 0.2.0-beta; raz na uruchomienie, gdy na ekranie jest inne okno – zaraz po nim). Do tego u góry okna
  jest pasek z przyciskiem „Pobierz” i postępem pobierania. Program pobiera FFmpeg sam, ale nigdy bez kliknięcia.

**Sekwencje i projekt**

- Zakładka „Sekwencje”: lista z wyszukiwaniem, zmianą nazwy (`F2`), duplikowaniem i usuwaniem oraz
  folderami (sekwencję przeciąga się na folder; z folderu wyjmuje się ją, upuszczając na pole „Upuść tutaj, żeby
  wyjąć z folderu”, które pojawia się na czas przeciągania, albo na puste miejsce listy; to samo robi
  „Folder w zakładce »Sekwencje«” we
  Właściwościach). Foldery służą tylko do porządku na tej liście – nie dotyczą plików na dysku ani eksportu.
  Nad osią czasu jest też szybka lista wyboru sekwencji.
- „Projekt”: Nowy / Otwórz / Zapisz / Zapisz jako (`Ctrl+N/O/S`, `Ctrl+Shift+S`), pod spodem do pięciu
  ostatnio używanych projektów. Eksport samego dźwięku: format MP3 albo WAV na stronie „Eksport”. Plik projektu to
  `.csnap` (JSON) – zawiera sekwencje, ustawienia i ścieżki do plików wideo, nie same wideo.
  Zapis jest bezpieczny: nowa treść trafia najpierw na dysk jako `<nazwa>.part`, a dopiero potem zajmuje miejsce
  starego pliku jednym krokiem; plik chwilowo zablokowany (antywirus, OneDrive) program próbuje podmienić ponownie
  przez około 3 s. Stary projekt nigdy nie jest usuwany wcześniej – jeśli podmiana się nie uda, zostaje stary plik,
  a nowa treść jest w `<nazwa>.part`. Tak samo zapisywane są ustawienia, kopia do odzyskania po awarii i lista
  ostatnich projektów.
  Kropka przy nazwie projektu oznacza niezapisane zmiany. Program po zamknięciu nie pamięta, co było
  otwarte – startuje pusty; wracają tylko preferencje (układ, rozmiary paneli, głośność, ustawienia
  eksportu). Przy zamykaniu okna z niezapisanymi zmianami program pyta: Zapisz / Nie zapisuj / Anuluj.
- „Układ”: standardowy, dwa podglądy (źródło i sekwencja obok siebie u góry, pliki i oś czasu na dole),
  panel boczny oraz montażowy (dwa podglądy + narzędzia osi czasu jako pionowy
  pasek między plikami a osią). Od 0.3.1-beta w „Montażowym” „Właściwości” są stale otwarte po prawej stronie podglądów
  (w „Dwóch podglądach” są zakładką lewego panelu), panele mają mniejsze odstępy i ostrzejsze rogi, a aktywny podgląd
  ma niebieską krawędź u góry.
- Panele można rozciągać: chwyć uchwyt (krótka kreska) w odstępie między panelami i przeciągnij;
  dwuklik przywraca rozmiar domyślny, strzałki zmieniają rozmiar z klawiatury. Rozmiary są pamiętane
  osobno dla każdego układu; „Opcje” → „Wygląd” → „Rozmiary paneli” → „Przywróć domyślne” czyści wszystkie.
  Gdy oś czasu ma ustawioną wysokość, ścieżki, które się nie mieszczą, przewija się w pionie.

**Eksport** (przełącznik „Montaż | Eksport” u góry; nowy układ od 0.2.0-beta)

- Trzy kolumny i pasek na dole. **Po lewej**: „Sekwencje” – lista z miniaturą i długością; zaznaczone pola trafiają
  do eksportu (dopóki niczego nie zaznaczysz, eksportuje się sekwencja widoczna w podglądzie; „Zaznacz wszystkie”
  zaznacza wszystkie), kliknięcie nazwy pokazuje sekwencję w podglądzie. Pod listą „Eksportuj jako” i „Pliki do
  wyeksportowania” (nazwa, długość, szacowany rozmiar, stan). **W środku**: „Ustawienia eksportu” – nazwa pliku
  sekwencji z podglądu, folder (pole z ikoną folderu i napisem „Zmień”), preset (obok ikona zapisu własnego presetu), format i
  grupy „Obraz”, „Jakość i rozmiar pliku”, „Dźwięk”, „Napisy” (tylko gdy w projekcie są napisy). **Po prawej**:
  podgląd sekwencji (ten sam obraz co na „Montażu”), pasek czasu z zakresem eksportu, „Zakres” („Cała sekwencja”
  albo „Zakres eksportu { }”), przyciski `{` (początek zakresu, `I`), klatka wstecz, odtwarzanie (`Spacja`), klatka
  naprzód, `}` (koniec zakresu, `O`), powiększenie i pełny ekran (`Esc` wraca); pod spodem „Źródło” (rozmiar i FPS
  sekwencji, częstotliwość i kanały dźwięku pierwszego pliku) i „Plik wynikowy” (format, kodek, rozmiar, FPS; dźwięk
  zawsze 48 kHz stereo) oraz „Przewidywany rozmiar”. **Na dole**: liczba plików, łączny czas i rozmiar, postęp eksportu, „Wróć do montażu”,
  „Eksportuj”.
- „Eksportuj jako”: „Każda sekwencja osobno” – cała sekwencja (albo jej zakres { }); „Każdy klip osobno” – każdy klip
  jako osobny plik o nazwie sekwencji z dopiskiem `_01`, `_02`… (w sekwencji z podziałem decydują klipy pierwszego
  zajętego boksu; zakres nie działa).
- Nazwę każdego pliku można zmienić na liście „Pliki do wyeksportowania” (albo w polu „Nazwa pliku” dla sekwencji z
  podglądu): kliknij nazwę, wpisz własną, `Enter`. Pusta nazwa przywraca automatyczną.
- Zakres { } jest osobny dla każdej sekwencji i działa także, gdy eksportujesz kilka sekwencji naraz. „Cała
  sekwencja” na liście „Zakres” eksportuje całość, a znaczniki { } zostają na osi czasu.
- Presety w grupach: Ogólne, Jakość (wysoki / średni / niski bitrate: 16 / 8 / 3 Mb/s), Sam dźwięk oraz
  Social media i internet:
  Discord bez Nitro (do 20 MB), Discord Nitro Basic (do 50 MB), Discord Nitro (do 500 MB), WhatsApp – wideo
  w czacie (do 16 MB), X / Twitter (do 2:20 i 512 MB), Facebook / Instagram, YouTube. Pod listą jest krótki
  opis limitu; przy X program ostrzega, gdy plik jest dłuższy niż 2:20. Limity sprawdzone 15.11.2026 –
  serwisy je zmieniają, więc w razie odrzucenia pliku warto sprawdzić aktualny limit.
- Bitrate wideo: automatyczny albo własny (suwak i pole w Mb/s). W obu przypadkach widać szacowany rozmiar:
  pod podglądem w polu „Przewidywany rozmiar” („Około 19 MB”) – rozmiar tego, co powstanie (przy kilku plikach łącznie
  i największy plik), a pod nim rozmiar na minutę; poza tym przy każdym pliku na liście „Pliki do wyeksportowania” i na dole strony. Przy własnym bitrate rozmiar wynika z ustawienia. Przy automatycznym jest to szacunek:
  rozmiar zależy od obrazu (ruch, szczegóły), więc program liczy go z tego, ile bitów na piksel klatki zajęły
  poprzednie eksporty z automatycznym bitrate, i poprawia tę liczbę po każdym takim eksporcie (przed pierwszym
  eksportem: 0,1 bita na piksel dla MP4). Rzeczywisty plik może się różnić o kilkadziesiąt procent, zwłaszcza
  gdy film jest inny niż poprzednie. Dźwięk do 320 kb/s.
- **Kodowanie** (MP4): „Karta graficzna, gdy jest dostępna” (domyślnie; NVIDIA NVENC, kilka razy szybciej) albo
  „Procesor”. Z limitem rozmiaru pierwsza próba też idzie na kartę; gdy plik nie zmieści się w limicie, eksport
  powtarza się na procesorze („Opcje” → „Eksport” → „Mały limit rozmiaru: koduj dokładniej, ale wolniej” pozwala
  małe limity od razu kodować na procesorze). Gdy karta odmówi, ten sam plik koduje procesor (wpis w logach). Kopie podglądu („1/2”, „1/4”) też
  powstają na karcie, jeśli się da.
- **Limit rozmiaru**: domyślnie wyłączony (bez limitu). Po włączeniu przełącznika wpisujesz rozmiar w MB
  i żaden plik go nie przekroczy. Pliki, które
  i tak są mniejsze, zostają bez zmian; pozostałym program obniża bitrate (w razie potrzeby kodując
  dwuprzebiegowo, co trwa dłużej). Jeśli limit jest za mały nawet na sam dźwięk, plik dostaje błąd
  z wyjaśnieniem zamiast przekroczyć limit.
- Folder docelowy jest w polu „Folder” pod nazwą pliku; „Zmień” (albo kliknięcie pola) wybiera inny. Domyślnie Pulpit;
  folder można też ustawić w „Opcjach” → „Eksport”, gdzie jest powrót do Pulpitu. Istniejące pliki nie są nadpisywane.
- **Okna wyboru pliku i folderu** otwierają się w ostatnio używanym miejscu, ale tylko gdy dysk odpowie w 0,7 s. Gdy nie
  odpowie (dysk uśpiony albo odłączony), okno otwiera się na Pulpicie. Log: `window … opens in …`, `dialog closed after … s`.
- Przerwy między klipami i puste boksy wychodzą jako czarny obraz i cisza.
- **Kodek (od 0.3.0-beta).** Grupa „Obraz” → „Kodek” (tylko MP4): „H.264 – działa wszędzie” (domyślny), „HEVC (H.265)”
  i „AV1”. Dwa nowe kodeki dają mniejszy plik przy tym samym obrazie, ale nie każde urządzenie i nie każdy program
  je odtworzy – pod listą stoi o tym uwaga. Kodek jest ustawieniem jawnym:
  - program nigdy nie zapisze innego kodeka niż wybrany; po eksporcie sprawdza kodek gotowego pliku;
  - wybranie presetu z listy zawsze wraca do H.264 (własny preset pamięta swój kodek);
  - kodek widać w trzech miejscach: w podsumowaniu na dole („MP4 (HEVC), łącznie…”), w opisie wyniku pod
    podglądem i przy pliku w kolejce;
  - kodek, którego ten komputer nie zakoduje, jest na liście wyszarzony; gdy projekt z innego komputera ma taki
    kodek, eksport jest zablokowany z komunikatem.
  „Kodowanie” działa jak dotąd („Karta graficzna, gdy jest dostępna” albo „Procesor”): HEVC i AV1 koduje karta
  NVIDIA, gdy to umie, inaczej procesor – zawsze w wybranym kodeku. Z limitem rozmiaru HEVC i AV1 są
  dopasowywane kolejnymi podejściami z niższym bitrate na tym samym koderze.
- **„Jakość obrazu” i „Szybkość” (od 0.3.0-beta).** „Jakość obrazu” (przy bitrate „Automatyczny”):
  „Najwyższa”, „Wysoka”, „Standardowa” (jak dotąd), „Niższa”. „Szybkość”: „Niższa” (wolniej, mniejszy
  plik), „Standardowa” (jak dotąd), „Wyższa”. Przy obu ustawieniach „Standardowa” H.264 i WebM
  wychodzą dokładnie tak jak w poprzednich wersjach.
- **Kolejka eksportu (od 0.3.0-beta).** W trakcie eksportu strona nie jest zablokowana: można zmienić ustawienia,
  zaznaczyć inne sekwencje i kliknąć „Dodaj do kolejki” – pliki dołączą z ustawieniami z chwili dodania. Pod
  „Plikami do wyeksportowania” jest lista „Kolejka eksportu”: nazwa, długość, ustawienia (np. „MP4, HEVC, 1080p”),
  stan. Krzyżyk przy pliku usuwa go z kolejki albo przerywa tylko jego; „Anuluj wszystko” zatrzymuje całość.
  Postęp widać też przy zakładce „Eksport” u góry, więc w tym czasie można wrócić do montażu. „Wyczyść listę”
  chowa zakończoną kolejkę.

**Ścieżki dźwięku pliku** (od 0.3.0-beta)

- Plik może mieć kilka ścieżek dźwięku: nagranie z grą i mikrofonem osobno, film w kilku językach. Dotąd program
  brał zawsze pierwszą. Przy takim pliku na liście „Pliki robocze” jest przycisk z falą; otwiera menu pliku, w
  którym „Dźwięk pliku” wymienia ścieżki (numer, nazwa, język, kodek, układ kanałów) i „Wszystkie ścieżki razem”.
- Wybór dotyczy całego pliku: podglądu, obrazu dźwięku na osi czasu, pomiaru głośności, rozpoznawania mowy
  i eksportu. Jest zapisywany w projekcie. „Wszystkie ścieżki razem” miesza ścieżki bez ściszania.
- Dźwięk każdego wyboru zostaje w cache, więc powrót do poprzedniej ścieżki nie dekoduje filmu od nowa.

**Rytm muzyki** (od 0.3.0-beta; menu pliku roboczego → „Wykryj rytm”; od 0.3.1-beta także prawy przycisk na klipie audio na osi czasu)

- Program analizuje dźwięk pliku: tempo (uderzenia na minutę) i miejsce każdego uderzenia. Na klipach audio tego
  pliku pojawiają się kreski uderzeń; dłuższa i jaśniejsza kreska zaczyna takt (co cztery uderzenia, licząc od
  uderzenia z najmocniejszym basem). Przy małym powiększeniu widać same takty.
- Klipy, krawędzie, kursor i cięcia przyciągają się do uderzeń, gdy włączone jest „Przyciąganie do rytmu” (`Shift`+`N`;
  do 0.3.0-beta decydowało o tym zwykłe przyciąganie `N`).
- „Ukryj rytm” wyłącza kreski i przyciąganie dla pliku. Gdy plik nie ma równego rytmu (mowa, szum), program to mówi.
- Ograniczenia: jedno tempo na cały plik (utwór, który wyraźnie zwalnia albo przyspiesza, będzie się rozjeżdżał);
  takt liczony zawsze po cztery; części utworu (zwrotka, refren) nie są rozpoznawane. Klipy ze zmienną prędkością
  nie pokazują kresek.

**Multicam – kilka nagrań tego samego wydarzenia** (od 0.3.0-beta)

- Zaznacz na liście „Pliki robocze” co najmniej dwa pliki z dźwiękiem (`Ctrl` + kliknięcie), w tym jeden z obrazem,
  i wybierz z menu „Zsynchronizuj po dźwięku”. Program porównuje dźwięk plików i ustawia je na wspólnej osi czasu
  (w teście: do 20 ms). Plik, którego dźwięk nie pasuje do pozostałych, jest wymieniony w komunikacie i pominięty.
- Powstaje nowa sekwencja „Multicam”: na V1 kamera 1, na A1 dźwięk – z osobnego rejestratora, jeśli był wśród
  plików, inaczej z kamery 1. Nad osią czasu jest pasek kamer: miniatura, numer i nazwa każdej kamery.
- Przełączanie: klawisze `1`–`9` albo kliknięcie kamery na pasku tną w miejscu kursora i od tego miejsca obraz
  pochodzi z wybranej kamery, zsynchronizowany z resztą. Działa też w trakcie odtwarzania. Powrót do kamery, która
  jest po drugiej stronie cięcia, skleja kawałki. Kamera, która w danym miejscu nie nagrywała, jest przygaszona
  i program odmawia z komunikatem.
- „Dźwięk” po prawej stronie paska wybiera, z którego nagrania pochodzi dźwięk całej sekwencji.
- Kawałki na V1 to zwykłe klipy: można je przesuwać, przycinać i kolorować jak inne.
- Ograniczenie: miniatury na pasku kamer pochodzą z miniatur osi czasu (jedna na 2 s) – to nie jest podgląd na żywo
  wszystkich kamer naraz.

**Transkrypt pliku** (od 0.3.0-beta; „Właściwości” → „Napisy” → zakładka „Transkrypt”, obok „Lista” i „Wygląd”; także menu pliku → „Transkrypt pliku”)

- Transkrypt należy do pliku, nie do sekwencji: zakładka pokazuje transkrypt pliku wybranego w „Plikach roboczych”,
  a gdy żaden nie jest wybrany – pliku klipu zaznaczonego na osi czasu. „Rozpoznaj mowę w pliku” otwiera to samo okno
  rozpoznawania mowy co przy napisach (język, model, mówcy), ale rozpoznaje cały plik, nie sekwencję.
- Transkrypt to wypowiedzi z czasem i numerem mówcy. Słowo wypowiadane właśnie w „Źródle” jest podkreślone.
- Kliknięcie słowa przenosi „Źródło” do tego słowa. Kliknięcie czasu przy wypowiedzi zaznacza ją całą; przeciągnięcie
  po słowach albo `Shift` + kliknięcie zaznacza dowolny fragment. Pod listą pojawia się zakres i jego długość.
- „Wstaw do sekwencji” dokłada zaznaczony fragment pliku na koniec sekwencji (z zapasem 0,1 s) – sekwencję można
  złożyć z wybranych zdań; panel zostaje przy tym na transkrypcie. „Ustaw zakres” ustawia ten fragment jako zakres w „Źródle”.
- Szukanie: pole u góry, `Enter` – następne wystąpienie, `Shift+Enter` – poprzednie. Wielkość liter, polskie znaki
  i interpunkcja nie mają znaczenia; kilka słów szuka słów stojących obok siebie. „Także podobnie brzmiące”
  znajduje też słowa pisane inaczej, a brzmiące podobnie (może / morze, ó / u, rz / ż, ch / h) i różniące się
  jedną literą.
- Transkrypt jest zapisywany w projekcie.

**Opis plików i brakujące pliki** (od 0.3.0-beta)

- Menu pliku roboczego → „Opis pliku…”: scena, ujęcie, „Dobre ujęcie” i notatka (przy kilku zaznaczonych plikach
  – dla wszystkich naraz). Opis stoi pod nazwą pliku, dobre ujęcie ma gwiazdkę. Pole „Szukaj…” nad listą szuka
  także po opisie.
- Gdy projekt ma pliki, których nie ma już w zapisanym miejscu, program mówi o tym po otwarciu. Prawy przycisk
  myszy na pustym miejscu listy plików → „Znajdź brakujące pliki…”: wskazujesz folder, program szuka w nim
  (i w podfolderach) plików o tych samych nazwach i podpina je do klipów, opisów i transkryptów.

**Montaż do Premiere** (od 0.3.0-beta; przycisk na stronie „Eksport”, obok „Eksportuj”)

Zapisuje zaznaczone sekwencje do dalszej pracy w Premiere. Powstaje nowy folder `<nazwa>_Premiere`; filmy zostają na swoim
miejscu, montaż tylko na nie wskazuje. Działa też w trakcie eksportu.

| Plik | Do czego |
|---|---|
| `<sekwencja>.xml` | montaż: w Premiere **File → Import** |
| `<sekwencja>_N1.srt`, `_N2.srt`… | napisy każdej widocznej ścieżki; przeciągnij plik na początek sekwencji |
| `<sekwencja>_N2_slowa.mov` | „Napisy słowo po słowie jako wideo”: przezroczyste tło, już wstawione na najwyższą ścieżkę |
| `filmy\` | „Zapisz też kopie plików MKV, FLV i WebM”: ten sam obraz w pliku MOV albo MP4 (Premiere nie otwiera tamtych) |
| `teksty\`, `<sekwencja>_teksty.srt` | ramki tekstowe jako obrazy oraz ich treść |
| `kolory\*.cube` | kolory klipów jako tabele LUT |
| `Raport.txt` | co ustawić ręcznie i jak wczytać całość |

- Przenoszą się: cięcia, ścieżki, połączenie obrazu z dźwiękiem, położenie, skala, obrót, kadrowanie, krycie, zanikanie,
  głośność, klatki kluczowe, stała prędkość, podział kadru, wybrana ścieżka dźwięku pliku (kilka naraz – każda na osobnej
  ścieżce), znaczniki i zakres eksportu. Ukryte i wyciszone ścieżki są pomijane, tak jak w filmie.
- Raport wymienia to, czego nie da się przenieść: kolory (zapisane jako LUT), prędkość zmienną w trakcie klipu (zostaje
  średnia), tryby mieszania, zaokrąglone rogi kamery, głośność ponad 398%.
- Napisy jako grafiki: w Premiere zaznacz je na ścieżce i wybierz **Graphics and Titles → Upgrade Caption to Graphic**.
- Wideo z napisami zajmuje dużo miejsca: w próbach 1080p ok. 150–250 MB na minutę. Kopie filmów są co najmniej tak duże jak
  oryginały. Obrazu WebM w VP9 lub VP8 nie da się skopiować bez kodowania – taki plik jest wymieniony w raporcie.
- Sprawdzone w Premiere (23.12, jeden montaż z pliku MP4 60 kl./s): cięcia, obraz, kolory i głośność takie same jak w filmie
  z Clip Snappera. Klipy były o 2 klatki późniejsze, bo obraz nagrania zaczyna się 33 ms po dźwięku, a Premiere liczy czas od
  pierwszego obrazu. Program uwzględnia teraz tę różnicę (sprawdzone testem, nie w samym Premiere).

**Wprowadzenie przy pierwszym uruchomieniu** (od 0.3.0-beta)

Okno otwiera się samo na komputerze, na którym program nie ma jeszcze ustawień. Później jest w „Pomoc” (`F1`) → „Jak zacząć” →
„Pokaż wprowadzenie”.

1. **Start** – czym jest program i wybór języka (domyślnie język systemu).
2. **Potrzebne pliki** – pobranie FFmpeg i sprawdzenie, czy jest nowsza wersja. Pobieranie trwa w tle; po ponownym uruchomieniu
   z nową wersją wprowadzenie wraca do tego samego kroku. Inne pytania programu czekają, aż okno się zamknie.
3. **Cache** – folder, wolne miejsce na dysku i limit rozmiaru. Od 0.3.1-beta wyróżniona ramka mówi, że cache zajmuje
   miejsce na dysku, że rośnie z liczbą i długością filmów, jak czyści się sam (limit, czyszczenie przy zamykaniu) i jak
   wyczyścić go ręcznie („Opcje” → „Cache” → „Wyczyść”) oraz że czyszczenie nie rusza projektów ani oryginałów.
4. **Jak zacząć** – osiem zakładek z animacją interfejsu: dodaj pliki, potnij nagranie, ułóż obraz, dodaj napisy, zapisz
   film oraz od 0.3.1-beta miejsce na dysku (cache), tnij do rytmu i animuj obraz (klatki kluczowe). Nad animacją stoi
   nagłówek „Krok 1 z 3: nazwa” z opisem kroku, pod nią same nazwy kroków z paskami czasu.
   Animację można zatrzymać, a kliknięcie nazwy kroku przenosi ją do tego miejsca. Gdy w Windows wyłączone są efekty animacji,
   nie rusza sama.

Kroki u góry okna mają numery 1/4…4/4, a przy pierwszym uruchomieniu pod nimi stoi znaczek „Zajmie kilka minut”
(od 0.3.1-beta). „Pomiń wprowadzenie” i `Esc` zamykają okno.

**Głośność w decybelach i linia głośności** (od 0.3.2-beta)

- Głowica ścieżki audio pokazuje głośność w decybelach („0 dB”, „−6,0 dB”); dwuklik na suwaku wraca do 0 dB. Pole
  „Głośność” w zakładce „Klip” ma obok procentów decybele, a klip o zmienionej głośności ma je w nazwie na osi czasu.
- Na każdym klipie audio leży pozioma **linia głośności**: 0 dB jest w jednej trzeciej wysokości, góra to +12 dB.
  Przeciągnięcie linii w górę albo w dół zmienia głośność klipu (obok kursora widać decybele). `Ctrl` + kliknięcie
  na linii stawia klatkę kluczową głośności; klatkę przeciąga się w czasie i w głośności; `Ctrl` + kliknięcie na klatce
  ją usuwa; dwuklik na linii bez klatek wraca do 0 dB. Wykres dźwięku na klipie rośnie i maleje razem z klatkami.
- Z klawiatury to samo robi pole „Głośność” i romb obok niego (zakładka „Klip”) oraz panel klatek kluczowych (`K`).

**Co pokazuje oś czasu** (od 0.3.2-beta; przycisk z okiem na pasku osi czasu)

- Sześć przełączników: „Miniatury wideo”, „Wykres dźwięku”, „Linia głośności”, „Nazwy klipów”, „Uderzenia rytmu”,
  „Linie znaczników”. Ustawienie zapisuje się w projekcie. Niżej: „Zwiń wszystkie ścieżki” i „Rozwiń wszystkie ścieżki”.
- Wyłączona „Linia głośności” wyłącza też zmianę głośności przeciąganiem po klipie.

**Ścisz muzykę pod mową i Automatyczny miks** (od 0.3.2-beta; menu „Edycja”, pierwsze także w menu klipu audio)

- **„Ścisz muzykę pod mową…”**: zaznacz klip (albo klipy) z muzyką. Program szuka na pozostałych ścieżkach audio miejsc,
  w których dźwięk jest głośniejszy niż próg (domyślnie −35 dB), i w tych miejscach ścisza zaznaczony klip klatkami
  kluczowymi głośności (domyślnie o 12 dB, przejście 0,4 s). W oknie ustawia się ściszenie, próg, czas przejścia
  i ścieżkę z mową. Wcześniejsze klatki głośności klipu są zastępowane; jedno „Cofnij” przywraca stan sprzed.
  Program nie rozróżnia mowy od innych dźwięków – liczy się sama głośność drugiej ścieżki.
- **„Automatyczny miks…”**: klipy z dźwiękiem nagrań dostają równą głośność −14 LUFS (jak „Wyrównaj głośność”),
  muzyka – czyli klipy z plików bez obrazu – jest o 10 dB cichsza i schodzi o kolejne 8 dB tam, gdzie słychać mowę.
  Głośność klipu nie przekracza +12 dB; komunikat podaje, ilu klipów to dotyczyło.

**Montaż do rytmu** (od 0.3.2-beta; menu zaznaczonych plików roboczych)

- Zaznacz jeden plik z muzyką i co najmniej jeden plik z obrazem (`Ctrl` + kliknięcie), potem „Montaż do rytmu…”
  w menu pliku. Powstaje nowa sekwencja: muzyka na A1 i ujęcia na V1, zmieniane co uderzenie, 2 uderzenia, takt
  (domyślnie), 2 albo 4 takty. Kolejność jak na liście albo losowa; ujęcia bez dźwięku albo z dźwiękiem (na A2).
- Każdy plik jest brany po kolei od miejsca, w którym skończyło się jego poprzednie ujęcie; gdy pliku nie starcza,
  zaczyna od początku. Plik krótszy niż jego miejsce zostawia przerwę – komunikat podaje, ile ich jest.
- Istniejące sekwencje zostają bez zmian. Pierwsze ujęcie krótsze niż połowa pozostałych jest łączone z następnym.

**Sprawdź film** (od 0.3.2-beta; przycisk na stronie „Eksport” i menu „Edycja”)

- Od razu, z samej osi czasu: brakujące pliki, przerwy w obrazie (do kilku klatek – „Czarne klatki”), dźwięk przesunięty
  względem swojego obrazu, ten sam fragment pliku użyty drugi raz, kolor zmieniony na cięciu w tym samym ujęciu,
  napisy puste albo wyglądające na niedokończone, pomyłki w napisach (podwójna spacja, to samo słowo dwa razy z rzędu,
  spacja przed znakiem interpunkcyjnym, słowo różne o jedną literę od częstszego w tym samym filmie), bardzo głośne
  i bardzo ciche klipy.
- „Sprawdź obraz i dźwięk” liczy film w małym rozmiarze i dodaje: czarny obraz, obraz stojący w miejscu dłużej niż
  pół sekundy, głośność całego filmu (LUFS) i szczyt dochodzący do granicy.
- Kliknięcie uwagi przenosi kursor w to miejsce osi czasu. „Sprawdzaj oś czasu przed każdym eksportem” (zapisane
  w projekcie) pokazuje listę przed eksportem, gdy są uwagi: „Eksportuj mimo to” albo „Anuluj”.
- Czego program nie rozpoznaje: znaków wodnych i napisów zastępczych w samym obrazie, literówek bez porównania z innymi
  słowami filmu (nie ma słownika), rozjechanego dźwięku wewnątrz pliku źródłowego.

**Pliki AVI, FLV i TS w eksporcie** (od 0.3.2-beta)

- Klip z takiego pliku zaczyna się w eksporcie tam, gdzie na osi czasu (w testach: do 1 klatki, AVI do 2 klatek).
  Wcześniej zaczynał się od najbliższej klatki kluczowej pliku (do 2 s później) albo nie miał obrazu.
- Cena: plik TS jest czytany od początku, więc klip z dalekiego miejsca długiego pliku TS eksportuje się wolniej.
  Pliki MP4, MOV, MKV i WebM działają jak dotąd.

**Powiadomienia** (od 0.3.1-beta; dzwonek w górnym pasku, po lewej stronie pytajnika)

- Panel zbiera komunikaty programu z godziną: wszystko, co pojawiło się jako powiadomienie na dole okna. „Pokaż też
  drobne zmiany” dopisuje krótkie potwierdzenia (dodano, usunięto, cofnięto…), które nie są pokazywane jako powiadomienia.
- „Teraz” na górze panelu pokazuje, co trwa: eksport z procentem, rozpoznawanie mowy, szukanie rytmu, pobieranie nowej
  wersji. Kropka na dzwonku znaczy, że coś trwa; liczba – ile jest nowych komunikatów od ostatniego otwarcia.
- Lista mieści 200 ostatnich komunikatów i żyje do zamknięcia programu. „Wyczyść” ją opróżnia; `Esc` zamyka panel.

**Dobrze wiedzieć**

- Podpowiedzi przy przyciskach pojawiają się od razu; krótka instrukcja i pełna lista skrótów: przycisk „Pomoc” (`F1`).
- Coś działa źle: `Ctrl`+`Shift`+`M` zaznacza ten moment w logu (z tym, co jest na ekranie i ostatnimi akcjami).
- Klipy na tej samej ścieżce nie mogą na siebie nachodzić.
- **Jeden cache.** Wszystko, co program może odtworzyć, leży w folderze `cache\` obok programów
  (albo w folderze wybranym w „Opcje” → „Cache” → „Zmień folder”):
  `cache\clipsnapper` (kopie wideo do podglądu, miniatury, fale, dźwięk podglądu) i `cache\wv\…` (dane okna
  programu). Gdy folderu programu nie da się zapisać albo ścieżka jest bardzo długa, dane okna zostają w `AppData`.
  „Zmień folder” przenosi cały cache do wskazanego folderu (program zakłada w nim własny folder `ClipSnapper-cache`
  i przed przeniesieniem na inny dysk sprawdza, czy jest tam dość miejsca); „Folder domyślny” przenosi go z powrotem.
- „Opcje” → „Cache”: zajęte miejsce (kopie wideo i dane okien osobno), „Rozmiar kopii podglądu” (standardowa 540p – do około 0,45 GB na godzinę nagrania, mała 360p –
  do około 0,25 GB), „Limit rozmiaru” (domyślnie 20 GB; szczegóły niżej), „Pokaż folder” i „Wyczyść”.
  Czyszczenie zostawia kopie plików otwartych teraz w projekcie (okno podaje, ile zajmują); dane okien
  znikają przy następnym uruchomieniu programów. Pliki nieużywane od 14 dni znikają same.
- **Limit cache** (od 0.2.0-beta domyślnie 20 GB; do wyboru 1, 2, 5, 10, 20 GB i „Bez limitu”). Program sprawdza go
  przy starcie i po każdej przygotowanej kopii. Po przekroczeniu sam usuwa najdawniej używane kopie podglądu (w logu:
  `size limit … removed N least recently used files`); gdy usunięta kopia znów będzie potrzebna, program zrobi ją od
  nowa (to chwilę trwa). Kopii plików otwartych w projekcie nie usuwa, więc cache może być większy niż limit. Wtedy karta „Cache” pokazuje ostrzeżenie: zwiększ limit albo
  przenieś cache na większy dysk („Zmień folder”). Zwykle nie trzeba nic robić. Kto wcześniej sam wybrał „Bez limitu”,
  zostaje bez limitu; kto niczego nie wybierał, przy pierwszym uruchomieniu 0.2.0 dostaje limit 20 GB (starsze kopie
  ponad 20 GB znikną).
- Kopia podglądu nie zależy od nazwy ani folderu pliku – przeniesiony lub przemianowany plik wczytuje
  się od razu. Usunięcie pliku z projektu i zamknięcie programu przerywają tworzenie kopii
  (ffmpeg nie zostaje w tle), a niedokończone pliki są sprzątane.
- Plik podmieniony na dysku, gdy jest otwarty w projekcie, jest wykrywany po powrocie do okna programu
  i przed eksportem: podgląd, miniatury i długość odświeżają się same.
- Jakość „1/4” powstaje w tle przy pierwszym użyciu; do tego czasu widać zwykłą kopię.
- Okno: min. 1120 × 700; przy innej skali interfejsu najmniejsze okno zmienia się razem z nią, najwyżej do wielkości ekranu.

## Zmiany

Clip Snapper 0.3.2-beta (24.12):
- **Głośność w decybelach**: głowice ścieżek, pole „Głośność” i nazwa klipu na osi czasu.
- **Linia głośności** na klipach audio: przeciąganie, klatki kluczowe `Ctrl` + kliknięciem, dwuklik = 0 dB.
- **„Co pokazuje oś czasu”** (oko na pasku osi czasu): sześć przełączników oraz „Zwiń / Rozwiń wszystkie ścieżki”.
- **„Ścisz muzykę pod mową…”** i **„Automatyczny miks…”** w menu „Edycja”.
- **„Montaż do rytmu…”** w menu zaznaczonych plików roboczych: nowa sekwencja z ujęciami zmienianymi na uderzeniach.
- **Klatki kluczowe przycięcia i kolorów** – w podglądzie i w eksporcie; „Montaż do Premiere” wypisuje je w raporcie
  jako nieprzeniesione.
- **„Sprawdź film”** na stronie „Eksport” i w menu „Edycja”, z opcją sprawdzania przed każdym eksportem.
- **Eksport z AVI, FLV i TS**: klip zaczyna się we właściwym miejscu (pomiar: AVI i FLV dawały obraz od klatki
  kluczowej 2 s później albo wcale, TS – od następnej klatki kluczowej).
- Testy: `t_810.py` (eksport z AVI/FLV/TS, klatki przycięcia i kolorów na pikselach pliku), `t_820.py` (dźwięk, widok
  osi czasu, montaż do rytmu, „Sprawdź film”).
- Niesprawdzone na Windows: całość powyżej była uruchamiana tylko w testach na Linuksie (ten sam kod strony i ffmpeg).

Clip Snapper 0.3.1-beta (24.12):
- **Plik upuszczony przy „Nadpisywaniu”.** W logu z 24.12 (01:03 i 01:08) plik przeciągnięty na zajęte miejsce osi czasu
  trafił na koniec („Brak miejsca – klip dodany na końcu.”), choć „Nadpisywanie” było włączone: przełącznik działał
  tylko przy przesuwaniu klipów. Teraz plik ląduje tam, gdzie został upuszczony, i ucina to, co leży pod nim.
- **Zaznaczenie po cięciu.** Po przecięciu zaznaczonego klipu obie części zostają zaznaczone – kolejne cięcie nie tnie
  już innych ścieżek (np. muzyki).
- **„Przyciąganie do rytmu”** – osobny przycisk na pasku osi czasu (`Shift`+`N`); klipy, cięcia, kursor i nożyczki
  trafiają w uderzenia także przy wyłączonym zwykłym przyciąganiu. **„Wykryj rytm”** jest też w menu klipu audio na osi.
- **Klatki kluczowe obrotu i szerokości** – w podglądzie, w eksporcie i (obrót) w „Montażu do Premiere”.
- **Powiadomienia** – dzwonek obok pytajnika z panelem komunikatów i tym, co teraz trwa.
- **Układ „Montażowy”** różni się od „Dwóch podglądów”: „Właściwości” stoją otwarte obok podglądów.
- **Mieszanie:** lista jest nieczynna, gdy pod klipem nie ma obrazu (wcześniej tylko na najniższej ścieżce); siedem
  nowych trybów, sprawdzonych na pikselach wyeksportowanego pliku.
- **Skórka „Ciemny granat”** – granatowa z ciemniejszymi powierzchniami.
- **Wprowadzenie:** numery kroków i znaczek „Zajmie kilka minut”; wyróżniona informacja o miejscu, które zajmuje cache;
  trzy nowe zakładki „Jak zacząć” (miejsce na dysku, tnij do rytmu, animuj obraz); nazwa i opis kroku nad animacją.
- **Drobne:** w dymkach jednoliterowe słowa („i”, „w”, „z”…) nie zostają na końcu wiersza, a klawisz skrótu jest ciemną
  plakietką na jasnym dymku; odstęp pod przełącznikiem „Montaż / Eksport” taki sam jak między panelami (8 px; było 16 px); ikony na „Do kursora” i
  „Od kursora”; pole „Początek s” nazywa się „Miejsce na osi”.
- Adres aktualizacji w programie wskazuje repozytorium pod nową nazwą `mimban-clip-snapper`.
- Niesprawdzone na Windows (testy działają na wersji linuksowej w Chromium): wygląd nowych elementów w oknie WebView2
  i eksport obrotu w czasie koderem karty graficznej.

Clip Snapper 0.3.0-beta – nowy folder `mimban_process_beta_0.3.0` (20.12):
- **Nowy wygląd (23.12).** Stonowany granat, pełne ikony i krój Roboto. Zasady wspólne dla wszystkich ekranów: niebieski
  oznacza to, co wybrane (zakładki, narzędzia, wiersze list i menu); pola do wpisywania są ciemne i wklęsłe, przyciski
  jaśniejsze i wypukłe; usuwanie to zawsze kosz; aktualny napis i klatki kluczowe są żółte, kursor – koralowy. Odtwarzanie
  stoi na środku pod podglądem („Źródło”, „Sekwencja”, „Eksport”). Podpowiedź pokazuje skrót jako osobny klawisz. Ścieżkę
  napisów wybiera się z listy „Ścieżka”. „Utnij” ma przyciski „Do kursora” i „Od kursora”. Okna, które usuwają pliki albo
  sekwencje, mają czerwony przycisk. Style nowego wyglądu są w `web/look.css`, test w `tests/t_770.py` (kontrast tekstu
  co najmniej 4,5 : 1, napisy przycisków i list mieszczą się po polsku i po angielsku). Oś czasu
  ma jeden kolor tła (#080a10), panele – #131722; ścieżki dzieli cienka linia, a kreski czasu są tylko na podziałce.
- **Skórki (23.12).** „Opcje” → „Wygląd” → „Skórka”: Granatowa (domyślna), Ciemny granat (od 0.3.1-beta), Grafitowa, Czarna, Fioletowa, Neonowa, Szmaragdowa
  i Miedziana, w dwóch grupach: domyślne i kolorowe. Skórka zmienia od razu kolory całego programu i paska tytułu okna (Windows 11), nie zmienia filmu ani kolorów
  klipów. Program ją pamięta, także w nowych projektach. Kolory są w `web/skins.css`, zapisuje je `tools/skins.py`; test `tests/t_780.py`
  mierzy kontrast w każdej skórce.
- **Wielkość interfejsu i tekstu (23.12).** „Opcje” → „Dostępność” → „Wielkość”. „Skala interfejsu” (80–200%) zmienia cały program:
  tekst, przyciski, panele i oś czasu. Lista pokazuje tylko skale, które mieszczą się na ekranie z oknem, np. do 150% na Full HD
  bez skalowania w Windows. „Wielkość tekstu” (90–130%) zmienia sam tekst, a panele boczne poszerzają się razem z nim. Obie
  działają od razu, można je łączyć i program je pamięta. Film w podglądzie i w eksporcie się nie zmienia. Test: `tests/t_790.py`.
- **Widzenie kolorów (23.12).** „Opcje” → „Dostępność” → „Rodzaj”: deuteranomalia, deuteranopia, protanomalia, protanopia,
  tritanomalia, tritanopia i achromatopsja. Program zmienia wtedy 16 kolorów klipów, znaczniki, kursor i „Solo” na takie, które
  przy danym widzeniu da się odróżnić; próbka jest pod wyborem. Paleta klipów w „Wyglądzie” jest w tym czasie wyłączona. Obraz
  w podglądzie i w eksporcie się nie zmienia. Kolory liczy `tools/cvd.py` (symulacja Machado, Oliveira i Fernandes 2009). Przy
  achromatopsji kolory różnią się tylko jasnością, więc 16 kolorów klipów jest mniej odległych niż przy innych rodzajach.
- **Drobne poprawki wyglądu (23.12).** Pole zmiany nazwy sekwencji nie zasłania opisu pod nim; kółko przełączników stoi na środku;
  „Debug” na górnym pasku wygląda jak „Wyczyść” w „Logach”, tylko z żółtą ramką i napisem, bez wypełnienia; po połączeniu i rozłączeniu obrazu z dźwiękiem widać komunikat.
- **Palety kolorów klipów (23.12).** „Opcje” → „Wygląd” → „Paleta”: „Stonowana” albo „Kontrastowa”.
- **Wprowadzenie przy pierwszym uruchomieniu (23.12).** Cztery kroki w jednym oknie; animacje rysuje program (bez plików wideo).
- **Montaż do Premiere (23.12).** Nowy przycisk na stronie „Eksport”: folder z sekwencją, napisami i raportem do dalszej pracy.
- **Okna wyboru folderu (23.12).** Otwarcie okna przy folderze z nieaktywnego dysku trwało w logu 30 s. Program sprawdza teraz,
  czy folder odpowiada, i w razie czego otwiera Pulpit.
- **Strona „Eksport” (23.12).** Krótsza grupa „Jakość i rozmiar pliku”, pole folderu z napisem „Zmień”; menu „Widok” z ikonami układów.
- **MKV bez kopii podglądu.** Nowy spis klatek dla plików MKV (H.264, HEVC, AV1), porównany w testach z ffprobe klatka
  po klatce (bajty, czas, klatki kluczowe). Okno mówi programowi, co dekoduje na karcie; takie pliki w MP4, MOV i MKV
  nie dostają kopii. Log: `frames of the MKV found in N s (N frames, N keyframes, …)`.
- **Ścieżki dźwięku pliku.** Lista ścieżek czytana przy dodaniu pliku, wybór w menu pliku, zapis w projekcie.
  Log: `N sound tracks (…) – used: […]`.
- **Eksport: HEVC i AV1, jakość, szybkość.** Kodery: karta NVIDIA (`hevc_nvenc`, `av1_nvenc`, sprawdzane próbą przy
  starcie) albo procesor (`libx265`, `libsvtav1` lub `libaom-av1` – zależnie od ffmpeg). Kodek gotowego pliku jest
  sprawdzany.
- **Kolejka eksportu.** Eksport uruchomiony w trakcie innego dołącza do kolejki; pojedynczy plik można usunąć.
- **Rytm muzyki, multicam, transkrypt, opis plików, brakujące pliki** – opisane wyżej.
- Zmiany przygotowane jako 0.2.2-beta (nieopublikowana) weszły do tej wersji:

Clip Snapper 0.2.2-beta – język i lista zmian (20.12, 16:01):
- **Flagi przy językach.** Lista „Język programu” pokazuje flagę przy każdym języku i przy wybranym (rysowane
  w programie – znaki flag nie wyświetlają się w Windows).
- **Język systemu przy pierwszym uruchomieniu.** Bez zapisanego wyboru program pyta system o język interfejsu
  (Windows: `GetUserDefaultUILanguage`): polski → polski, każdy inny → angielski. Wybór z „Opcji” jest zapisywany
  i ma pierwszeństwo; kto już używał programu, ma swój język bez zmian. W logu: `language: en (from the system,
  "en-US"; none chosen yet; …)` albo `(chosen in the options; …)`.
- **Lista zmian w ramkach.** Każda wersja w osobnej ramce z odstępem; znaczek „Duże wydanie” przy wersjach x.y.0
  obok znaczków „Nowa” i „Zainstalowana”.

Clip Snapper 0.2.1-beta – szybsze składanie kopii, ukryte „Źródło”, pełniejszy log (logi z 19–20.12 z dwóch komputerów):
- **Składanie kopii podglądu.** Na wolniejszym komputerze (i5-6400) składanie 3818 kawałków dwugodzinnego filmu trwało
  160 s – prawie tyle, co ich zrobienie (185 s). Pomiar tego samego przypadku: z 88 s składania 80 s to kodowanie
  dźwięku, a zapisanie kawałków jeden za drugim – 11 s. Dźwięk kopii jest teraz kodowany w tle (najniższy priorytet),
  gdy tylko powstanie dźwięk podglądu, a składanie go tylko dołącza. W teście (film 20 min): składanie 2,4 s. Gdy
  dźwięku podglądu nie ma na czas, składanie koduje dźwięk jak dotąd. Log: `pieces joined in N s (N pieces, N MB;
  sound encoded meanwhile in N s, waited for N s)`.
- **Ukryty podgląd „Źródło”.** Gdy na ekranie był tylko podgląd sekwencji, zatrzymanie odtwarzania sekwencji ustawiało
  ukrytemu „Źródłu” przypadkowy czas i uruchamiało dla niego dekodowanie filmu (3 starty ffmpeg za każdym razem – log
  z 19.12). „Źródło” prosi teraz o obraz tylko wtedy, gdy jest widoczne. Przy przesuwaniu kursora klatka kluczowa
  danego miejsca jest zamawiana raz (bywała dwa razy).
- **Log – sposób dekodowania przy każdym pliku.** Pomiar „procesor czy karta” jest robiony raz na rodzaj filmu
  i zapamiętywany, więc log z późniejszego dnia nie mówił, jak dekodowane są jego pliki. Teraz przy każdym pliku, raz
  na uruchomienie, jest wiersz `[decoding] <id> decoding … – preview copies use … (measured DATA, remembered)` – także
  gdy kopia jest już gotowa; przy starcie pierwszego pomiaru: `remembered from earlier starts (decoding.json): …`.
  Przyczyny niedziałania interfejsu karty są poprzedzone wyjaśnieniem (np. „this interface does not decode this kind
  of film on this card”).
- **Log – więcej danych.** `what took the time: …` (czasy etapów przygotowania pliku w jednej linii: miniatury, dźwięk
  podglądu, fale, pierwszy kawałek, wszystkie kawałki, dźwięk kopii, składanie); wiersz `[load]` co 20 s podaje też,
  ile procesów roboczych programu (ffmpeg, rozpoznawanie mowy) działa, ile procesora zużyły i ile jest wolnej pamięci;
  `live exec (for …)` i `played straight from the film … for …` mówią, kto prosił o obraz (ścieżka sekwencji, „Źródło”,
  przed cięciem, kursor w ruchu, pełny rozmiar w pauzie); przy starcie okna: `window engine: WebView2 WERSJA …` oraz
  `the window decodes by itself (1080p): H.264 …; HEVC 8-bit …; HEVC 10-bit …; AV1 …; VP9 …`; `window: stood still N
  time(s) …` – gdy okno nie odpowiadało dłużej niż 0,2 s. Ostrzeżenie ffmpeg „Last message repeated” po znanym,
  nieszkodliwym komunikacie nie trafia już do logu samo, bez treści.

Clip Snapper 0.2.0-beta – nowy folder `mimban_process_beta_0.2.0`, nowa strona eksportu, karta „Sekwencja”
jak „Klip” (19.12, 18:03), oraz wszystko z niewydanej 0.1.13 (lista zmian od nowa, 15:08; cache, język, teksty, 15:27):
- **Okno eksportu** w trzech kolumnach z paskiem na dole (opis wyżej, „Eksport”). Nowe: eksport kilku zaznaczonych
  sekwencji naraz (zamiast „Ta sekwencja / Wszystkie”), osobny zakres { } każdej sekwencji (wcześniej zakres działał
  tylko przy eksporcie jednej sekwencji), podgląd z paskiem i przyciskami zakresu, opis źródła i pliku wynikowego,
  „Wróć do montażu”. Projekt zapisany z „Wszystkie” ma zaznaczone wszystkie sekwencje.
- **Karta „Sekwencja”** ułożona jak „Klip”: etykieta po lewej, wartość po prawej („Format”, „Rozmiar”, „Dopasuj obraz”,
  „Klatki/s (FPS)”, „Podział kadru”, „Znaczniki”). **Szerokość i wysokość kadru** zawsze widoczne, jak „Pozycja”:
  niebieskie liczby do przeciągania w bok (z `Shift` szybciej, z `Ctrl` wolniej) albo do wpisania; przeciągnięcie to
  jeden krok cofania; rozmiar spoza listy pokazuje „Format: Własny…”.
- **Bezpieczne strefy**: przełącznik i ikony aplikacji, tylko przy kadrze 9:16 (opis wyżej).
- **Puste „Napisy”**: 10 px między przyciskami (było 6).
- **Skaczący obraz** („czasami jak przeklikuję między opcjami to dziwnie przeskakuje klatka na obrazie”): znaleziona
  przyczyna – sprawdzona w kodzie i odtworzona w teście (stan podglądu ustawiony jak po kopii zrobionej w tle); czy
  była jedyna, pokaże dalsza praca. W filmie z rzadkimi klatkami kluczowymi (jak w logu z 19.12: co 3,3 s,
  z kopią 960×540 30 kl./s do przewijania) obraz zatrzymany, który pokazał już dokładną klatkę oryginału, po
  kliknięciu przerysowującym podgląd (np. zakładka „Klip”, która zaznacza klip pod kursorem) pokazywał na 0,2 s klatkę
  kopii – mniejszą i z siatki 30 kl./s, czyli czasem wcześniejszą – a potem znów oryginał. Teraz program pamięta,
  że dokładny obraz tego miejsca już jest na ekranie, i go zostawia; kopia pojawia się tylko przy przesuwaniu kursora.
- **Pliki źródłowe:** program zapamiętuje częstotliwość i kanały dźwięku (z analizy ffmpeg) – dla opisu „Źródło”.
- **Brakujący FFmpeg** (19.12, 22:15: „powinien wyskoczyć taki pop up jak z aktualizacją żeby nie dało się go
  przeoczyć”): okno z pytaniem jak przy nowej wersji (opis wyżej, „Pobierz” albo „Później”); domyślnie zaznaczone
  „Później”, żeby `Enter` niczego nie pobierał.
- **Poprawki po pierwszym uruchomieniu 0.2.0 (19.12, 20:18–20:21):** listy „Format” i „Klatki/s (FPS)” w karcie
  „Sekwencja” dochodziły do krawędzi panelu albo wychodziły poza nią (zrzut użytkownika; w teście przy oknie
  1684 px) – teraz mieszczą się przy każdej szerokości panelu i mają
  wysokość jak w „Klip”; pierwsza pozycja listy klatek to „Auto (…)” (było „Automatycznie (…)”, nie mieściło się).
  Kodowanie: „Karta graficzna, gdy jest dostępna”. Szacunek rozmiaru pod „Bitrate”: duże „Około …” dla pliku (plików),
  który powstanie, zamiast „Szacunek: około … na minutę”. Podpowiedź przy cichym klipie: „„Wyrównaj” podgłośni ten klip
  – w podglądzie i w eksporcie.” Lista zmian w programie: tylko zmiany, które użytkownik odczuje (bez porównań z innymi
  programami i bez drobiazgów porządkowych); test `TestChangelog` odrzuca takie porównania.
- **Cała lista zmian napisana od nowa** według [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) i
  [Common Changelog](https://common-changelog.org/): każda wersja ma datę w formacie RRRR-MM-DD i zmiany w grupach
  w kolejności Common Changelog – „Zmieniono”, „Dodano”, „Usunięto”, „Poprawiono” (EN: Changed, Added, Removed,
  Fixed); jedna zmiana = jedno krótkie zdanie zaczynające się od czasownika (po angielsku w trybie rozkazującym:
  „Add…”, „Fix…”); szczegóły techniczne są tylko w tej instrukcji. Pierwsza wersja ma jednozdaniową notkę
  („Pierwsza wersja beta.”). Wpisy tylko o logu zostały, ale skrócone do jednego zdania.
- **Odstępy w oknie:** między punktami 8 px, nagłówek grupy z odstępem nad sobą, wersje oddzielone linią i odstępem;
  interlinia 1,55. Dotyczy „Opcje” → „Aktualizacje” → „Lista zmian” i pytania o pobranie nowej wersji.
- **Data 0.1.12:** 2026-12-19 (dzień publikacji) zamiast 2026-12-17.
- **Zgodność wstecz:** plik aktualizacji (`update.json`) ma przy każdej wersji grupy (`groups`) i – dla wersji
  0.1.3–0.1.12, które czytają tylko płaską listę – te same zmiany jako zwykłą listę (`pl`, `en`). Starsza wersja pokaże
  więc pytanie o 0.2.0 jak dotąd, bez nagłówków grup. `CHANGELOG.md` w repozytorium: format Common Changelog
  (`## WERSJA - DATA`, `### Changed` …).
- **Limit cache domyślnie 20 GB** zamiast „Bez limitu” (opis działania w części o cache). Wiersz „Limit rozmiaru”
  mówi, co się dzieje po przekroczeniu; gdy same kopie otwartych plików są większe niż limit, karta ostrzega na
  czerwono i mówi, co zrobić.
- **Język programu jako lista** zamiast przycisków – zmieszczą się kolejne języki.
- **„O programie”:** tytuł karty „Mimban Clip Snapper”.
- **Przegląd tekstów (UX writing):** opisy po najechaniu i opisy ustawień mówią, czego dotyczą, co robią i co
  zmieniają, np. „Nadpisywanie: przeciągnięty klip zastępuje to, co leży pod nim (B)” (było „Przeciągany klip ucina
  inne”), „Wróć do całego pliku” (było „Usuń początek i koniec zakresu”), „Sortuj pliki”, „Widok: lista”, opisy pól
  z liczbami (co znaczy 0 i 100, w jakich jednostkach), karta „Panele”: „Program zapamiętuje rozmiary paneli. Żeby je
  zmienić, przeciągnij krawędź między dwoma panelami.”, przycisk „Przywróć domyślne”, karta „Cache”: co w niej jest
  i co daje każde ustawienie. Brakujące tłumaczenie „Opcje” → „Options”.

Clip Snapper 0.1.12-beta – cichy film (17.12: „dałem to na 100% i nadal było za cicho”):
- **Przyczyna.** Film z logu ma około −23 LUFS (zmierzone z dźwięku podglądu; szczyty do −6 dBFS), typowe filmy około
  −14 LUFS – różnica około 9 dB. Program odtwarzał go 1:1, a stary „Wyrównaj” podnosił go tylko o kilka dB (niżej).
- **„Wyrównaj głośność” do −14 LUFS.** Dotąd celem było −16 LUFS i nigdy powyżej poziomu, przy którym najgłośniejsza
  próbka pliku by się przesterowała – w długim nagraniu jeden głośny moment zostawiał cały klip prawie tak cichy jak był.
  Teraz klip dostaje −14 LUFS (najwyżej 400%, +12 dB), a to, co przekroczy pełną skalę, przycisza ogranicznik. W logu:
  `loudness: clip N … LUFS (peak … dBFS) -> volume N%`.
- **Ogranicznik w podglądzie i w eksporcie.** Podgląd: procesor w wątku dźwięku (`mimban-limit`) między miksem ścieżek
  a suwakiem głośności, 3 ms wyprzedzenia, puszczanie 50 ms; eksport: `alimiter` ffmpeg z tymi samymi czasami na końcu
  miksu. Próg 0 dBFS: poniżej pełnej skali nic nie zmieniają (eksport sprawdzony próbka w próbkę), a ten sam sygnał
  podgłośniony o 10 dB daje w obu tę samą głośność. Po zatrzymaniu w logu: `sound: the limiter turned down N ms…`.
- **Pomiar z dźwięku podglądu.** Głośność liczona według ITU-R BS.1770 (filtr K, bloki 400 ms, bramki −70 LUFS i −10 LU)
  z gotowego dźwięku podglądu zamiast ponownego dekodowania filmu; długi plik z próbek rozłożonych po całości – sekundy
  zamiast minut; raz na plik (log z 18.12: każdy plik był mierzony dwa razy, wykład dwa razy naraz). Zgodność z `ebur128`
  ffmpeg do 0,1 LU. Po przygotowaniu pliku w logu: `loudness about … LUFS`.
- **Dekodowanie na karcie graficznej przy kopiach podglądu (log ze słabszego komputera z 18.12: GTX 960, HEVC 10-bit).**
  Pomiar z 0.1.11 („Program sam ustala, czym dekodować”) zostawiał ffmpeg wybór formatu pobieranych klatek z listy;
  ffmpeg wybierał `yuv420p`, którego żadna karta nie oddaje, więc cuda, d3d11va i dxva2 kończyły się błędem
  `Invalid output format yuv420p for hwframe download`, a kopie robił procesor. Teraz format jest podany wprost
  (`nv12` dla 8 bitów; `p010le`, a gdy nie przejdzie – `p016le` dla 10 bitów), a wyniki zapisane przez wcześniejszy
  pomiar (`decoding.json`) są mierzone od nowa. Wynik w logu: `decoding … on this computer: … – preview copies use …`.
- **„1/2” i „1/4” bez zbędnych kopii (logi z 18.12).** Plik, który karta graficzna dekoduje, gra przy tych jakościach
  z oryginału – niższa jakość nie jest powodem do robienia kopii. Dotąd
  nagranie z gry 56 kl./s grało przy „1/2” z kopii 540p w 30 kl./s, choć karta odtwarzała oryginał bez spóźnionej
  klatki, a na słabszym komputerze kopia dwugodzinnego filmu zajęła procesor na 10 minut. Kopia powstaje: gdy oryginał
  nie nadąża (dwa razy po 5 s z ponad 35% klatek spóźnionych – od razu, z komunikatem „Podgląd przechodzi na lżejszą
  kopię…”, zamiast propozycji niższej jakości; po „Przełącz na 1/2” z „Pełnej” też od razu), gdy karta pliku nie
  dekoduje, i jak dotąd do przewijania filmu z klatkami kluczowymi rzadziej niż co 1,2 s. W logu: `… does not keep up
  from the original (N% of the pictures late) – it plays from its preview copy at quality half`.
- **Kopia zamówiona później nie czyta pliku drugi raz.** Dotąd prośba podglądu o kopię uruchamiała całe przygotowanie
  pliku od nowa (sprawdzenie pliku i wpisy w logu dwa razy). W logu: `its preview copy is made now (the preview asked
  for it; the file was read already)`.
- **Podpowiedź przy cichym klipie.** Gdy przy starcie odtwarzania klip pod kursorem gra ciszej niż około −20 LUFS, raz na
  plik: „Ten klip jest cichy” z przyciskiem „Wyrównaj” (wyrównuje wszystkie klipy dźwięku tego pliku; `Ctrl`+`Z`
  cofa).

Clip Snapper 0.1.11-beta – obraz wkrótce po kliknięciu w długim pliku (log z 16.12, FilmCraft 0.21.1):
- **Głośność podglądu domyślnie 100%.** Dotąd 80%, więc film w programie był cichszy niż w odtwarzaczu (log z 17.12:
  po ustawieniu 100% kliknięcie w środek suwaka zostawiło 48–50%). Zapisana wcześniej głośność jest raz ustawiana na
  100%. Poza tym suwakiem dźwięk podglądu idzie bez zmiany poziomu (zmierzone: wyjście = plik). Log przy starcie
  odtwarzania: `sound: preview volume N%, tracks A1 N%…`.
- **Procesy robocze kończą się razem z programem.** ffmpeg (kopie, obraz prosto z filmu, eksport, fale dźwięku)
  i rozpoznawanie mowy należą w Windows do „obiektu zadania” programu: gdy program zostanie zamknięty przez Menedżera
  zadań, przez błąd albo przez nieudaną aktualizację, system kończy je razem z nim. Dotąd zostawały w tle, zajmowały
  procesor i blokowały pliki w folderze cache. Programy, które mają przeżyć zamknięcie (ponowne uruchomienie po
  aktualizacji, Eksplorator, przeglądarka), są uruchamiane poza nim. W logu: `workers: ffmpeg and the speech engines
  end together with the program (job object)`.
- **Bezpieczny zapis projektu.** Projekt, ustawienia, kopia do odzyskania i lista ostatnich projektów: dane
  zrzucane na dysk przed podmianą pliku, ponowne próby przy chwilowo zablokowanym pliku, stary plik nigdy nie jest
  usuwany przed podmianą (dotąd przy nieudanej podmianie pliku `.csnap` program najpierw usuwał stary projekt).
- **Szybciej przy wielu klipach.** Zaznaczenie z partnerami (obraz z dźwiękiem) liczone jednym przejściem po klipach
  zamiast wyszukiwania każdego klipu w całej liście, kilkanaście razy na przerysowanie: „Zaznacz wszystko” przy 600
  klipach 11–36 ms zamiast 50–120 ms. Położenie przełącznika „Montaż | Eksport” mierzone w następnej klatce, a nie
  w środku przerysowania osi czasu: przesunięcie 600 zaznaczonych klipów ok. 75 ms zamiast 140 ms (pomiar bez karty
  graficznej, 2 rdzenie).
- **Porządki w kodzie.** Usunięty nieużywany kod (m.in. martwe liczenie dawnego ustawienia „clipProxyMode”, które od
  3.0.2 nic nie zmieniało), zdublowane wpisy tłumaczenia; angielskie komunikaty o dodawaniu plików odsyłają do
  przycisku „Add files” (było „Add”).
- **Obraz prosto z filmu (bez czekania na kopię).** Plik, którego okno nie odtwarza samo (HEVC na komputerze bez rozszerzenia Windows, MKV, AVI…), był dotąd odtwarzany tylko tam, gdzie powstała już jego kopia podglądu; w innych miejscach podgląd czekał. Teraz ffmpeg programu dekoduje oryginał od miejsca kursora i podaje klatki do okna na bieżąco (surowe piksele YUV 4:2:0 przez połączenie lokalne, `/media/<id>/live`). Pomiar na tym samym materiale (HEVC 10-bit 1080p): dekodowanie samo jest kilka razy szybsze niż odtwarzanie, więc obraz nadąża także tam, gdzie kopia powstaje wolno. Okno nie wymaga żadnych rozszerzeń.
- **„Źródło” prosto z filmu.** Plik bez gotowej kopii pokazywał w „Źródle” tylko „Przygotowuję płynny podgląd… N%” – do złożenia całej kopii. Teraz obraz jest od razu (płótno nad odtwarzaczem, osobny port lokalny, żeby nie zajmować połączeń ścieżek), dźwięk z dźwięku podglądu, czas według zegara dźwięku; zakres, klatka po klatce i `Home` / `End` działają jak dotąd. Gdy kopia powstanie, odtwarzacz przejmuje plik w tym samym miejscu.
- **Gotowe klatki w miejscu kursora.** Gdy kursor stoi, dekodowanie zatrzymuje się kilka dziesiątych sekundy za kursorem i czeka (ffmpeg nie zajmuje wtedy procesora). „Odtwórz”, wznowienie po pauzie i następna klatka nie czekają na nowy start ffmpeg i dekodowanie od klatki kluczowej. W jakości „Pełna” w pauzie po pierwszym obrazie przychodzi ten sam kadr w pełnym rozmiarze.
- **Log obrazu prosto z filmu.** `played straight from the film: N pictures WxH from T s (… of the film given in … s), the first one after N ms, decoded on the processor|graphics card (…)`; co minutę: `pictures straight from the film in the last minute: N of a standing film (… ms each on average, the longest … ms), N keyframes while the cursor moved`; w oknie co 30 s: starty odtwarzania z czasem do pierwszego obrazu (mediana i najdłuższy), klatki spóźnione, ponowne starty dla nadrobienia.
- **Kawałki kopii podglądu po około 2 s zamiast 30 s.** Kawałek da się pokazać dopiero, gdy jest zapisany w całości. Na komputerze, który przelicza film HEVC 10-bit 1080p sześć razy szybciej, niż film trwa (log z 16.12: 5 s na kawałek), każde kliknięcie w nowe miejsce oznaczało 5–9 s bez obrazu. Pomiar: 85–90% tej pracy to dekodowanie HEVC, więc samego przeliczania nie da się tam wyraźnie przyspieszyć; krótki kawałek jest gotowy po ułamku sekundy pracy. Klatki kawałków okno pobiera po 150 naraz, a stan kopii jest ogłaszany najwyżej kilka razy na sekundę. Kawałki półminutowe z 0.1.9 i 0.1.10 (`…_e5s…`) są usuwane.
- **Miniatury na osi czasu na końcu kolejki.** Skoki po filmie dla miniatur (w logu 212 s obok kopii podglądu) idą z priorytetem bezczynności: biorą procesor tylko wtedy, gdy kopia podglądu go nie potrzebuje. Kolejność pracy jak w FilmCraft: obraz na ekranie, potem odtwarzanie, miniatury na końcu.
- **Program sam ustala, czym dekodować.** Przy pierwszym pliku danego rodzaju (kodek, 8 albo 10 bitów, rozmiar) dekoduje 96 klatek procesorem i przez każdy interfejs karty graficznej (w Windows: d3d11va, cuda, dxva2, qsv) i zapamiętuje najszybszy sposób (`decoding.json` w folderze pamięci podręcznej). Karta jest wybierana, gdy jest szybsza co najmniej o 15%. Wcześniej program prosił ffmpeg o „auto” i nie wiedział, czy karta przejęła pracę – ffmpeg wraca do procesora bez komunikatu. Wpis w logu: `decoding hevc|10-bit|1080 … on this computer: processor N frames a second (X times the speed of the film); graphics card through … – preview copies use …`.
- **Szerszy log.** Dla każdego pliku: `picture: … | sound: … | file: N MB` (profil, format pikseli, przepływność, kanały dźwięku). Dla kopii: `preview copy: N piece(s) from K in T s – X times the speed of the film`, `the place asked for (T s of the film) can be played N ms after it was asked for`. Co 20 s pracy w tle: `processor N% busy … file(s) being prepared`. Wywołania `/api/media/want` nie są już zapisywane (zajmowały większość logu).

Clip Snapper 0.1.10-beta – kilka plików naraz na słabszym komputerze (log z 16.12: drugi odcinek czekał 5 min 50 s):
- **Kolejka kopii podglądu między plikami.** Plik widoczny w podglądzie dostaje następny kawałek kopii od razu, a kopia
  innego pliku ustępuje po kawałku, który właśnie robi (w logu: „gives way to …”). Nowy plik dostaje pierwszy kawałek
  przed resztą innych plików. Składanie kawałków w jeden plik nie wstrzymuje już kopii następnego pliku. Dotąd na
  komputerze z mniej niż 12 wątkami kopia drugiego pliku zaczynała się dopiero po całej kopii pierwszego.
- **„Pełna” bez kodowania na karcie graficznej.** Kopia pełna nie powstaje; odtwarzanie z kopii podglądu, w pauzie
  klatka z filmu w pełnej rozdzielczości (opis w części „Podgląd”). Zatrzymany obraz przed kopią podglądu też jest
  przy „Pełnej” w pełnym rozmiarze.
- **Kopia pełna w tle.** Na komputerze z kodowaniem na karcie kopia pełna ma własną kolejkę (jedna naraz) i niski
  priorytet; nie zajmuje już miejsca kopii podglądu.
- Log: „full-size picture(s) of a standing film read from the file” (co 30 s, czasy odczytu), „no full copy on this
  computer”, „preview copy: gives way to …”.

Clip Snapper 0.1.9-beta – praca na słabszym komputerze, lista plików rozpoznawania mowy:
- **Kopia podglądu w kawałkach.** Długi plik, którego okno nie dekoduje samo, dostaje kopię w kawałkach po około 30 s (`…_e5s00000.mp4`, `…_e5s00001.mp4`…), od miejsca kursora; każdy gotowy kawałek jest od razu odtwarzany. Wcześniej kopia była jednym plikiem, czytelnym dopiero po zapisaniu do końca – dlatego podgląd był pusty także w „1/2” (to ta sama kopia), dla 57-minutowego odcinka blisko 10 minut (log z 15.12). Na końcu kawałki są składane w zwykły plik kopii bez ponownego kodowania, a dźwięk kopii pochodzi z dźwięku podglądu. Gdy przygotowanie w kawałkach się nie uda, kopia powstaje po staremu.
- **Zatrzymany obraz przed kopią podglądu.** Miejsce filmu, którego kawałek kopii jeszcze nie powstał, pokazuje obraz spod kursora odczytany z filmu.
- **Kopia pełna usuniętego pliku nie rusza.** Błąd z 0.1.8-beta: kopia w pełnej jakości czekała na kopię podglądu, a gdy plik usunięto z projektu, zaczynała powstawać i trwała do zamknięcia programu. W logu z 15.12 taka kopia 145-minutowego filmu zajmowała procesor przez 13 minut, a kopia podglądu następnego pliku trwała przez to 590 s.
- **Kopia pełna tylko przy jakości „Pełna”.** Po zmianie jakości podglądu na „1/2” albo „1/4” (także automatycznej) kopie pełne w przygotowaniu są zatrzymywane; po powrocie do „Pełnej” powstają od nowa.
- **Nowy plik jest odczytywany od razu.** Wcześniej na komputerze z mniej niż 12 wątkami jeden plik był przygotowywany w całości, zanim program odczytał następny (w logu: 16 s, 52 s i 94 s czekania na samo rozpoznanie pliku). Teraz odczyt, miniatury i dźwięk idą od razu, a po kolei powstają tylko kopie.
- **Wykres dźwięku z dźwięku podglądu.** Dźwięk pliku jest dekodowany raz zamiast dwa razy (w logu drugie dekodowanie odcinka trwało 82 s).
- **Lista plików rozpoznawania mowy.** Okno „Rozpoznaj mowę” przed pierwszym pobraniem i „Opcje” → „Rozpoznawanie mowy” pokazują listę z rozmiarami i polami wyboru; oba modele można pobrać za jednym razem. Wcześniej pierwsze pobranie obejmowało jeden model, a drugi trzeba było pobierać osobno.
- Log: `preview copy in pieces: N of F frames`, `the first piece is ready after N s`, `all N pieces made in N s`, `pieces joined in N s`; `timeline: N wheel step(s)…` (opóźnienie osi czasu względem kółka myszy, gdy przekracza 50 ms), `preview: N picture(s) read from the film…` (czas odczytu zatrzymanego obrazu), `full copy stopped`.

Clip Snapper 0.1.8-beta – płynne cięcia w podglądzie, napisy z plików .txt, szacowany rozmiar, głośność podglądu 5.1:
- **Podgląd na cięciach.** Obraz następnego klipu jest przygotowany przed cięciem i pojawia się bez przestoju. Wcześniej po cięciu w tym samym pliku obraz stał od 0,1 do 0,5 s (program uznawał skok w pliku za opóźnienie dekodera i czekał na następną klatkę kluczową); przez te przestoje pojawiał się też komunikat „Podgląd nie nadąża”.
- **Pliki MP4 z uszkodzoną strukturą** (na przykład z danymi dopisanymi za końcem filmu) są odtwarzane z oryginału od razu po dodaniu. Wcześniej taki plik czekał na kopię podglądu – dwugodzinny film ponad 4 minuty.
- **Kopie.** Kopia w pełnej jakości zaczyna powstawać po kopii podglądu, a nie równocześnie z nią. Plik, którego okno nie odczyta samo, dostaje kopię podglądu od razu po dodaniu. Miniatury i fala dźwięku tego samego pliku nie powstają już dwa razy naraz.
- **Napisy z plików tekstowych.** „Wczytaj napisy z pliku” (dawniej „Wczytaj .srt”) przyjmuje też pliki .txt i .sub w formatach MicroDVD, MPL2 i TMPlayer oraz plik .txt z zapisem SRT.
- **Szacowany rozmiar przy automatycznym bitrate.** Strona „Eksport” podaje szacunek na minutę, dla każdego pliku i łączny; szacunek poprawia się po każdym eksporcie z automatycznym bitrate.
- **„Napisy” → „Wygląd”.** Etykieta „Kolor wyróżnienia” nie nachodzi na pole koloru (kolumna etykiet rozszerza się do najdłuższej etykiety w wierszu), a nazwa wybranej pozycji listy kończy się przed strzałką.
- **Głośność podglądu plików 5.1.** Dźwięk wielokanałowy jest sprowadzany do stereo tak samo jak w eksporcie i w odtwarzaczach. Wcześniej podgląd takiego pliku był o 7,7 dB cichszy (ffmpeg przy zapisie wprost do liczb 16-bitowych skaluje miks w dół). Plik dźwięku podglądu ma nową nazwę `…_pcm2.raw` i powstaje od nowa przy pierwszym otwarciu projektu (kilka sekund na plik); stary plik `…_pcm.raw` program wtedy usuwa. Ta sama poprawka obejmuje eksport klipów ze zmienną prędkością, który korzysta z tego pliku.
- **Obraz z pliku graficznego idzie za ramką** w trakcie przeciągania na podglądzie. Wcześniej przesuwała się sama ramka, a obraz przeskakiwał po puszczeniu przycisku myszy.
- **Suwak głośności ścieżki** przeciągany myszą zatrzymuje się na 100% (od 93% do 107%). Wcześniej jeden piksel suwaka odpowiadał około 2% i trafienie w 100% było trudne.
- **„Na razie 1/2, kopia pełna N%”** obok listy „Jakość podglądu”: widać, że przy jakości „Pełna” obraz pochodzi jeszcze z kopii o połowie wysokości, i ile brakuje do kopii w pełnej jakości. Wcześniej mówił o tym tylko jednorazowy komunikat.
- Log: przy odtwarzaniu wpis „playback, last 5 s” podaje liczbę cięć i to, po ilu z nich obraz się spóźnił.
- **Start po przejściu w inne miejsce filmu z rzadkimi klatkami kluczowymi** (jakość „Pełna”): odtwarzanie rusza od
  razu z kopii podglądu, a oryginał przejmuje obraz, gdy jest gotowy. Wcześniej przez pierwsze sekundy po
  kliknięciu na osi czasu i starcie obraz się zacinał (log z 14.12: film z klatką kluczową średnio co 4,6 s).
- **Log odtwarzania** (czat 2): wpis „playback” obejmuje 5 s odtwarzania – wcześniej 5 s zegara, razem z pauzami,
  więc liczba narysowanych obrazów wyglądała na zacinanie. Spóźnienia w pierwszych 2 s po starcie albo po przejściu
  w inne miejsce są podane osobno i nie wywołują komunikatu „Podgląd nie nadąża”. Nowe informacje we wpisie: start
  z kopii i czas przejęcia przez oryginał, dźwięk pominięty, gdy strona była zbyt zajęta, żeby go podać na czas.
  Czas, gdy okno programu jest w tle, nie liczy się już jako czekanie na obraz (log z 13.12: „57.0 s”); przejście
  okna w tło i z powrotem jest w logu. W trybie debugowania przejazd myszą po pasku menu to jeden wiersz `act menus`
  zamiast pary wierszy na każde menu.

Clip Snapper 0.1.7-beta – ostrzejszy podgląd:
- Podgląd jest ostrzejszy, gdy obraz widać mniejszy niż w pliku (na przykład film 1920 px w podglądzie o szerokości 1100 px). Wcześniej program brał wtedy głównie pomniejszoną o połowę kopię klatki i ją rozciągał. Eksportu to nie dotyczyło.
- Pole „Upuść, żeby dodać” ma kolory programu zamiast zielonego tła.
- Lista „Mieszanie” jest nieczynna, gdy klip leży na najniższej ścieżce wideo – pod nim nie ma obrazu, z którym mógłby się zmieszać.
- W oknie „Rozpoznawanie mowy” pole „Drugi język” jest ukryte, dopóki nie zaznaczysz „W nagraniu występuje drugi język”.
- Opisy na liście zmian są napisane od nowa.

Clip Snapper 0.1.6-beta – prędkość w czasie, mieszanie warstw, usuwanie ciszy, rozdziały, bezpieczne strefy:
- **Prędkość zmienna w czasie.** W panelu klatek kluczowych (`K`) jest wiersz „Prędkość %” (25–400). Klatki ustawiają prędkość w danej chwili, między nimi zmienia się płynnie; długość klipu na osi czasu idzie za prędkością, a połączony dźwięk razem z obrazem. Dźwięk zmienia przy tym wysokość jak przewijana taśma – w podglądzie i w eksporcie tak samo. Pole „Prędkość” we „Właściwościach” pokazuje wtedy średnią i jest nieaktywne; „Resetuj” usuwa klatki prędkości.
- **Mieszanie warstw.** „Klip” → „Krycie i zanikanie” → „Mieszanie”: Zwykłe, Mnożenie, Ekran, Nakładka – jak obraz klipu łączy się z tym, co leży pod nim. Krycie i zanikanie działają razem z mieszaniem.
- **Usuń ciszę** („Edycja”): program szuka cichych miejsc w dźwięku sekwencji (próg w dB, najkrótsza przerwa, margines na brzegach), pokazuje listę z czasami, a Ty wybierasz, które przerwy znikną. Reszta się dosuwa; jedno cofnięcie przywraca wszystko.
- **Znaczniki z nazwami i rozdziały.** „Sekwencja” → „Znaczniki”: lista znaczników z polem nazwy; „Kopiuj rozdziały” kopiuje do schowka listę „czas nazwa” do opisu filmu (z wierszem 0:00, gdy go brakuje). YouTube chce co najmniej 3 rozdziałów, każdy od 10 s – program o tym przypomina.
- **Bezpieczne strefy.** „Sekwencja” → „Kadr” → „Bezpieczne strefy” (przy kadrze pionowym 9:16): TikTok, Instagram Reels, YouTube Shorts albo wszystkie naraz – czerwone pola pokazują w podglądzie, co zasłoni interfejs aplikacji. Wartości są przybliżone (aplikacje zmieniają interfejs); nie trafiają do eksportu.
- Przed przeniesieniem cache na inny dysk program sprawdza, czy jest tam dość miejsca.
- Opis przy wyborze języka nie mówi już o „wszystkich programach Mimban”.
- Okno programu otwiera się tam, gdzie je zostawiono: ten sam rozmiar, to samo miejsce, zmaksymalizowane, jeśli takie było. Gdy ekranu, na którym stało, już nie ma, otwiera się na środku.
- „Szukaj aktualizacji” od razu pokazuje „Sprawdzam…”, a przycisk czeka na odpowiedź.
- Z „Opcje” → „Aktualizacje” zniknął wybór „Wersje” (Stabilne / Testowe) – na razie jest jedna linia wersji.

Clip Snapper 0.1.5-beta – cache w wybranym folderze:
- „Opcje” → „Cache” → „Zmień folder”: wybierasz folder (na przykład na innym dysku), program pyta i przenosi tam cały cache. Zakłada w nim własny folder `ClipSnapper-cache`, więc „Wyczyść” nigdy nie rusza Twoich plików. „Folder domyślny” przenosi cache z powrotem obok programu.
- Przenoszenie pokazuje postęp. Nie zaczyna się w czasie eksportu, rozpoznawania mowy ani przygotowania plików. Gdy się nie uda, cache zostaje w starym miejscu.
- Dane okna przechodzą do nowego folderu przy następnym uruchomieniu, wtedy też znika stary folder.
- Gdy wybrany folder jest niedostępny (odłączony dysk), program pracuje w folderze domyślnym i mówi o tym; wybór zostaje.
- Lista zmian w „Opcje” → „Aktualizacje” zmienia język od razu po zmianie języka programu (zostawała w języku, w którym program się uruchomił).

Clip Snapper 0.1.4-beta – aktualizacje mówią, co się dzieje:
- Gdy po uruchomieniu jest nowsza wersja, program pyta „Pobrać ją teraz?” i pokazuje listę zmian. „Pobierz” pobiera
  ją od razu, „Później” pyta ponownie przy następnym uruchomieniu, „Pomiń tę wersję” nie pyta już o tę wersję
  (nadal jest w „Opcje” → „Aktualizacje”). Pytanie wyłącza „Powiadamiaj o nowej wersji”.
- „Szukaj aktualizacji” zawsze odpowiada – w karcie i w powiadomieniu: „Masz najnowszą wersję.”, „Jest nowa wersja X.”
  albo opis błędu.

Clip Snapper 0.1.3-beta – lista zmian i pytanie o ponowne uruchomienie:
- Gdy nowa wersja się pobierze, program pyta: „Uruchom ponownie” albo „Później”. Ponowne uruchomienie zamyka
  program tak jak zwykle (pyta o niezapisane zmiany), podmienia plik i uruchamia nową wersję. Po „Później”
  wersja instaluje się przy zamknięciu, a w „Opcje” → „Aktualizacje” jest przycisk „Uruchom ponownie”.
- „Opcje” → „Aktualizacje” ma kartę „Lista zmian”: na górze wersje, których jeszcze nie masz (oznaczone „Nowa”),
  niżej historia zainstalowanego programu. Opisy są w języku programu.
- Lista ma jedno źródło, `clipsnapper/changelog.json`. Z niego powstają też `CHANGELOG.md` w repozytorium
  i opis nowej wersji w `update.json` (`tools/release.sh`). Nowa wersja = nowa pozycja na górze tego pliku.

Clip Snapper 0.1.2-beta – program sam pobiera ffmpeg:
- Gdy obok programu nie ma `bin\ffmpeg.exe` (ani ffmpeg w systemie), u góry okna pojawia się pasek z przyciskiem
  „Pobierz (114 MB)”. Program pobiera FFmpeg 9.1 (wydanie „essentials” z gyan.dev, kopia na GitHubie), sprawdza
  sumę SHA-256 i rozpakowuje do `bin\` tylko `ffmpeg.exe` i licencję. Pobieranie można anulować i wznowić.
  Nic nie pobiera się bez kliknięcia. Gdy ffmpeg już jest, nic się nie zmienia.
- Do uruchomienia wystarcza więc sam `ClipSnapper.exe`.

Clip Snapper 0.1.1-beta – aktualizacje z sieci:
- Program zna adres nowych wersji (repozytorium `github.com/Moskito1116/mimban`). Kilka sekund po uruchomieniu
  sprawdza, czy jest nowsza wersja, i pokazuje powiadomienie. Pobranie: „Opcje” → „Aktualizacje” → „Pobierz”
  albo samo, gdy włączysz „Aktualizuj automatycznie”. Nowy plik zastępuje program przy zamknięciu, poprzedni
  zostaje w `update\`. Sprawdzanie wyłączysz, wyłączając „Powiadamiaj o nowej wersji” i „Aktualizuj automatycznie”.
- Nowa wersja trafia do repozytorium jako `ClipSnapper.exe` i `update.json` (tworzy je `tools/release.sh`).
  Po publikacji program może ją zobaczyć z kilkuminutowym opóźnieniem.

07.12.2026 – nowe oznaczenie: wydanie „v9” nazywa się teraz **beta_0.1.0**, a program ma wersję **0.1.0-beta**
(to dotychczasowy Clip Snapper 6.4.0 – działanie bez zmian). Folder programu: `mimban_process_beta_0.1.0`.
Numery 6.x i starsze niżej to historia sprzed zmiany oznaczenia.

07.12.2026: z folderu, ze źródeł i z tej instrukcji usunięte Audio Batch Processor i Video Batch Processor
(pliki programów przeniesione do `archiwalne`).

Clip Snapper 6.4.0 (uwagi z 07.12 03:25 i 14 funkcji ułatwiających pracę, w jednym wydaniu):
- **Klatki kluczowe pokazują tę samą liczbę co „Właściwości”** (skala w procentach, pozycja w pikselach, krycie
  i głośność w procentach). Gdy wartość ma klatki, pole we „Właściwościach” pokazuje wartość pod kursorem, a jej
  zmiana ustawia klatkę w tym miejscu. Przy polach „Pozycja”, „Skala”, „Krycie” i „Głośność” jest romb: dodaje albo
  usuwa klatkę pod kursorem bez otwierania panelu. Wartość bez klatek działa jak dotąd.
- **Wiele klatek naraz:** `Ctrl` albo `Shift` + klik, albo ramka narysowana myszą na torach. Zaznaczone klatki
  przesuwają się razem (myszą albo strzałkami, `Shift` = 10 klatek), `Delete` usuwa je, `Ctrl`+`C` / `Ctrl`+`X` /
  `Ctrl`+`V` kopiuje, wycina i wkleja w miejscu kursora (także na inny klip), `Ctrl`+`A` zaznacza wszystkie.
  Kursor w panelu klatek przesuwa się teraz po jego podziałce albo kliknięciem w tor.
- **Rodzaj ruchu do następnej klatki:** lista „Równo / Łagodnie / Łagodny start / Łagodny koniec / Bez przejścia”
  (ostatnie = wartość skacze dopiero na następnej klatce; romb jest wtedy kwadratem). `[` i `]` przenoszą kursor na
  poprzednią i następną klatkę zaznaczonego klipu, także przy zamkniętym panelu.
- **Rozpoznawanie mowy:** drugi język to teraz przełącznik „W nagraniu występuje drugi język”; lista języków
  pojawia się po jego włączeniu.
- **Zakładka „Napisy”:** bez menu z trzema kropkami. Pliki .srt mają dwa przyciski z ikoną, „Zamień” rozwija się
  przyciskiem przy polu „Szukaj”. Kilka napisów zaznacza się `Ctrl` / `Shift` + klik (albo `Ctrl`+`A`): pojawia się
  pasek z kolorem, przesunięciem w czasie, przeniesieniem na inną ścieżkę napisów i usuwaniem – dla wszystkich
  zaznaczonych. Pod listą „Mówcy i długie napisy”: imię mówcy zmienia się w jednym polu we wszystkich napisach
  zaczynających się od „Imię: ”, a „Podziel dłuższe” tnie napisy dłuższe niż podana liczba znaków (między słowami,
  z czasem słów). W „Wyglądzie”: „Zapisany styl” – własne style napisów do ponownego użycia. Czas napisu ma czcionkę
  programu (pola rysowały się czcionką systemową).
- **Napisy – „Podświetlenie słowa z tłem”** (lista „Słowa” w „Wyglądzie”): wypowiadane słowo zmienia kolor
  („Kolor wyróżnienia”) i jako jedyne dostaje tło w kolorze z pola „Tło słowa”. W eksporcie tło jest prostokątem
  wokół liter słowa, tak jak w podglądzie.
- **Blokada ścieżki** (menu ścieżki → „Zablokuj ścieżkę”; kłódka przy nazwie odblokowuje): klipów zablokowanej
  ścieżki nie da się zaznaczyć, przesunąć, przeciąć ani usunąć i nic na nią nie trafia.
- **Klip:** „Wklej właściwości” (`Ctrl`+`Alt`+`V`) przenosi ze skopiowanego klipu ułożenie, obrót, kadrowanie, krycie,
  zanikanie, kolor, głośność i klatki kluczowe; „Podmień plik” (`Ctrl`+`Alt`+`R`) podkłada pod klip plik wybrany
  w „Plikach roboczych” – cięcia, miejsce i wygląd zostają; „Stopklatka w miejscu kursora” (`Shift`+`F`) zapisuje
  klatkę jako JPG w folderze eksportu i kładzie ją nad klipem na 5 s (dźwięk gra dalej).
- **Oś czasu:** `Shift`+`\` powiększa do zaznaczonych klipów (`\` – cała sekwencja; oba też w menu „Widok”).
- **Eksport części sekwencji:** `I` i `O` przy podglądzie sekwencji ustawiają zakres (żółty pas na podziałce), `X` go
  usuwa. „Jeden plik” eksportuje wtedy tylko zakres; strona „Eksport” to pokazuje i ma „Usuń zakres”.
- **Własne skróty:** „Opcje” → „Skróty” – kliknij skrót i naciśnij nowe klawisze. Skróty systemowe (`Ctrl`+`Z`,
  `Ctrl`+`C`, `Spacja`, strzałki, `Delete`…) są stałe. Podpowiedzi i „Pomoc” pokazują nadal skróty domyślne.
- **„Opcje” → „Wygląd” → „Pasek narzędzi osi czasu”:** lista w ramce z nazwami kolumn, wiersze przeciąga się za
  uchwyt (strzałki zostały dla klawiatury).
- **Ostatnie projekty** są też na pustej stronie startowej, pod „Dodaj pliki” (lista w menu „Plik” była od 2.0).
- Ikona narzędzia „Tnij”: żyletka ze ściętymi rogami. Klip przesuwany w lewo na początku sekwencji nie zapisuje już
  kroków „o 0 klatek”.
- Ograniczenia: przeciąganie obrazu w podglądzie zmienia nadal położenie całego klipu (wszystkie klatki razem), nie
  klatkę pod kursorem; własne skróty nie zmieniają tekstów podpowiedzi; stopklatka jest osobnym plikiem JPG – po
  jego usunięciu z dysku klip zostanie bez obrazu; blokada dotyczy ścieżek wideo i audio (napisy edytuje się w panelu).

Clip Snapper 6.3.0 (uwagi z 07.12 w jednym wydaniu):
- **Klatki kluczowe:** wartość w wierszu zmienia się przeciągnięciem w lewo albo w prawo, jak inne wartości programu
  (`Shift` szybciej, `Ctrl` dokładniej; kliknięcie bez ruchu = wpisywanie). Kosz w wierszu usuwa wszystkie klatki tej
  wartości. Uchwyt u góry panelu zmienia wysokość wierszy, uchwyt przy kolumnie nazw – jej szerokość; oba rozmiary są
  pamiętane. Klip, który ma klatki, ma na osi czasu mały romb przy prawej krawędzi.
- **Przycisk „Ścieżki”** zmienia już wysokość także przy wielu ścieżkach (małe < średnie < duże; gdy się nie mieszczą,
  oś czasu się przewija) i nie rusza ręcznie ustawionej wysokości panelu osi czasu.
- **Postęp rozpoznawania mowy** pokazuje jedną liczbę, tę samą co pasek: „Krok 2 z 2: Rozpoznawanie mowy i mówców
  45%” (gdy oba idą równocześnie, liczy się wolniejsze). Zanim model zacznie pracę: „Wczytywanie modelu”, pasek bez
  wartości.
- **Nagranie w dwóch językach:** w oknie „Rozpoznaj mowę” pole „Drugi język w nagraniu” (domyślnie „Nie ma”). Po jego
  wybraniu program rozpoznaje mowę dwa razy i przy każdym napisie zostawia ten przebieg, którego model był pewniejszy,
  więc komentarz po angielsku zostaje po angielsku. Trwa to około dwa razy dłużej. Bez tego pola wszystko jest
  zapisywane w języku nagrania, jak dotąd.
- **Słowa napisu na osi czasu:** „Słowa i czasy” przy napisie (ze strzałką zwinięte / rozwinięte) pokazuje słowa także
  na osi czasu w miejscu napisu i powiększa oś do tego napisu. Krawędź słowa można przeciągnąć albo przesunąć
  strzałkami o klatkę; koniec poprzedniego słowa idzie razem z nią. Zwinięcie przywraca poprzednie powiększenie.
- **Zakładka „Napisy”:** nad listą zostały „Dodaj napis”, „Rozpoznaj mowę” i menu z trzema kropkami („Wczytaj .srt”,
  „Zapisz .srt”, „Zamień tekst”, „Przesuń wszystkie w czasie”). Przyciski wiersza (podziel, połącz, usuń) widać
  w zaznaczonym napisie i pod myszą. Kolor napisu to małe kółko; powrót do koloru ścieżki ma własny przycisk „Kolor
  ścieżki”, widoczny tylko gdy napis ma własny kolor.
- **Teksty programu** przejrzane w całości: 56 komunikatów i opisów skróconych albo napisanych prościej (bez nazw
  technicznych, bez zdań o tym, co widać obok, jedno „Szczegóły są w logach.”).
- Ograniczenia: próg wyboru języka przy dwóch przebiegach jest dobrany na oko – decyzje przy każdym napisie są w logu
  (`language of …`); słowa na osi czasu pokazują jeden napis naraz.

Clip Snapper 6.2.0 (klatki kluczowe):
- **Panel „Klatki kluczowe”** pod osią czasu (przycisk z rombem na pasku osi albo `K`). Pokazuje zaznaczony klip
  rozciągnięty na całą szerokość: wiersze „Skala %”, „Pozycja X %”, „Pozycja Y %”, „Krycie %” i – dla dźwięku albo
  dźwięku połączonego z obrazem – „Głośność %”.
- **Wartości działają na to, co klip ma bez klatek:** skala 100 = jego rozmiar, pozycja 0 = jego miejsce (procent
  kadru), krycie 100 i głośność 100 = jego ustawienia. Przed pierwszą klatką obowiązuje jej wartość, po ostatniej –
  ostatnia.
- **Ustawianie:** wpisz wartość w polu (`Enter`) – powstaje klatka w miejscu kursora; romb w wierszu dodaje albo
  usuwa klatkę; strzałki obok przenoszą kursor do poprzedniej i następnej. Romb na torze można przeciągnąć,
  przesunąć strzałkami o jedną klatkę obrazu, usunąć (`Delete` albo dwuklik). „Łagodnie” daje miękki start i koniec
  ruchu od klatki pod kursorem. Powiększenie torów: przyciski lupy albo `Alt` + kółko.
- **Podgląd i eksport** liczą wartości tym samym wzorem. Cięcie i skracanie klipu zostawia klatki w tych samych
  chwilach filmu.
- **Pliki robocze:** ramka przeciągnięta od pustego miejsca listy zaznacza pliki, których dotknie (z `Ctrl` dodaje
  do zaznaczonych).
- Ograniczenia: zmiana prędkości klipu przesuwa jego klatki w czasie; ramka tekstowa powiększana klatkami jest
  w podglądzie mniej ostra niż w eksporcie.

Clip Snapper 6.1.0 (napisy):
- **Rozpoznawanie mowy pokazuje, gdzie jest i ile zostało:** „Krok 2 z 2: Rozpoznawanie mowy 45%, mówców 60%”,
  pod spodem „Trwa 2:13, zostało około 3 min”. Pasek pokazuje postęp całego zadania. Czas do końca wynika z postępu,
  a na samym początku z szybkości poprzednich uruchomień na tym komputerze (`speech\rates.json`).
- **Mówcy są rozpoznawani równocześnie z mową** (mowa na karcie graficznej, mówcy na procesorze), a nie po niej.
  Bez karty NVIDIA kolejność zostaje jak dotąd (trzy kroki).
- **Kolor mówcy to kolor jego ścieżki** („Wygląd” → „Kolor”), a nie własny kolor każdego napisu, który zasłaniał
  kolor ścieżki. Zmiana koloru ścieżki obejmuje też napisy, które wszystkie miały ten sam własny kolor.
- **Tło napisów ma ustawienia:** obrys (grubość, kolor), cień (krycie, rozmycie, odległość, kolor), pole (krycie,
  margines, kolor). Wartości w procentach rozmiaru tekstu; podgląd i eksport rysują to samo.
- **Słowa:** oprócz „Słowo po słowie” są „Słowo po słowie od środka” (widać tylko słowa już wypowiedziane, wiersz
  rośnie wokół środka) i „Jedno słowo naraz”.
- **„Słowa i czasy”** pod tekstem zaznaczonego napisu: początek i koniec każdego słowa można wpisać, gwiazdka wyróżnia
  słowo kolorem wyróżnienia (także bez trybu słów), klik w słowo przenosi tam kursor, „Rozłóż równo” wraca do równych
  czasów.
- **Napis zaznaczony na osi czasu** jest zaznaczany na liście napisów (lista przełącza ścieżkę i przewija się do niego).
- **Pętla jednego słowa** („zbyt zbyt zbyt zbyt…”) jest skracana do jednego słowa, tak jak wcześniej powtarzane zdanie.
- **Klik w krawędź klipu nie przycina go** do kursora (przycięcie zaczyna się dopiero od przeciągnięcia).
- **Log podaje sprzęt:** procesor, pamięć, karty graficzne z pamięcią i wersją sterownika, ekran, wolne miejsce na dysku.
- Dźwięk podglądu tego samego pliku nie jest już przygotowywany dwa razy naraz (ostrzeżenie „being used by another
  process” w logu).

Clip Snapper 6.0.0 (folder `mimban_process_v9`; Audio i Video Batch Processor bez zmian względem v8):
- **Ustawienia okna są pamiętane między uruchomieniami** (rozwinięte sekcje, pasek narzędzi, widok listy plików,
  szybkość podpowiedzi, model i język rozpoznawania mowy, sposób oznaczania mówców). Wcześniej ginęły przy każdym
  starcie programu. Leżą w `%LOCALAPPDATA%\ClipSnapper\ui-store.json`.
- **Cofanie:** `Ctrl`+`Z` działa także zaraz po wyborze z listy rozwijanej i z pola wyszukiwania; do historii weszły
  foldery plików roboczych (nowy, zmiana nazwy, usunięcie, przeniesienie pliku) i usunięcie tabeli LUT z projektu.
- **Pliki robocze:** zaznaczanie kilku plików (`Ctrl` + klik, `Shift` + klik) – usuwanie (`Delete`, „×”, menu)
  i przenoszenie do folderu razem; folder ma ramkę, pusty pokazuje „Pusty folder – przeciągnij tu pliki”; zmiana
  nazwy folderu (ołówek albo menu); menu pod prawym przyciskiem także na folderze i na pustym miejscu listy
  („Nowy folder”, „Dodaj pliki”, „Zmień nazwę folderu”, „Usuń folder”); wyszukiwanie pokazuje „Znaleziono: N z M”.
- **Rozpoznawanie mowy:** koniec z jednym zdaniem powtarzanym do końca filmu (silnik bez przenoszenia kontekstu
  między fragmentami + odrzucanie zdania powtórzonego trzy razy z rzędu); mówcy: domyślnie każdy na własnej ścieżce
  napisów (do 6, z kolorem), głosy z kilkoma słowami dołączane do sąsiedniego mówcy, numeracja od najwięcej mówiącego.
- **Eksport:** ustawienia w czterech zwijanych grupach („Co eksportować”, „Preset”, „Format, obraz i dźwięk”,
  „Jakość i rozmiar pliku”); **własne presety** („Zapisz jako własny”, grupa „Własne” na liście, „Usuń ten preset”);
  wszystkie podpisy pod polami w jednym rozmiarze i kolorze.
- **Teksty:** „Utnij: Przed kursorem / Za kursorem” (zamiast „Przytnij do kursora: Początek / Koniec”),
  „Klatki na sekundę (FPS)”.
- Drobne: dźwięk podglądu pliku dodanego drugi raz nie kończy się ostrzeżeniem.
- **Jeszcze nie w tej wersji:** panel klatek kluczowych (skala, pozycja, krycie, głośność w czasie) i ręczne
  czasy słów w napisach – następne wydania v9.

## Zmiany w v8 (archiwalne)

Clip Snapper 5.0.10:
- Wersja angielska: komunikaty po wyborze czcionki („Caption font: …”, „Text frame font: …”) i po włączeniu
  przełącznika tekstu („Small caps: on.”) były po polsku. Znalazł to nowy test.
- Testy w `src\tests\`: doszły testy silnika podglądu, ścieżek, logów i czcionek (wcześniej tylko w piaskownicy czatu 2).

Clip Snapper 5.0.9:
- **Okno nie zmienia już skali** od `Ctrl` + kółko ani `Ctrl` + plus / minus (zdarzało się przypadkiem). Podgląd
  i oś czasu mają własne powiększenie (`Alt` + kółko).
- **Plik projektu (`.csnap`) upuszczony na okno otwiera projekt.**
- **„Wczytaj plik .cube…”** na liście „Tabela LUT” działa (na Windows kończyło się błędem); to samo dotyczyło
  pozycji „Nowy folder…” na listach folderów.
- Podgląd: po zatrzymaniu odtwarzania obraz nie zostaje pusty, gdy kursor cofnie się o klatkę.
- Teksty: krótsze komunikaty („Brak miejsca – klip dodany na końcu.”, „Ucinanie klipów włączone / wyłączone.”),
  „Tinta” zamiast „Odcień”, lista „Klatki/s” sekwencji: „Automatycznie (60)” bez podpisu pod spodem.
- Usunięte pole „Nazwa pliku” z zakładki „Klip” (dodane w 5.0.8) – nazwy plików ustawia się na stronie „Eksport”.

Clip Snapper 5.0.8:
- **Zaznaczenie połączonego klipu:** po kliknięciu klipu wideo jego połączony dźwięk (i odwrotnie) dostaje białą
  ramkę – widać, że polecenia obejmą oba. Klipy niepołączone bez zmian.
- **Zaznaczone napisy** na osi czasu są wypełnione kolorem (wcześniej różniły się tylko obwódką).
- **Upuszczenie pliku na zajęte miejsce:** komunikat „Brak miejsca – klip dodany na końcu.” jest teraz widoczny
  (był cichym potwierdzeniem).
- **Eksport nie zaśmieca folderu docelowego:** w trakcie eksportu leży tam tylko powstający plik (`….mp4.part`);
  pliki pomocnicze (napisy, czcionki, tabele kolorów, maski) są w `cache\clipsnapper\export-tmp` i znikają po eksporcie.
- **„Opcje”:** kategoria „Podgląd” ma własną ikonę; opcja „Ciasny limit koduj na procesorze” nazywa się teraz
  „Mały limit rozmiaru: koduj dokładniej, ale wolniej” (działanie bez zmian; pomiar z 05.12: 2 minuty 1080p60
  w 70 MB – karta 24 s, procesor 89 s).
- Przełącznik „Montaż / Eksport” reaguje też na kliknięcie w jego krawędź.
- Szybciej: miniatury plików od 16 s powstają z klatek kluczowych (było od 60 s); wynik sprawdzenia ffmpeg jest
  pamiętany między uruchomieniami (start krótszy o ok. 1,5 s).
- Logi: kliknięcia i przeciągnięcia na osi czasu zapisują klip, ścieżkę i czas; wpis, gdzie trafił dodany plik;
  bez fałszywych „martwych” kliknięć po przeciągnięciu; podsumowanie sesji z czasem eksportów i koderem;
  „czeka na obraz” liczone od chwili, gdy ten obraz był potrzebny (wcześniej bywało zawyżone).
- Źródła: wspólny zestaw testów w `src\tests\` (opis w `tests\README.md`).

Clip Snapper 5.0.7:
- **„Opcje” → „Eksport” → „Ciasny limit koduj na procesorze”** (domyślnie wyłączone). Po włączeniu eksport MP4
  z limitem rozmiaru idzie na procesor wtedy, gdy limit zostawia mało danych na obraz – poniżej ok. 4,4 Mb/s dla
  1080p60, 2,2 Mb/s dla 1080p30, 1 Mb/s dla 720p30 (np. minuta 1080p60 w 20 MB). Procesor daje wtedy trochę lepszy
  obraz, a eksport trwa kilka razy dłużej. Przy luźniejszym limicie eksport nadal idzie na kartę graficzną.
  Wyłączone: każdy eksport z limitem zaczyna na karcie (jak w 5.0.6).

Clip Snapper 5.0.6 – szybszy eksport:
- **Eksport MP4 z limitem rozmiaru idzie najpierw na kartę graficzną** (gdy jest karta NVIDIA i w „Kodowaniu” nie
  wybrano „Procesor”). Wcześniej limit zawsze oznaczał procesor: 59 s nagrania 1080p60 eksportowało się 74 s przy
  procesorze zajętym w 97%. Gdy plik z karty nie zmieści się w limicie, eksport powtarza się na procesorze
  (dwa przebiegi, jak dotąd).
- **Jedna ścieżka wideo na cały kadr nie jest już nakładana na czarne tło** – ten krok zajmował mniej więcej tyle czasu,
  co samo odczytanie klatek.
- „Kodowanie” → „Procesor” działa jak dotąd: wolniej, trochę lepszy obraz przy tym samym rozmiarze.

Clip Snapper 5.0.5:
- **Podgląd nie zostaje pusty po szybkim kliknięciu w dwa miejsca osi czasu.** Gdy drugie kliknięcie trafiało
  w chwilę, w której program kończył pokazywać klatkę z pierwszego, obraz nie pojawiał się aż do następnego ruchu
  (w logu: 6,9 s i 10,2 s czekania).
- **Cofnij i ponów zostawiają zaznaczenie.** Zakładka „Klip” nie przeskakuje już na „Sekwencja” po `Ctrl`+`Z`.
- **Lista „Porównanie” pod podglądem** (wcześniej „Warstwy”): „wyłączone”, „prześwit 50%”, „różnica”. Pokazuje naraz
  obraz z dwóch ścieżek wideo, żeby je dopasować. Jest nieaktywna, dopóki klipy nie leżą na dwóch ścieżkach wideo.
- **`PageUp` i `PageDown`** – kursor na poprzednie albo następne cięcie (początek albo koniec klipu).

Clip Snapper 5.0.4 – dopasowywanie klipów i praca na osi czasu (wnioski z logu sesji 28.11):
- **Oko, wyciszenie i solo ścieżki nie są już krokami cofania.** `Ctrl`+`Z` cofa zmiany w projekcie, a to, co jest
  pokazane i wyciszone, zostaje tak, jak jest. (W jednej sesji 171 z 310 kroków historii to było klikanie oka.)
- **Lista pod podglądem (od 5.0.5 „Porównanie”)** – „prześwit 50%” (wyższe ścieżki półprzezroczyste) i „różnica” (czarne = obrazy
  się pokrywają). Do dopasowania dwóch obrazów w czasie, pozycji i skali, bez ruszania krycia klipu. Działa tylko
  w podglądzie – eksport się nie zmienia; włączone porównanie jest podpisane na obrazie.
- **„Klip” → „Czas na osi”:** „Początek s” (dokładny początek klipu, wpisywany), „Przesuń o klatki” (−10, −1, +1, +10;
  to samo co `Alt`+`←`/`→`, z `Shift` o 10) i „Przytnij do kursora” („Początek”, „Koniec”).
- **`Q` i `W`** – przycina początek albo koniec klipu do kursora. Dotyczy zaznaczonych klipów pod kursorem, a gdy żaden
  nie jest zaznaczony – wszystkich pod kursorem (np. obie warstwy naraz). Reszta zostaje na miejscu.
- Po przesunięciu klipu klawiszami komunikat mówi, o ile klatek i gdzie jest teraz początek.
- „Skala” i „Szerokość” zmieniają się strzałkami co 0,1% (było 0,5%).

Clip Snapper 5.0.3 – ścieżki:
- Ścieżki wideo rosną w górę: V2 leży nad V1, V3 nad V2, a nowa ścieżka wideo pojawia się na górze. Wcześniej
  V2 była pod V1 na osi czasu, a w obrazie nad nią (jej krycie i ułożenie zmieniały to, co widać z V1) – łatwo
  było się pogubić. Teraz kolejność na osi czasu jest tą samą kolejnością warstw, co w obrazie.
- Całą ścieżkę przenosi się, przeciągając jej nagłówek w górę albo w dół (z klipami i ustawieniami ścieżki).
  „Przesuń wyżej” / „Przesuń niżej”, strzałki w szerokich nagłówkach i `Alt`+`↑` / `↓` działają tak,
  jak widać na ekranie.
- Menu ścieżki: „Zaznacz klipy ścieżki” – zaznacza wszystkie jej klipy, żeby przesunąć je razem w czasie.
- Logowanie z 5.0.2 (opis niżej) jest w tej wersji.

Clip Snapper 5.0.2, Audio Batch Processor 2.3.7, Video Batch Processor 1.2.7 – logi i szukanie przyczyn problemów:
- Awaria w dowolnej części programu (np. w trakcie eksportu) zostawia w logu pełny ślad. Wcześniej program znikał,
  a log kończył się bez słowa. Następne uruchomienie zapisuje na początku, że poprzednia sesja nie zamknęła się
  poprawnie (awaria albo wymuszone zamknięcie) i jaki był ostatni wpis.
- Nieoczekiwany błąd przy jednym pliku (eksport, przetwarzanie w ABP/VBP, rozpoznawanie mowy, pobieranie
  aktualizacji) kończy tylko to zadanie z komunikatem „Nieoczekiwany błąd programu – szczegóły w logu.”;
  reszta działa dalej.
- „Czyść logi przy zamykaniu” zostawia 3 ostatnie sesje i każdą z błędem, ostrzeżeniem albo awarią.
- Na początku logu jeden wiersz z czasami etapów startu (`start took … ms: settings, cache, ffmpeg, server`),
  na końcu podsumowanie sesji (czas, ostrzeżenia, błędy; w Clip Snapperze też pliki, eksporty, oczekiwania
  na obraz, znaczniki).
- Clip Snapper: `Ctrl`+`Shift`+`M` zaznacza moment w logu („USER MARK”) – razem z tym, co jest na ekranie,
  stanem dekodera widocznych klipów i ostatnimi akcjami. Gdy coś działa źle, wystarczy nacisnąć skrót
  i napisać, co się stało.
- Clip Snapper: wpis „waits for a picture” mówi, co się działo (odtwarzanie czy postój, ile sekund po której
  zmianie, w którym miejscu pliku) i co robił dekoder; po nim wpis „has its picture … after N s”.
- Clip Snapper: wpisy z okna programu mają czas, w którym zdarzenie naprawdę zaszło (wiersze trybu debugowania
  dochodziły paczkami co 2 s); błąd strony zapisuje też ostatnie ~20 akcji, nawet bez trybu debugowania.
- Mniej szumu: bez wierszy o rutynowych zapytaniach okna (co 5 s), bez nieszkodliwych uwag ffmpeg („UDTA parsing
  failed” z nagrań NVIDIA, „no chroma sample location”), stan w trybie debugowania tylko wtedy, gdy się zmienił;
  plik logu trafia na dysk od razu przy ostrzeżeniu i błędzie, a poza tym raz na sekundę.

Clip Snapper 5.0.1:
- Poziomy pasek przewijania osi czasu jest zawsze na dole panelu. Wcześniej leżał pod ostatnią ścieżką: w wysokim
  panelu wisiał w środku, a gdy ścieżki się nie mieściły – znikał pod spodem.
- Pusta część panelu pod ścieżkami należy do osi czasu (to samo tło, bez „dziury”).
- Nazwa sekwencji nad podglądem to zwykły napis, nie przycisk.

Clip Snapper 5.0.0 (folder `mimban_process_v8`; Audio i Video Batch Processor bez zmian względem v7). To pierwszy
z sześciu etapów większej przebudowy – lista etapów jest niżej.

- **Kolory takie same w podglądzie i w eksporcie.** Wszystkie zmiany koloru klipu (suwaki, krzywe, tabela LUT)
  program zapisuje w jednej tabeli kolorów. Podgląd rysuje nią obraz na karcie graficznej, eksport dostaje tę samą
  tabelę. Wcześniej podgląd i eksport liczyły kolory osobno i mogły się różnić.
- **Tabele LUT z pliku `.cube`.** „Klip” → „Kolor” → „Tabela LUT” → „Wczytaj plik .cube…”. Tabela zapisuje się
  w projekcie (najwyżej 12 na projekt), „Siła LUT %” miesza ją z oryginałem. Kolejność: tabela LUT, potem suwaki,
  potem krzywe. Program wczytuje tabele 3D; tabel 1D nie.
- **Eksport nie przyciemnia obrazu.** Zamiana kolorów w eksporcie zaokrągla teraz dokładnie; wcześniej obraz
  wychodził o 2–3 poziomy (na 255) ciemniejszy od źródła.
- **„Opcje” → „Podgląd” → „Rysuj kolory na karcie graficznej”.** Domyślnie włączone. Wyłącz tylko wtedy, gdy
  podgląd pokazuje pusty obraz albo błędne kolory – podgląd wraca wtedy do poprzedniego sposobu (bez tabeli LUT
  z pliku), eksport się nie zmienia.
- **Aktualizacje – gotowy mechanizm, jeszcze bez adresu.** Karta „Opcje” → „Aktualizacje” działa: sprawdza opis
  wersji, pobiera plik do `update\`, sprawdza sumę SHA-256 i podmienia program przy zamknięciu (poprzednia wersja
  zostaje w `update\` jako `ClipSnapper-<wersja>.previous.exe`). Dopóki w programie nie ma adresu, niczego nie
  sprawdza w sieci. Opis wersji tworzy skrypt `tools/release.sh` ze źródeł.
- Tryb debugowania zapisuje nazwę każdej zmiany (wcześniej bywała pusta).

Nie sprawdzone na Windows (program powstaje i jest testowany na Linuksie): rysowanie kolorów na karcie graficznej
w oknie programu, tabela LUT w eksporcie dołączonym FFmpeg-iem, podmiana pliku programu przy zamknięciu, wpływ
dokładnego zaokrąglania na czas eksportu.

Plan kolejnych etapów:

| Etap | Zakres |
|---|---|
| 1 (ta wersja) | kolory z jednej tabeli, tabele LUT, mechanizm aktualizacji |
| 2 | klatki kluczowe: pozycja, skala, krycie, głośność |
| 3 | przejścia między klipami (obraz i dźwięk), tryby mieszania warstw (mnożenie, ekran, nakładka) |
| 4 | dźwięk: miernik głośności i normalizacja eksportu, autoduck, wykrywanie ciszy, usuwanie „yyy/eee”, korektor i kompresor na ścieżce, odszumianie i wyrównanie mowy |
| 5 | zaznaczanie wielu plików w „Porządkowaniu plików”, kopiuj/wklej właściwości klipu, zamiana pliku w klipie |
| 6 | kolejka eksportu z kilkoma presetami, rozdziały ze znaczników, animowany GIF/WebP |

## Zmiany w v7

Clip Snapper 4.3.1:
- Ikona narzędzia „Tnij” to teraz żyletka w stylu pozostałych ikon (kontur).
- „Opcje” → „Wygląd”: „Prędkość wyświetlania podpowiedzi”, domyślnie „Normalny”. „Kolory klipów” nazywają się
  „Domyślne kolory klipów”. Przycisk „Usuń zaznaczone” jest domyślnie ukryty na pasku narzędzi (działa `Delete`;
  włącza się go w „Pasek narzędzi osi czasu”).
- „Nadpisywanie” nazywa się „Przeciągany klip ucina inne” (klawisz `B` bez zmian).
- „Opcje” → „Ogólne”: „Domyślna długość obrazu”. „O programie”: przycisk przy folderze programu otwiera folder programu
  (otwierał folder logów).
- Pomoc: każda pozycja to wiersz „co robi” po lewej i „jak” (klawisze albo gest) po prawej, z krótkim dopiskiem pod spodem.

Clip Snapper 4.3.0 (poprawki po nagraniach i logach z 27.11):
- **Przesuwanie kursora po osi czasu** w nagraniach z rzadkimi klatkami kluczowymi (np. co 3 s): podczas ruchu podgląd
  pokazuje kopię podglądu (klatka kluczowa co pół sekundy), a po zatrzymaniu kursora dokładną klatkę oryginału.
  Dotąd każdy skok dekodował do 150 klatek i obraz szarpał. Kopia robi się sama w tle przy pierwszym użyciu pliku.
- **Dźwięk przy zmianach w trakcie odtwarzania:** zmiana samego obrazu (kolor, ułożenie, kamerka) nie przerywa już
  dźwięku; zmiana dźwięku wznawia go po 40 ms zamiast 100 ms. „Zachowaj wysokość dźwięku” dopasowuje kawałki
  dźwięku co do próbki (było co 4 próbki).
- **Podgląd po zmianie koloru albo krycia** jest rysowany od nowa (na Windows potrafił pokazać starszą klatkę).
- **Ścieżki** rozciągają się najwyżej do 78 px (wideo) i 72 px (audio); większe daje tylko „Ścieżki: duże”.
- **„Tnij”** zamiast „Cięcie kliknięciem”, z ikoną żyletki.
- **Klatki/s:** „Automatycznie: 50 (najwyższe z plików)” zamiast „Jak w plikach (50)”.
- **Kolor:** wartość każdego suwaka można wpisać.
- **Pozycja obrazu w pikselach kadru** (środek obrazu) zamiast w procentach.
- **Zakładki „Sekwencja / Klip / Napisy”** nie przesuwają się, gdy pojawia się pasek przewijania.
- **Sekwencje:** kolejność listy (wg dodania, nazwy, długości) i licznik na dole zakładki „Sekwencje”. Nazwa i folder
  sekwencji zniknęły z „Właściwości” – zmienia się je tylko w zakładce „Sekwencje” (kliknięcie nazwy sekwencji nad
  podglądem otwiera tę zakładkę).
- **„Streamer”:** kamerkę można przeciągać w podglądzie za uchwyt (przyciąga do rogów, krawędzi i środka; `Alt`
  wyłącza przyciąganie; strzałki na uchwycie przesuwają o 1%). Nowe ustawienia: kształt (prostokąt albo koło),
  zaokrąglenie rogów, ramka (grubość i kolor), pozycja w pikselach. Pusta kamerka jest wyraźnie widoczna.
  Eksport rysuje ten sam kształt i ramkę.
- „Zachowaj wysokość dźwięku”: poprawione odstępy pola wyboru.

Clip Snapper 4.2.0 (poprawki po pierwszych dniach z nowym interfejsem):
- **Spacja zawsze odtwarza albo zatrzymuje** – także gdy zaznaczony jest przycisk, lista czy suwak (dotąd spacja
  „klikała” ostatnio użyty przycisk i podgląd nie ruszał). Wyjątek: pisanie w polu tekstowym i otwarte okna.
- **Oś czasu:** podziałka z czasem i uchwyt kursora zostają na górze, gdy ścieżki są przewinięte w dół.
  **Wysokość ścieżek:** `T` ma czwarty stopień „zwarte”; każdą ścieżkę można zwinąć osobno (`Alt+T` – ścieżki
  zaznaczonych klipów albo wszystkie, dwuklik na nazwie ścieżki, menu ścieżki). Zwinięta ścieżka ma 22 px:
  same nazwy i kolory klipów, bez miniatur i wykresu dźwięku. **Nagłówki ścieżek** można poszerzyć (przeciągnij
  ich prawą krawędź; dwuklik przywraca szerokość) – szerokie pokazują przyciski „zwiń”, „wyżej”, „niżej”
  zamiast menu z trzema kropkami. Kosz usuwania ścieżki jest znowu widoczny zawsze.
- **Podpowiedzi** pojawiają się po krótkiej chwili, są ciemnoszare zamiast białych i krótsze. „Opcje” → „Wygląd” →
  „Podpowiedzi”: Wyłączone / Natychmiastowy / Szybki / Normalny / Wolny.
- **Górne menu:** „Edycja” ma cofanie, wycinanie, kopiowanie, wklejanie, usuwanie i zaznaczanie wszystkiego;
  historia zmian ma własne menu „Historia”. Polecenia mieszczą się w jednym wierszu. Nazwa projektu ma kolor nazw menu.
- **Układy:** przełącznik „Montaż / Eksport” stoi w tym samym miejscu na obu stronach w każdym układzie (dotąd
  przeskakiwał) i ma tę samą szerokość. „Dwa podglądy”: zawartość lewego panelu nie zmienia już wysokości dolnego
  rzędu. „Montażowy”: narzędzia są jedną wąską kolumną. Nowy układ **„Porządkowanie plików”**: duża siatka
  plików roboczych z folderami i podgląd wybranego pliku obok.
- **Pliki robocze:** „Dodaj pliki” i „Nowy folder” to ikony przy szerokiej wyszukiwarce; licznik, kolejność
  (wg dodania, nazwy, rodzaju, długości) i przełącznik widoku są na dole panelu.
- **Zakładka „Klip”:** sekcje są wyraźnie oddzielone; „Krycie i zanikanie”, „Prędkość” i „Kolor” są domyślnie
  zwinięte; „Dźwięk” zajmuje dwa wiersze. Zakładkę można otworzyć bez zaznaczonego klipu – wybiera wtedy klip pod
  kursorem albo mówi, co zaznaczyć (w logach trybu debugowania było to sześć kliknięć w nieaktywną zakładkę).
- **Kanały dźwięku** mają pełne nazwy i dwie nowe pozycje: „Oba kanały”, „Lewy kanał w obu głośnikach”, „Prawy
  kanał w obu głośnikach”, „Tylko lewy głośnik”, „Tylko prawy głośnik” (dotąd „L” i „R” znaczyły „ten kanał na
  oba głośniki”, co wyglądało na błąd). Głośność się przy tym nie zmienia.
- **Prędkość:** „Zachowaj wysokość dźwięku” (domyślnie włączone) działa tak samo w podglądzie i w eksporcie;
  wyłączone – dźwięk jest wyższy przy przyspieszeniu i niższy przy zwolnieniu, też w obu miejscach.
- **Kolor:** oprócz jasności, kontrastu, nasycenia i temperatury są odcień, ekspozycja, światła, cienie, biele,
  czernie i **krzywe** (wszystkie kolory albo czerwony, zielony, niebieski osobno; kliknięcie dodaje punkt,
  dwuklik usuwa). Podgląd i eksport liczą je z tej samej tabeli wartości.
- **Podział kadru „Streamer”:** V1 to duży obraz, V2 to kamerka w rogu. Proporcje kamerki (16:9, 4:3, 1:1, 3:4,
  9:16), rozmiar, róg i odstęp od krawędzi ustawia się w zakładce „Sekwencja”; obok widać wymiary w pikselach.
- **Pomoc** ma działy po lewej stronie jak „Opcje”; wyszukiwarka przeszukuje wszystkie naraz.
- **„Opcje” → „Aktualizacje”:** zainstalowana wersja, przycisk „Szukaj aktualizacji”, „Aktualizuj automatycznie”,
  „Powiadamiaj o nowej wersji”, rodzaj wersji. To przygotowany front: ustawienia są zapamiętywane, ale program
  jeszcze niczego nie sprawdza ani nie pobiera (karta mówi to wprost).
- Drobne: narzędzie cięcia ma ikonę ostrza („Tnij tutaj” zostaje z nożyczkami); przyciski liter tekstu (wersaliki,
  indeksy, podkreślenie) wyglądają jak przyciski; lista czcionek zamyka się drugim kliknięciem i ma węższą
  wyszukiwarkę; strzałki w ustawieniach paska narzędzi są okrągłe, a przełączniki mniejsze; zaproszenie pustej
  osi czasu nie nachodzi na ścieżkę napisów; historia nie pokazuje podpowiedzi z tym samym tekstem co wiersz.

Clip Snapper 4.1.0 (poprawka w ramach v7):
- **Kolory eksportu zgodne z podglądem.** Eksport jest robiony w standardzie BT.709 i ma to zapisane w pliku
  (dotąd plik nie mówił nic – programy, które wtedy zakładają starszy standard, pokazywały czerwienie i zielenie
  trochę inaczej). Źródła w innym standardzie (małe albo stare filmy) i obrazy są przeliczane przy skalowaniu.
  **Zapisana klatka (JPG)** jest przeliczana poprawnie – dotąd różniła się od podglądu o 2–3 poziomy na 255
  w czerwieni i niebieskim, teraz o ułamek poziomu. Napisy rysowane przez libass używają tego samego standardu.
  „Opcje” → „Eksport” → „Kolory zgodne z podglądem” pozwala to wyłączyć.
- **Menu pliku roboczego** (prawy przycisk albo klawisz menu): „Dodaj do sekwencji”, „Pokaż w podglądzie „Źródło””,
  „Pokaż plik w folderze”, „Usuń z plików roboczych”.
- **Historia zmian** nazywa krok po tym, co zmieniono (ułożenie obrazu, kadrowanie, obrót, głośność, kanały, wygląd
  tekstu, kolor klipu, połączenie obrazu z dźwiękiem…) zamiast „Zmieniono właściwości klipu”.

Clip Snapper 4.0.0 (folder `mimban_process_v7`; Audio i Video Batch Processor bez zmian względem v6).

**Interfejs**
- Górny pasek: menu **Plik** (projekt, „Dodaj pliki…”, przejście do eksportu, ostatnie projekty), **Edycja** („Cofnij”,
  „Ponów”, historia zmian) i **Widok** (układ paneli) przy logo; po prawej głośność, okrągłe przyciski pomocy i opcji.
  Nazwa projektu jest na środku paska. Przełącznik **Montaż / Eksport** stoi nad lewym panelem (w układach, w których
  lewy panel nie jest u góry – w górnym pasku).
- „Pliki robocze”: pole **Szukaj** i trzy widoki listy – miniatury, lista, lista zwarta (wybór jest pamiętany).
- „Właściwości”: sekcje z ikoną, które się zwijają (stan jest pamiętany), z resetem przy sekcji. Zakładka „Sekwencja”:
  „Kadr”, „Nazwa i folder”, „Znaczniki”; „Klip”: „Tekst”, „Dźwięk”, „Ułożenie obrazu”, „Krycie i zanikanie”,
  „Prędkość”, „Kolor”.
- Ikony zamiast krótkich list: podział kadru, wyrównanie i pozycja napisów, kanały dźwięku (L+R / L / R).
- Tekst: zniknęły przełączniki pogrubienia i kursywy (dorabiane sztucznie) – grubość i pochylenie wybiera się stylem
  rodziny czcionki. Stare projekty tracą dorobione pogrubienie i kursywę.
- Historia zmian: najnowsza zmiana na górze, znaczniki „teraz” i „cofnięte”, podpowiedź przy każdym kroku, nazwy
  kroków mówią, co zmieniono (np. „Krycie: 60%.”).
- Ścieżki: przyciski wszystkich ścieżek stoją w tych samych kolumnach; przycisk z trzema kropkami otwiera menu
  ścieżki – **Przesuń wyżej**, **Przesuń niżej**, „Usuń ścieżkę” (usuwanie nie leży już obok często klikanych przycisków).
- Menu klipu (prawy przycisk): jedna kolumna ikon, równe skróty.
- Kadrowanie w podglądzie: przeciągana krawędź przyciąga się do krawędzi kadru (10 px).
- Pomoc (F1) ma pole wyszukiwania.

**Nowe właściwości klipu** (zakładka „Klip”; działają w podglądzie i w eksporcie)
- **Krycie** obrazu 0–100% (wideo, obrazy, ramki tekstowe). Na ścieżce bez niczego pod spodem mniej krycia = ciemniej.
- **Zanikanie**: „Wejście” i „Wyjście” w sekundach – obraz z przezroczystości, dźwięk z ciszy. Po przecięciu klipu
  zanikanie zostaje przy zewnętrznym brzegu, do którego należało.
- **Prędkość** 25–400% (filmy i dźwięk): klip skraca się albo wydłuża na osi czasu; gdy dalej stoi następny klip,
  wydłużany klip jest przycinany do niego. Obraz i połączony z nim dźwięk zmieniają się razem. W podglądzie dźwięk
  zmienia wysokość razem z prędkością, w eksporcie zachowuje naturalną wysokość.
- **Kolor**: jasność, kontrast, nasycenie, temperatura (dwuklik na suwaku = zero). Podgląd i eksport liczą to tak samo;
  drobne różnice wynikają z odczytu kolorów samego nagrania.

**Opcje**
- „O programie”: wersja, folder programu, przycisk do folderu logów.
- „Wygląd” → „Pasek narzędzi osi czasu”: które przyciski widać i w jakiej kolejności (ukryte działają skrótami).
- „Ogólne” → „Praca”: **Przywracanie sesji po awarii** (stan pracy zapisywany co kilka sekund; po nieprawidłowym
  zamknięciu program pyta przy starcie, czy przywrócić sesję; poprawne zamknięcie niczego nie zostawia) oraz
  „Długość nowego obrazu” (1–60 s).
- „Logi” → **Tryb debugowania**: zapisuje w logu wiersze `act …` – kliknięcia (z nazwą elementu, także w nieaktywne
  przyciski i w puste miejsca), przeciągnięcia, skróty, zmiany pól, komunikaty programu, czas otwarcia okien i menu
  (z oznaczeniem szybkiego zamknięcia), cofnięcie zaraz po zmianie. Nie zapisuje treści napisów ani wpisywanego
  tekstu. W górnym pasku widać wtedy znacznik „Debug”.
- Nowy projekt ma jakość podglądu „Pełna”.

## Zmiany w v6

- Clip Snapper 3.3.0 – **pliki graficzne** i przegląd wydajności:
  - **Obrazy jako pliki robocze:** JPG, JPEG, PNG, WebP, BMP, TIF/TIFF (przycisk „Dodaj pliki”, przeciąganie na okno).
    Obraz trafia na ścieżkę wideo jako klip 5-sekundowy; oba jego brzegi można rozciągać (do godziny). Układa się go
    jak wideo: pozycja, rozmiar, kadrowanie, obrót, dopasowanie. Przezroczystość PNG działa na ścieżkach nad pierwszą
    (np. logo na V2 nad filmem); na ścieżce bez niczego pod spodem przezroczyste miejsca są czarne – tak samo
    w podglądzie i w eksporcie. Zdjęcia z telefonu są obracane według znacznika orientacji. Obraz nie ustawia kadru
    sekwencji (robi to pierwszy film). Podgląd pokazuje kopię do 2560 px na dłuższym boku, eksport bierze oryginał.
    W podglądzie „Źródło” obraz nie ma zakresu ani odtwarzania – przycisk nazywa się „Dodaj obraz (0:05)”.
  - **GIF** jest przyjmowany jako krótki film bez dźwięku (animacja); przezroczystość GIF-a nie jest zachowana.
  - **Skok w nagraniu z rzadkimi klatkami kluczowymi** (nagrania ekranu, pliki z sieci – klatka kluczowa co kilka
    sekund): stojąc, obraz od razu „dobiega” do wybranego miejsca, zamiast stać albo być pusty do końca dekodowania
    (w logach były wpisy „waits for a picture … for over 1.5 s”). W logu przy pliku jest teraz odstęp klatek kluczowych.
  - **Eksport napisów:** libass dostaje folder tylko z użytymi czcionkami (dotąd czytał cały folder czcionek Windows
    przy każdym eksporcie i wpisywał do logu ostrzeżenie o każdej starej czcionce .fon – kilkadziesiąt wierszy na eksport).
    Z logu eksportu zniknęły też ostrzeżenia bez znaczenia dla wyniku.
- Clip Snapper 3.2.0 – **lista czcionek** (napisy i ramki tekstowe): lista wszystkich rodzin z próbką
  w każdej czcionce, rozwijana do stylów, z szukaniem i ulubionymi; w napisach nowe pole „Styl” (dotąd tylko
  pogrubienie); przełączniki tekstu (pogrubienie, kursywa, wersaliki, kapitaliki, indeks górny i dolny,
  podkreślenie), odstęp liter, kerning, interlinia napisów. Wszystkie napisy w eksporcie rysuje teraz libass –
  tym samym stylem rodziny co podgląd. Projekty z wcześniejszych wersji wyglądają tak samo („Pogrubienie”
  napisów = styl Bold, „Wielkie litery” = wersaliki).
- Clip Snapper 3.1.1 – **rozpoznawanie mowy: napisy we właściwym czasie, także po pauzach.** Wykrywanie mowy
  wycina ciszę i skleja wypowiedzi; silnik przeliczał na prawdziwy czas tylko początek i koniec swojego kawałka,
  a czasy słów zostawały na sklejonej osi. Gdy kawałek obejmował kilka wypowiedzi z ciszą między nimi, późniejsze
  słowa trafiały za wcześnie, pauzy znikały i napisy zlewały się w jeden (część wypowiedzi bez własnego napisu).
  Teraz każde słowo jest przeliczane na czas nagrania osobno (tą samą tabelą co w silniku), a w logach widać,
  gdzie wykryto mowę. Przy przewijaniu za końcem dźwięku (obraz dłuższy niż dźwięk) nie ma już błędu w logach.
- Clip Snapper 3.1.0:
  - **Kodowanie na karcie graficznej (NVIDIA NVENC):** eksport MP4 bez limitu rozmiaru i kopie podglądu. Program
    sprawdza kartę przy starcie (próbne kodowanie, wpis w logach); gdy karta odmówi, ten sam plik koduje procesor.
    W eksporcie nowe pole „Kodowanie”. Z limitem rozmiaru zostaje procesor (lepszy obraz przy tym samym rozmiarze).
  - **Słabszy komputer:** plik, którego karta nie dekoduje, dostaje kopię podglądu od razu; gdy podgląd nie
    nadąża, komunikat proponuje niższą jakość (zmienia ją dopiero przycisk).
  - **Dźwięk przy przewijaniu** (domyślnie włączony; „Opcje” → „Podgląd”).
  - **Napisy słowo po słowie:** w wyglądzie ścieżki napisów pole „Słowa” – „Podświetlenie słowa” albo „Słowo po
    słowie”; czasy słów z rozpoznawania mowy, zachowane po poprawkach tekstu.
- Clip Snapper 3.0.2 – po przeglądzie logów i testach 3.0.1:
  - **Równe tempo obrazu.** Zegar dźwięku, według którego rysowany jest obraz, przesuwa się skokami po 10 ms i więcej,
    a klatka ekranu trwa 16,7 ms. Czytany wprost dawał raz 10, raz 20 ms na klatkę ekranu: z 60 klatek na sekundę
    część była pokazywana dwa razy, a część pomijana (w logu „frames shown late”, ok. 48 różnych klatek na sekundę).
    Teraz czas między skokami dopełnia zegar strony – każda klatka ekranu dostaje kolejną klatkę nagrania.
  - **Start i skok razem z obrazem.** Po „Odtwórz”, po kliknięciu w oś czasu w trakcie odtwarzania i przy pętli dźwięk
    rusza dopiero, gdy obraz jest gotowy w tym miejscu (zwykle ułamek sekundy, najwyżej 1,2 s). Dotąd dźwięk szedł
    od razu, a obraz stał, dopóki dekoder nie doszedł od poprzedniej klatki kluczowej.
  - **Kopie podglądu tylko wtedy, gdy są potrzebne.** Pliki MP4/MOV z H.264 okno dekoduje samo, więc ich kopia
    powstaje dopiero po wybraniu jakości „1/2” lub „1/4” (do tego czasu gra oryginał). Dotąd każdy plik dostawał
    kopię od razu: przy 20-minutowym nagraniu minuta pełnej pracy procesora i 200 MB na dysku, także przy „Pełnej”.
    Pozostałe pliki (HEVC, AV1, MKV…) dostają kopię od razu, jak dotąd.
  - Kopia „Pełna” zrobiona przez 3.0.0 (1–2 GB na plik) jest usuwana, gdy okno odtworzy oryginał tego pliku.
- Clip Snapper 3.0.1 – poprawki po pierwszym teście:
  - **Oryginały w podglądzie sekwencji.** Pliki MP4/MOV (H.264, HEVC, AV1) okno dekoduje samo, prosto
    z oryginału (na karcie graficznej): po dodaniu pliku sekwencja gra od razu, bez czekania na kopię, a „Pełna”
    to oryginał – bez osobnej kopii (w 3.0.0 dla 20-minutowego nagrania powstawała prawie 6 minut i zajmowała
    procesor). Obsługa klatek B, zmiennej liczby klatek (Xbox Game Bar) i indeksu na końcu pliku; czas klatki
    liczony tak jak w ffmpeg (eksport). Pliki, których okno nie odtworzy (np. MKV, HEVC bez obsługi w systemie),
    dalej grają z kopii.
  - **Trzaski w dźwięku podglądu usunięte.** 3.0.0 cięło dźwięk na kawałki co 40 ms i łączyło je w miejscach
    między próbkami – stąd „skwierczenie” (pomiar: 96 skoków sygnału w 5 s; teraz 0). Eksport nie był dotknięty.
  - „Ładowanie pliku…” nie miga już przy każdej spóźnionej klatce w trakcie odtwarzania.
  - Rozpoznawanie mowy: „Pobierz pliki” w „Opcjach” najpierw pokazuje wybór modelu (dotąd od razu pobierał
    „Szybki”, a „Dokładniejszy” wymagał drugiego pobierania); okno zaczyna od pobranego modelu, a przy każdym
    modelu widać „(pobrany)” albo jego rozmiar.
- Clip Snapper 3.0.0 – **nowy silnik podglądu sekwencji** (opis w „Podglądzie” wyżej). Każda ścieżka wideo ma
  w kadrze własną powierzchnię, na którą program rysuje zdekodowane klatki (WebCodecs, dekodowanie na karcie
  graficznej, gdy się da); dźwięk wszystkich ścieżek gra przez Web Audio z jednym zegarem. Kopie podglądu są
  zapisywane tak, żeby dało się je szybko dekodować od dowolnego miejsca (bez klatek B, klatka kluczowa co pół
  sekundy) – stare kopie z v5 nie są używane, w nowym folderze powstają od nowa. Nowe: kopia „Pełna” (do 1080p,
  do 60 kl./s) i plik dźwięku do podglądu (`…_pcm.raw`, 48 kHz, ok. 11 MB na minutę). Każdy plik dostaje kopię
  podglądu (wybór „Kopie podglądu” w „Opcjach” zniknął). Bez zmian: oś czasu, edycja, napisy, ramki tekstowe,
  rozpoznawanie mowy, eksport. ABP i VBP – jak w v5. Folder `mimban_process_v5` zostaje bez zmian.

## Zmiany w v5

- Clip Snapper 2.14.0 (poprawka w ramach v5): **podgląd**. (1) Kopie podglądu mają lepszy obraz: jakość 24 zamiast 29
  i limit 2500 kb/s zamiast 900 kb/s dla 540p (1200 kb/s dla 360p) – dotąd szybki obraz (gry) rozpadał się na bloki.
  Stare kopie są usuwane i powstają na nowo przy pierwszym otwarciu pliku; 20 minut nagrania to teraz do około 300 MB.
  (2) Gdy przy jakości „Pełna” oryginalne pliki nie nadążają, program przełącza **samo pole jakości** na „1/2”
  i mówi o tym – dotąd po cichu podmieniał plik, a pole dalej pokazywało „Pełna”. „Pełna” wybrana ręcznie zostaje.
  (3) Czas odtwarzania czeka (najwyżej 2,5 s) na obraz, który ma być widoczny, a jeszcze się ładuje lub przeskakuje –
  razem z dźwiękiem; dotąd czas biegł dalej, a element gonił go kolejnymi skokami. (4) Zamiast czarnego pola
  jest komunikat „Ładowanie pliku…”. **Rozpoznawanie mowy**: model wybiera się już przed pierwszym pobraniem
  i pobierany jest tylko wybrany; gdy później wybierzesz drugi, przycisk nazywa się „Pobierz i rozpoznaj mowę”.
- Clip Snapper 2.13.1 (poprawka w ramach v5): **czcionki systemowe także w napisach** – lista „Czcionka” w zakładce
  „Napisy” → „Wygląd” pokazuje wszystkie rodziny zainstalowane w systemie (dotąd sześć stałych; ramki tekstowe miały
  pełną listę od 2.6.0). Napisy mają odmianę zwykłą i pogrubioną; eksport bierze plik tej rodziny z systemu. Rodzina,
  której plik jest zbiorem kilku krojów (.ttc) bez kroju na pierwszym miejscu, eksportuje się czcionką zastępczą.
- Clip Snapper 2.13.0 (poprawka w ramach v5): w oknie „Rozpoznawanie mowy” pole **„Model”** – „Szybki” (jak dotąd,
  large-v3-turbo) albo „Dokładniejszy” (large-v3, około 1,1 GB; pobierany przed pierwszym użyciem do `speech\models\`).
  Dokładniejszy lepiej radzi sobie z niewyraźną mową i hałasem w tle, ale liczy kilka razy dłużej. Wybór jest pamiętany.
- Clip Snapper 2.12.0 (poprawka w ramach v5):
  - **Pliki dźwiękowe jako pliki robocze:** mp3, wav, m4a, aac, ogg, opus, flac (przycisk „Dodaj pliki”, przeciąganie
    z Eksploratora, foldery). Na liście mają ikonę nuty i opis „dźwięk”; trafiają tylko na ścieżki audio – także gdy
    upuści się je na ścieżkę wideo albo na podgląd. Okładka wewnątrz mp3 nie jest traktowana jak obraz.
  - **Jakość „Pełna” a duże nagrania:** gdy oryginał każe podglądowi czekać dłużej niż sekundę, podgląd tego pliku
    przechodzi na lżejszą kopię i mówi o tym; eksport nadal bierze oryginał. Ponowny wybór jakości przywraca oryginały.
  - **Dodawanie plików:** kopie podglądu, miniatury i wykresy dźwięku powstają z niższym priorytetem, żeby program
    nie zacinał się, gdy przygotowuje kilka plików naraz.
  - Do logu trafia treść i czasy rozpoznanych napisów (pierwsze 40), żeby dało się ocenić rozpoznawanie.
- Clip Snapper 2.11.1 (poprawka w ramach v5, przegląd zmian z 2.11.0): rozpoznane napisy nie nachodzą już na siebie
  na styku dwóch kawałków silnika (krótki napis wydłużany do czytelnej długości wchodził na następny); słowa z dziwnym
  czasem od modelu nie giną, tylko trafiają na swoje miejsce w kolejności; 23,976 / 29,97 / 59,94 kl./s eksportują się
  jako dokładne 24000/1001, 30000/1001 i 60000/1001.
- Clip Snapper 2.11.0 (poprawka w ramach v5): napisy z rozpoznawania mowy dopasowane do słów (czas każdego słowa
  z silnika zamiast całych kawałków, które sięgały do następnej kwestii albo do końca nagrania); lista „Klatki/s”
  we „Właściwościach” sekwencji; eksport z limitem rozmiaru, który potrzebował drugiego przebiegu, kończył się
  błędem – naprawione; podgląd: każda ścieżka pobiera swój obraz i dźwięk przez osobny port, więc przy kilku
  ścieżkach naraz żaden odtwarzacz nie czeka na wolne połączenie (wcześniej jedno wideo bywało długo czarne
  albo bez dźwięku); do logu trafia wpis, gdy odtwarzacz czeka na plik dłużej niż sekundę.

- Clip Snapper 2.10.1 (poprawka w ramach v5): po usunięciu ścieżki napisów (albo ostatniego napisu) napis nie zostaje
  już w podglądzie; przy odtwarzaniu sekwencji tempo wyznacza dźwięk, a obraz za nim podąża (mniej przeskoków
  i przerw w dźwięku, gdy kilka ścieżek wideo gra naraz); do logu trafia podsumowanie odtwarzania, gdy coś się zacina.
- Clip Snapper 2.10.0 (poprawka w ramach v5):
  - **Rozpoznawanie mówców po głosie** (pole w oknie „Rozpoznawanie mowy”): liczba mówców („Wykryj automatycznie”
    albo 2–6) i sposób oznaczenia – „Kolor napisu”, „Osobne ścieżki napisów” (najwyżej 6; domyślne od 6.0) albo „Imię przed tekstem”
    („Mówca 1:”…; imiona wpisuje się potem przez „Szukaj” i „Zamień”). Potrzebne pliki (program sherpa-onnx i dwa
    modele, około 60 MB) program dobiera sam do `speech\diar\` i `speech\models\`; działa na procesorze.
  - **Kolor pojedynczego napisu:** kółko przy napisie na liście (dwuklik wraca do koloru ścieżki); kolor widać
    w podglądzie i w eksporcie z wtopionymi napisami.
  - **Napisy dopasowane do dźwięku:** rozpoznany napis zaczyna się tuż przed pierwszym słowem i kończy chwilę po
    ostatnim, zamiast wypełniać ciszę do sąsiedniego napisu. Przy nagraniu z ciągłą muzyką lub szumem czasy zostają
    takie, jak podał silnik.
  - „Historia”: bez poziomego suwaka; kolumny „Zmiana” i „Godzina” (godzina wykonania, nie czas na osi czasu);
    zamiast „krok 9 z 9” liczba zmian albo „cofnięto 2 z 9”.
- Clip Snapper 2.9.2, Audio Batch Processor 2.3.6, Video Batch Processor 1.2.6 (poprawka w ramach v5): przycisk „Logi”
  zniknął z górnego paska także w Audio Batch Processor i Video Batch Processor (logi są w „Opcjach” → „Logi”);
  nazwa ścieżki w zakładce „Napisy” Clip Snappera nie jest już żółta.
- Clip Snapper 2.9.1, Audio Batch Processor 2.3.5, Video Batch Processor 1.2.5 (poprawka w ramach v5):
  - Clip Snapper: **„Historia”** na górnym pasku (w miejscu przycisku „Logi”; logi są w „Opcjach” → „Logi”) – lista
    kroków z nazwą i godziną, najnowszy na górze. Kliknięcie kroku wraca do stanu po nim, wyszarzone kroki można
    przywrócić; nowa zmiana po cofnięciu usuwa wyszarzone. Pamiętane jest 200 ostatnich kroków, do zamknięcia projektu.
  - Clip Snapper: zaznaczanie ramką – przeciągnięcie po pustym miejscu ścieżek zaznacza klipy (z `Shift` dodaje);
    samo kliknięcie nadal przenosi kursor, a przewijanie podglądu przeciąganiem zostało na podziałce.
  - Clip Snapper: cofnięcie (`Ctrl`+`Z`) po usunięciu pliku z listy przywraca także plik, nie same puste klipy.
  - Clip Snapper: rozpoznawanie mowy nie pokazuje już mylnie „na procesorze”, gdy pracuje karta graficzna;
    równe przyciski w zakładce „Napisy”; włączone przyciski (np. przyciąganie) nie ciemnieją pod kursorem.
  - Clip Snapper: zakładka „Napisy” ma dwa widoki – „Lista” (napisy, szukanie, przesuwanie) i „Wygląd” (wygląd ścieżki).
  - Wszystkie programy: szersza lista kategorii w „Opcjach” (długie nazwy mieszczą się w jednym wierszu).
- Clip Snapper 2.8.0 (poprawka w ramach v5): **rozpoznawanie mowy** – „Rozpoznaj mowę” w zakładce „Napisy” zamienia
  dialog z sekwencji na napisy (opis w części o Clip Snapperze). Pliki (silnik whisper.cpp i model języka) program
  pobiera przy pierwszym użyciu do folderu `speech\`; usuwa się je w „Opcjach” → „Rozpoznawanie mowy”.
- Clip Snapper 2.7.0, Audio Batch Processor 2.3.4, Video Batch Processor 1.2.4 (poprawka w ramach v5): okno „Opcje”
  przebudowane – lista kategorii po lewej, zawartość wybranej po prawej (zamiast jednej długiej listy kart).
  Kategorie: „Ogólne” (język), w Clip Snapperze „Wygląd” (panele, kolory klipów), „Eksport”, „Cache”, na końcu „Logi”.
  Same ustawienia i ich działanie bez zmian.
- Clip Snapper 2.6.1 (poprawka w ramach v5): „Kanały audio” w menu klipu i we „Właściwościach” – lewy albo prawy
  kanał na oba (dźwięk nagrany tylko z jednej strony).

- Clip Snapper 2.6.0 (poprawka w ramach v5): ramka tekstowa – obraz przesuwa się razem z ramką już w trakcie
  przeciągania, uchwyty zmieniają kształt ramki (tekst się zawija; skalowanie z `Shift`), tekst pisze się wprost
  na podglądzie, czcionki i ich style są czytane z systemu; „głowica” nazywa się teraz „kursor” (pionowa linia
  na osi czasu); eksport trafia domyślnie na Pulpit (zmiana i powrót w „Opcjach” → „Eksport”).

- Clip Snapper 2.5.1 (poprawka w ramach v5, przegląd jakości po 2.3.2–2.5.0): ramkę tekstową da się wydłużyć
  w lewo; „Zamień wszystkie” w napisach nie pomija już sąsiednich napisów; odmowy i wyniki operacji na napisach
  są widoczne jako powiadomienie; cięcia ramki tekstowej o innym tekście nie da się „skleić” ze stratą tekstu;
  eksport z bardzo wieloma napisami nie przekracza limitu długości polecenia Windows; ścieżka folderu z apostrofem
  nie psuje wtapiania napisów; zakładki „Sekwencja / Klip / Napisy” zostają widoczne przy przewijaniu;
  wartości liczbowe tekstu, napisów i głośności klipu przeciąga się jak pozostałe; ujednolicone nazwy
  („Resetuj”, „Pozycja”, „Zawijanie %”, „Wczytaj .srt”, „w zakładce „Napisy””).

- Clip Snapper 2.5.0 (poprawka w ramach v5): ramki tekstowe na ścieżkach wideo (`Ctrl`+`T`), z tekstem i wyglądem
  w zakładce „Klip” oraz położeniem, skalą i obrotem jak u klipów wideo.

- Clip Snapper 2.4.0 (poprawka w ramach v5): napisy – ścieżki napisów, dodawanie (`Shift`+`T`), zakładka „Napisy”
  do edycji (tekst, czasy, ostrzeżenia, dzielenie, łączenie, szukaj i zamień, przesunięcie, wygląd ścieżki),
  wczytywanie i zapis .srt, w eksporcie napisy wtopione albo jako plik .srt.

- Clip Snapper 2.3.3, Audio Batch Processor 2.3.3, Video Batch Processor 1.2.3 (poprawka w ramach v5): zaokrąglenie
  głównych paneli i okien 8 px (elementy w środku paneli 6 px). Clip Snapper: nadpisywanie przy przeciąganiu klipów
  (przycisk, `B`), osobne kolory klipów wideo i audio, kolor klipu tylko w menu klipu (usunięty z „Właściwości”),
  „Resetuj” we „Właściwościach” jako sam tekst, „Obcięte %” bez wcięcia.

- Wszystkie programy (Clip Snapper 2.3.2, Audio Batch Processor 2.3.2, Video Batch Processor 1.2.2, poprawka
  w ramach v5): zaokrąglenie głównych paneli 16 px (było 20 px), okna dialogowe też 16 px; tło bez ziarna (szumu);
  krótsze opisy w „Opcjach”. Clip Snapper: menu klipu pod prawym przyciskiem (z kolorem klipu), podpis pod polem
  „Folder w zakładce „Sekwencje”” oddzielony od listy i mniejszy od etykiety.

- Clip Snapper 2.3.1 (poprawka w ramach v5): „Głośność klipu” ma pole do wpisania wartości (0–400%) i przycisk „Resetuj”.

- Clip Snapper 2.3.0 (poprawka w ramach v5): zakładki „Sekwencja” / „Klip” we Właściwościach, kolory klipów,
  usuwanie dowolnej ścieżki, własne nazwy plików eksportu, limit rozmiaru jako przełącznik, odtwarzanie w pętli,
  „Pomoc” zamiast „Skróty”, komunikaty jako krótkie powiadomienia zamiast wiersza pod listą plików,
  ujednolicone nazwy w interfejsie (m.in. „Rozdzielczość” w eksporcie, „Każdy klip osobno”, „Dodaj pliki”,
  „Resetuj”, „kopie podglądu”, „program”).

- Clip Snapper 2.2.0 (poprawka w ramach v5): kadrowanie ramką na podglądzie, zwarte wartości ułożenia
  obrazu zamiast pól, zmiana kadru bez przeskalowania obrazu, foldery plików roboczych.

- Clip Snapper 2.1.0 (poprawka w ramach v5): wartości ułożenia obrazu przeciągane w lewo i w prawo,
  obrót o dowolny kąt, osobna szerokość po wyłączeniu „Proporcje”, usuwanie wszystkich znaczników naraz.

- Clip Snapper 2.0.0, Audio Batch Processor 2.3.1, Video Batch Processor 1.2.1 (poprawka w ramach v5):
  przenoszenie klipów między ścieżkami, znaczniki, wyrównywanie głośności, kadrowanie i obrót klipu,
  eksport samego dźwięku (formaty MP3 i WAV oraz presety „Sam dźwięk”), lista ostatnich projektów
  w menu „Projekt”, przełącznik „Czyść cache przy zamykaniu” (Clip Snapper) i „Czyść logi przy
  zamykaniu” (wszystkie programy; po awarii log zostaje).

- Clip Snapper 1.9.0, Audio Batch Processor 2.3.0, Video Batch Processor 1.2.0.
- Okno „Opcje” (wszystkie programy): trzy wyraźne poziomy – duży tytuł kategorii z opisem, pod nim
  obramowana grupa ustawień, w niej mniejsze nazwy ustawień i szare objaśnienia.
- Clip Snapper: kopie podglądu są o około 30% mniejsze przy porównywalnym obrazie (kodowanie bez
  uproszczeń „fastdecode”, limit 900 kb/s dla 540p i 450 kb/s dla 360p, dźwięk 64 kb/s); podgląd wideo
  nie ma już własnego płaskiego tła – obraz leży bezpośrednio na panelu; krótsza podpowiedź przy
  przycisku zapisu klatki.
- Wersja 4 została przeniesiona do `archiwalne\mimban_process_v4`. Cache i logi v5 zaczynają od zera.

## Zmiany w v4

- Clip Snapper 1.8.0, Audio Batch Processor 2.2.5, Video Batch Processor 1.1.5 (poprawka w ramach v4):
  we wszystkich programach okno „Opcje” w stylu reszty interfejsu (nagłówki sekcji jak w panelu bocznym,
  bez kafelków z ikonami) i zaokrąglone listy rozwijane. W Clip Snapperze: głośność ścieżki w nagłówku
  ścieżki audio, zapis bieżącej klatki do JPG, tryb kopii podglądu „Tylko gdy to konieczne”, wyraźne
  miejsce do wyjmowania sekwencji z folderu, napis na pustej osi czasu nie przesuwa się przy zmianie skali.
- Clip Snapper 1.7.1 (poprawka w ramach v4): miniatury dużych plików (ponad 1,5 GB) powstają ze skoków
  po pliku zamiast czytania całości, kopia podglądu powstaje równocześnie z miniaturami, a nie po nich;
  kopie mają ograniczoną przepływność (mniej więcej połowa dotychczasowego rozmiaru dla szybkiego obrazu,
  np. gier) i nową opcję „Rozmiar kopii podglądu” (540p albo 360p). Kopie w poprzednim formacie
  program usuwa przy starcie.
- Clip Snapper 1.7.0, Audio Batch Processor 2.2.4, Video Batch Processor 1.1.4 (poprawka w ramach v4):
  jeden cache w folderze programów (dane okien przeniesione z `AppData`), przerywanie tworzenia kopii
  podglądu, sprzątanie niedokończonych plików, wykrywanie podmienionego pliku źródłowego, tryb „kopie tylko
  dla dłuższych plików”, jakość 1/4 w tle, cache niezależny od nazwy pliku.

- Wszystkie programy (Clip Snapper 1.6.1, Audio Batch Processor 2.2.3, Video Batch Processor 1.1.3,
  poprawka w ramach v4): nowe okno „Opcje” – szersze, z krzyżykiem zamiast przycisku „Zamknij”,
  sekcje jako karty z ikoną i opisem, zajęte miejsce widoczne od razu przy nagłówku, ustawienia
  w wierszach (opis po lewej, przycisk po prawej), wynik akcji przy karcie, której dotyczy.

- Clip Snapper 1.6.0 (poprawka w ramach v4): oś czasu oddala się do kilku godzin; szybsze wczytywanie
  długich nagrań (miniatury i fala od razu z oryginału, podgląd z oryginału do czasu przygotowania kopii,
  dekodowanie na karcie graficznej) i kilka razy mniejszy cache podglądu (kopie w starym formacie są
  usuwane przy starcie); ikony przy ułożeniu obrazu; jaśniejsze pole folderu sekwencji; „Eksportuj jako”
  zamiast „Co powstanie”; poprawka czarnej klatki na końcu eksportu (ostatnia klatka jest teraz
  przytrzymywana, gdy źródło kończy się o ułamek klatki wcześniej).

- Clip Snapper 1.5.0 (poprawka w ramach v4): usuwanie cięcia, które niczego nie przesunęło (znacznik
  + `Delete`, klip znowu w całości); ścieżki wideo i audio
  dodawane osobno („+” → Wideo + audio / Tylko wideo / Tylko audio), do 4 każdego rodzaju.

- Wszystkie programy: panel „Opcje” z wyborem języka (Polski / English).
- Clip Snapper 1.2.0: rozciągane panele, układ „montażowy” z pionowym paskiem narzędzi, „Resetuj”
  przy ułożeniu obrazu, odznaczanie klipu kliknięciem poza kadrem. Hierarchia przełączników:
  wypełniony jest tylko główny przełącznik „Edycja | Eksport”, zakładki paneli są podkreślane,
  a wybory w formularzach neutralne.
- Clip Snapper 1.4.0 (poprawka w ramach v4): pytanie o niezapisane zmiany przy zamykaniu, presety
  platform i jakości, szacowany rozmiar pliku, wyróżniony folder docelowy, teksty bez kropek-separatorów.
- Audio Batch Processor, Video Batch Processor: tylko panel „Opcje” i język.
- Clip Snapper 1.3.0 (poprawka w ramach v4): dodatkowe ścieżki i warstwy, tworzenie ścieżki przez
  upuszczenie pliku, ukrywanie / wyciszanie / solo ścieżek, podgląd zgodny z kursorem podczas
  skracania, cache obok programu z czyszczeniem i limitem, start bez przywracania sesji,
  ścieżki wypełniające rozciągniętą oś czasu, narzędzia w układzie montażowym zawijane do kolejnej
  kolumny, przewijanie pustej osi czasu, flagi przy językach, jedna nazwa „wysokość ścieżek”.

## Zmiany w v3

- Clip Snapper 1.1.0: split 2–3 wideo, free transform, panel sekwencji z folderami, zapis projektu
  (`.csnap`), układy paneli, powiększenie i jakość podglądu, większe fale dźwięku, kopiuj/wklej
  i duplikowanie klipów, natychmiastowe podpowiedzi, wyciszenie, własny bitrate, limit rozmiaru pliku,
  dźwięk 320 kb/s. Poprawki: usunięta ramka („kreski”) wokół kadru w podglądzie; linia nożyczek nie
  zostaje na osi po zmianie narzędzia ani po cofnięciu.
- Video Batch Processor 1.0.1: dźwięk 320 kb/s.

## Zawartość folderu

| Element | Opis |
|---|---|
| `ClipSnapper.exe` | program |
| `bin\ffmpeg.exe` | silnik audio/wideo – FFmpeg w wersji GPL (z koderem H.264); gdy go brakuje, program pobiera wydanie „essentials” z gyan.dev |
| `cache\` | jedyny cache: `clipsnapper\` (podgląd Clip Snappera) i `wv\` (dane okna programu); można usunąć przy zamkniętym programie – odtworzy się |
| `speech\` | tylko po pobraniu plików rozpoznawania mowy w Clip Snapperze: silnik whisper.cpp (`cpu\`, na komputerze z kartą NVIDIA także `cuda\`) i model języka (`models\`); usuwa się w „Opcjach” → „Rozpoznawanie mowy” |
| `update\` | tylko po pobraniu aktualizacji Clip Snappera: pobrany plik i poprzednia wersja programu; można usunąć przy zamkniętym programie |
| `logs\` | logi `clip_…log`, 30 ostatnich |
| `docs\README.md` | ten plik |
| `src\src.zip` | kod źródłowy (Go) w `clipsnapper\`; `build.sh` buduje program |

## Logi (debug)

Każdy log zawiera: wersję aplikacji i systemu, wersję i możliwości ffmpeg, akcje interfejsu, parametry
każdego pliku, pełne polecenie ffmpeg, czas, wynik weryfikacji pliku wynikowego, ostrzeżenia i pełny
komunikat błędu, podsumowanie każdej konwersji, błędy interfejsu oraz ślad stosu przy awarii (także w wątkach
pobocznych). Na początku: czasy etapów startu i uwaga, gdy poprzednia sesja nie zamknęła się poprawnie; na końcu:
podsumowanie sesji. Szybkie szukanie problemów: wyszukaj `ERROR`, `WARN`, `FAILED`, `USER MARK` (znacznik
z `Ctrl`+`Shift`+`M` w Clip Snapperze) albo `previous session`.
Wydajność (od 0.2.1-beta): `what took the time` (etapy przygotowania pliku), `[load]` (obciążenie procesora, procesy
robocze, wolna pamięć), `[decoding]` (czym dekodowany jest dany rodzaj filmu – przy każdym pliku), `the window decodes
by itself` (które rodzaje filmu okno odtwarza bez kopii), `live exec (for …)` (kto prosił o obraz prosto z filmu),
`stood still` (okno nie odpowiadało).

**Tryb debugowania** („Opcje” → „Logi” → „Tryb debugowania”) jest **domyślnie wyłączony** – nowa instalacja i nowy folder
zaczynają bez niego (sprawdza to test `t_c2dbg.py`). Włączony dopisuje do logu wiersze `act …` (kliknięcia, zmiany pól)
i pokazuje znacznik „Debug” w górnym pasku. Ustawienie jest zapisane w `%LOCALAPPDATA%\Mimban\settings.json`, wspólnym
dla wszystkich folderów programu – kto go kiedyś włączył, ma go włączonego także w nowym folderze, dopóki go nie wyłączy.

## Wymagania

Windows 10/11 x64, Microsoft Edge WebView2 Runtime (wbudowany w Windows 11).

## Licencje składników

- FFmpeg: GPL v3 (`bin\FFMPEG_LICENSE.txt`) – osobny program uruchamiany przez Clip Snappera.
- sherpa-onnx (github.com/k2-fsa/sherpa-onnx), Apache 2.0, z modelami pyannote segmentation 3.0 (MIT) i 3D-Speaker CAM++ (Apache 2.0) – pobierane osobno na życzenie.
- whisper.cpp (github.com/ggml-org/whisper.cpp), MIT, i modele Whisper (OpenAI), MIT – pobierane osobno na życzenie, nie są częścią paczki.
- Ikony: Phosphor Fill (phosphoricons.com), MIT, i ikony narysowane dla programu; w oknie „Opcje” zapasowo Lucide (lucide.dev), ISC.
- Kroje pisma: Roboto (okno programu), SIL OFL, i Plus Jakarta Sans (napisy i ramki tekstowe w filmie), SIL OFL.
- go-webview2 (github.com/jchv/go-webview2), MIT – z dopisaną obsługą przeciągania plików.

## Budowanie ze źródeł

Wymagany Go ≥ 1.24: rozpakuj `src\src.zip`, potem `cd src && ./build.sh`.
Testy (Linux, Chrome, Playwright): `src/tests/README.md`.
