# Polityka prywatności

_Zaktualizowano: 19 grudnia 2026_

Silovo to aplikacja do zapisywania treningów, pomiarów ciała i odżywiania. Ta polityka wyjaśnia, jakie informacje zbieramy, do czego ich potrzebujemy, komu je przekazujemy i jak możesz nimi zarządzać.

## Najważniejsze w skrócie

- Bez konta wszystkie dane zostają na Twoim urządzeniu.
- Z kontem treningi, pomiary, zdjęcia postępów i dziennik żywienia synchronizują się z serwerem w UE.
- Funkcje AI wysyłają Twoje zapytanie na serwery w USA. Imię, e-mail i zdjęcia postępów nie są wysyłane. Zdjęcie posiłku jest wysyłane tylko wtedy, gdy sam rozpoznajesz danie ze zdjęcia.
- W aplikacji nie ma reklam ani analityki. Gdy aplikacja się zawiesi, techniczny raport o błędzie trafia do Sentry w UE; możesz to wyłączyć w Ustawienia → O aplikacji. Nie sprzedajemy danych.
- Konto i wszystkie dane możesz usunąć w samej aplikacji.

## Kim jesteśmy

Silovo tworzy Kiryl Kudlach, niezależny programista z Polski. W tej polityce „my” oznacza jego. Jest administratorem Twoich danych i odpowiada za nie jako osoba prywatna.

Napisz do nas na kudlachkiryl@gmail.com.

## Co zostaje tylko w Twoim telefonie

Te informacje nigdy nie są synchronizowane i nie opuszczają telefonu:

- ustawienia aplikacji;
- historia czatów z AI i Twoje zgody na AI (poza odpowiedzią, którą zgłosisz, więcej w części o AI);
- cele kroków i wody;
- ustawienia automatycznej kopii;
- pamięć podręczna produktów z Open Food Facts;
- znaczniki obejrzanego wprowadzenia i wskazówek.

Bez konta wszystko zostaje na urządzeniu. Wychodzą z niego tylko zapytania, które uruchamiasz sam: wyszukiwanie w Open Food Facts i zapytania do AI (AI wymaga konta).

## Jak działa wersja webowa

Silovo działa też w przeglądarce pod adresem app.gettreno.com. Strony wersji webowej dostarcza Cloudflare (Cloudflare, Inc., USA). Jak każdy hosting stron, Cloudflare widzi Twój adres IP i dane przeglądarki, gdy strony się ładują. Nie otrzymuje Twoich treningów ani innych danych aplikacji: przy koncie trafiają one do Supabase i PowerSync, tak jak z aplikacji na telefonie.

W przeglądarce aplikacja przechowuje dane w pamięci przeglądarki na tym urządzeniu, tak jak aplikacja na telefonie przechowuje je na telefonie. Wyczyszczenie danych tej strony w przeglądarce usuwa je tam; przy koncie zsynchronizowane dane zostają na serwerze.

Kroki z Health Connect nie są dostępne w przeglądarce.

## Jakich danych potrzebujemy do konta

Konto możesz założyć przez e-mail i hasło albo zalogować się przez Google, Facebook, VK ID lub Yandex ID. Aplikacja pokazuje tylko sposoby dostępne w danej chwili.

Logowanie obsługuje Supabase. Przechowuje Twój e-mail, a przy logowaniu przez inną usługę także dane profilu, które ta usługa przekazuje: imię, e-mail, link do zdjęcia profilowego i identyfikator konta. Imię i zdjęcie widać na ekranie konta. Zdjęcie ładuje się z serwerów usługi, przez którą się logujesz.

E-maile z potwierdzeniem adresu i resetem hasła wysyłamy przez usługę pocztową Resend (Resend, Inc., USA). Resend otrzymuje Twój adres e-mail i treść wiadomości i przechowuje dziennik wysyłki do 30 dni. Innych e-maili nie wysyłamy.

Token sesji jest przechowywany na Twoim urządzeniu.

## Co przechowujemy na serwerze

Gdy się zalogujesz, na serwer trafiają:

- treningi i Twoje ćwiczenia;
- plany i programy;
- pomiary ciała, płeć i data urodzenia;
- dziennik żywienia (także wypitą wodę), Twoje produkty i ustawienia żywienia.

Synchronizację obsługuje PowerSync (region UE, Irlandia). Dane są przechowywane w Supabase (Postgres, region UE, Frankfurt).

Baza pokazuje każdemu użytkownikowi tylko jego własne wpisy. Dane utworzone bez konta trafiają na serwer przy pierwszym logowaniu.

## Jak postępujemy ze zdjęciami postępów

Aplikacja ma dostęp tylko do zdjęć, które sam wybierzesz.

Z kontem zdjęcia trafiają do prywatnego magazynu Supabase Storage, do osobnego folderu Twojego użytkownika. Bez konta zostają na urządzeniu.

## Dlaczego prosimy o zgodę na dane o zdrowiu

Waga, pomiary ciała, zdjęcia postępów, treningi i dziennik żywienia to dane o zdrowiu. Aby przechowywać je na serwerze, potrzebujemy Twojej wyraźnej zgody (RODO, art. 9 ust. 2 lit. a).

Przy rejestracji lub logowaniu zaznaczasz pole i zgadzasz się, że te dane są przechowywane na serwerze w celu synchronizacji. Bez zgody nie można się zalogować, ale bez konta aplikacja działa w pełni.

Zgodę możesz wycofać w dowolnym momencie. Usuń konto w Ustawienia → Konto, a dane na serwerze zostaną skasowane.

Wycofanie zgody nie wpływa na zgodność z prawem przetwarzania, które odbyło się przed jej wycofaniem.

## Jak działają funkcje AI

AI działa w czterech miejscach: „Trener AI”, „Dietetyk AI”, biblioteka ćwiczeń (akcja „Nie to? Zapytaj AI” wyszukuje ćwiczenie lub proponuje szkic nowego) i przycisk „Zdjęcie” w dzienniku posiłków. Te funkcje działają tylko po zalogowaniu.

Zapytanie przechodzi przez naszą funkcję Supabase Edge do usługi AI na serwerach w USA. Wysyłamy:

- Twoją wiadomość lub zapytanie wyszukiwania (w wyszukiwaniu do 200 znaków);
- kilka ostatnich wiadomości z czatu.

Po wyrażeniu zgody na AI domyślnie wysyłane jest też podsumowanie. Możesz je wyłączyć u góry czatu lub w Ustawienia → AI:

- do trenera, gdy włączone jest „Uwzględnij moją historię”: treningi z 8 tygodni (ćwiczenia, najlepsze ciężary, liczba treningów);
- do dietetyka, gdy włączone jest „Uwzględnij mój dziennik”: Twój cel oraz sumy kalorii i makroskładników z 7 dni, bez listy produktów.

Wzrost, waga, płeć i wiek są wysyłane tylko wtedy, gdy sam włączysz „Uwzględnij moje parametry”.

Przycisk „Zdjęcie” wysyła zdjęcie posiłku, zmniejszone na telefonie. AI rozpoznaje na nim produkty i szacuje gramy, kalorie i makroskładniki, a Ty sprawdzasz wynik przed zapisaniem. Nie przechowujemy zdjęcia na serwerze ani w logach. Zdjęcia wymagają tej samej zgody co dietetyk AI. Nie fotografuj ludzi ani dokumentów.

Nigdy nie wysyłamy imienia, e-maila, ID użytkownika, zdjęć postępów ani innych pomiarów. Wiadomość jest wysyłana tak, jak ją napiszesz, więc nie wpisuj w czacie niczego, czym nie chcesz się dzielić.

Zgodę na AI możesz wycofać w Ustawienia → AI. Potem zapytania do trenera i dietetyka ani zdjęcia posiłków nie są już wysyłane.

Usługa AI działa w trybie bez przechowywania danych: zapytania nie są zapisywane ani używane do trenowania.

Jeśli pod odpowiedzią AI dotkniesz „Zgłoś odpowiedź” i potwierdzisz, zapiszemy na naszym serwerze (Supabase, UE, Frankfurt) treść tej odpowiedzi, rodzaj czatu i Twoje ID użytkownika. Na ich podstawie sprawdzamy obraźliwe odpowiedzi. Twoje pytanie nie jest wysyłane.

Na potrzeby dziennych limitów serwer przechowuje licznik zapytań: ID użytkownika, dzień, rodzaj zapytania i ich liczbę. Zgłoszenia i licznik są usuwane razem z kontem.

Odpowiedzi AI nie są poradą medyczną.

## Jak działa wyszukiwanie produktów

Gdy szukasz produktu lub skanujesz kod kreskowy, tekst zapytania lub kod i adres IP urządzenia trafiają do openfoodfacts.org. Open Food Facts to otwarta baza produktów tworzona przez wolontariuszy. Bez Twojej akcji nic tam nie jest wysyłane.

Znalezione produkty są zapisywane w pamięci podręcznej urządzenia.

## Jak używamy kroków z Health Connect

Na Androidzie aplikacja może odczytywać liczbę kroków z Health Connect. Prosi tylko o odczyt (READ_STEPS i READ_HEALTH_DATA_HISTORY).

Kroki są tylko wyświetlane na ekranie. Nie zapisujemy ich w bazie, nigdzie nie wysyłamy i nie przekazujemy AI.

Dostęp możesz wyłączyć w ustawieniach Health Connect.

## Do czego służy aparat

Aparat służy do skanowania kodów kreskowych oraz, gdy naciśniesz przycisk „Zdjęcie”, do sfotografowania posiłku do rozpoznania. Aplikacja nie zapisuje tych zdjęć.

## Jakie powiadomienia wysyła aplikacja

Wszystkie powiadomienia tworzy Twoje urządzenie: przypomnienia o treningach, o końcu przerwy i o kopii zapasowej. Nie używamy tokenów push.

## Co dzieje się z wyeksportowanymi plikami

Dane możesz wyeksportować do JSON lub CSV przez systemowe menu „Udostępnij” (Ustawienia → Eksport i import). Na Androidzie możesz włączyć automatyczną kopię do wybranego folderu.

Pliki trafiają tam, dokąd je wyślesz. Od tej chwili odpowiadasz za nie Ty.

## Czego nie robimy

W aplikacji nie ma reklam, analityki ani śledzenia. Nie sprzedajemy Twoich danych i nie przekazujemy ich reklamodawcom.

Raporty o awariach. Gdy aplikacja się zawiesi lub napotka błąd, wysyła techniczny raport do Sentry, abyśmy mogli go naprawić. Raport zawiera sam błąd i miejsce w kodzie, w którym wystąpił, wersję aplikacji, model urządzenia i wersję systemu oraz ekrany otwarte tuż przed błędem. Nie zawiera Twojego imienia, e-maila, identyfikatora konta, treningów, pomiarów, dziennika, zdjęć ani zrzutów ekranu. Adres IP służy do dostarczenia raportu, ale nie jest zapisywany. Raporty możesz wyłączyć w Ustawienia → O aplikacji → „Wysyłaj raporty o awariach”.

## Na jakiej podstawie przetwarzamy dane

- Konto, logowanie, e-maile do logowania, synchronizacja, wyszukiwanie produktów i wyszukiwanie ćwiczeń z AI: bez tego aplikacja nie zrobi tego, o co prosisz (wykonanie umowy, RODO, art. 6 ust. 1 lit. b).
- Dane o zdrowiu na serwerze: Twoja wyraźna zgoda (art. 9 ust. 2 lit. a), więcej w części o danych o zdrowiu.
- Trener AI, dietetyk AI i rozpoznawanie posiłków ze zdjęcia: Twoja zgoda, o którą aplikacja prosi przed pierwszą wiadomością (art. 6 ust. 1 lit. a). Podsumowanie treningów lub dziennika i Twoje parametry to dane o zdrowiu, więc jest to też wyraźna zgoda na ich wysłanie do usługi AI (art. 9 ust. 2 lit. a).
- Raporty o awariach: nasz prawnie uzasadniony interes w znajdowaniu i naprawianiu błędów aplikacji (art. 6 ust. 1 lit. f); możesz w każdej chwili wnieść sprzeciw, wyłączając je w Ustawienia → O aplikacji.
- Zgłoszenia odpowiedzi AI i licznik zapytań: nasz prawnie uzasadniony interes w ochronie usługi przed nadużyciami i analizie szkodliwych odpowiedzi (art. 6 ust. 1 lit. f).

Nie musisz podawać nam żadnych danych. Bez konta i bez zgód aplikacja działa, niedostępne są tylko synchronizacja i AI.

## Komu i dokąd przekazujemy dane

Supabase przechowuje dane w UE (Frankfurt), a PowerSync działa w UE (Irlandia). Raporty o awariach przechowuje Sentry (Functional Software, Inc., USA) w swoim regionie UE (Niemcy); warunki przetwarzania danych Sentry obejmują standardowe klauzule umowne UE.

Jeśli logujesz się przez Google, Facebook (Meta), VK ID (VK, Rosja) lub Yandex ID (Yandex, Rosja), ta usługa potwierdza Twoją tożsamość zgodnie z własną polityką prywatności, a Supabase otrzymuje e-mail i dane profilu. Niczego więcej tym usługom nie przekazujemy.

Część danych jest przetwarzana w USA:

- strony wersji webowej dostarcza Cloudflare. Widzi Twój adres IP i dane przeglądarki podczas ładowania stron i przetwarza je zgodnie ze swoimi warunkami przetwarzania danych, które opierają się na Ramach ochrony danych UE-USA i standardowych klauzulach umownych UE;
- e-maile do logowania wysyła Resend. Otrzymuje Twój adres e-mail i treść wiadomości i przetwarza je zgodnie ze swoimi warunkami przetwarzania danych, które obejmują standardowe klauzule umowne UE;
- zapytania do AI przetwarza usługa AI na serwerach w USA. Przekazanie odbywa się na podstawie standardowych klauzul umownych w warunkach przetwarzania danych dostawcy.

Kopię tych klauzul możesz otrzymać, pisząc na kudlachkiryl@gmail.com.

## Jak długo przechowujemy dane

Dane na serwerze są przechowywane, dopóki istnieje konto lub dopóki sam ich nie usuniesz.

Liczniki zapytań do AI i zgłoszenia odpowiedzi AI są przechowywane do usunięcia konta.

Raporty o awariach są usuwane automatycznie po 30 dniach.

Dostawcy usług serwerowych przechowują krótkie logi techniczne (czas zapytania, błędy) przez okres, który sami ustalają.

Dane na urządzeniu zostają, dopóki ich nie usuniesz lub nie odinstalujesz aplikacji.

## Jak usunąć konto i dane

Otwórz Ustawienia → Konto i dotknij „Usuń konto i wszystkie dane”. Zostaną usunięte:

- konto;
- wszystkie zsynchronizowane dane, zdjęcia i zgłoszenia odpowiedzi AI na serwerze;
- dane osobowe na urządzeniu (czaty i zgody AI, cele kroków i wody, ustawienia automatycznej kopii, zgoda na przechowywanie na serwerze);
- pliki zdjęć postępów i pamięć podręczna wyszukiwania produktów na urządzeniu.

Pliki wyeksportowane lub zapisane automatyczną kopią poza aplikacją zostają. Usuwasz je sam.

Przed usunięciem możesz zapisać dane w Ustawienia → Eksport i import. Usunięcia nie można cofnąć.

## Twoje prawa

Masz prawo do:

- dostępu do swoich danych i otrzymania ich kopii;
- sprostowania danych;
- usunięcia danych;
- otrzymania swoich danych w formacie do odczytu maszynowego (Ustawienia → Eksport i import, JSON lub CSV);
- ograniczenia przetwarzania lub sprzeciwu wobec niego;
- wycofania zgody w dowolnym momencie;
- wniesienia skargi do polskiego organu nadzorczego: Prezesa Urzędu Ochrony Danych Osobowych (UODO).

Wiele z tego zrobisz w samej aplikacji. W pozostałych sprawach napisz do nas na kudlachkiryl@gmail.com.

## Minimalny wiek

Silovo jest przeznaczone dla osób od 16 lat. Jeśli masz mniej niż 16 lat, nie zakładaj konta.

## Jak informujemy o zmianach

Jeśli zaczniemy przetwarzać dane inaczej, zaktualizujemy tę politykę i datę na górze. Aktualna wersja jest zawsze w Ustawienia → Prywatność.

## Jak się z nami skontaktować

Jeśli masz pytania o tę politykę lub swoje dane, napisz na kudlachkiryl@gmail.com.

Administrator danych: Kiryl Kudlach.
