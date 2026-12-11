# Polityka prywatności

_Zaktualizowano: 11 grudnia 2026_

Ta aplikacja służy do zapisywania treningów, pomiarów ciała i żywienia. Tutaj prostym językiem opisano, jakie dane przechowuje, dokąd trafiają i jak je usunąć. Tylko to, co aplikacja naprawdę robi.

## Kto odpowiada za dane

Administrator danych: Kiryl Kudlach, osoba prywatna, niezależny programista w Polsce.

Kontakt: kudlachkiryl@gmail.com.

## W skrócie

- Bez konta wszystko zostaje na Twoim urządzeniu.
- Z kontem treningi, pomiary, zdjęcia postępów i dziennik żywienia synchronizują się z serwerem w UE.
- Funkcje AI wysyłają Twoje zapytanie do Groq (USA). Imię, e-mail i zdjęcia nie są wysyłane.
- Brak reklam, analityki, raportów o błędach i śledzenia. Danych nie sprzedajemy.
- Konto i wszystkie dane możesz usunąć w samej aplikacji.

## Co zostaje tylko na urządzeniu

Te dane nigdy się nie synchronizują i nie opuszczają telefonu:

- ustawienia aplikacji;
- historia czatów z AI (poza odpowiedzią, którą zgłosisz, zob. „AI”) i Twoje zgody na AI;
- płeć i data urodzenia;
- cel kroków;
- ustawienia automatycznej kopii (Ustawienia → Automatyczna kopia);
- pamięć podręczna produktów z Open Food Facts;
- znaczniki wprowadzenia do aplikacji.

W trybie gościa (bez konta) na urządzeniu zostaje wszystko. Wychodzą tylko zapytania do AI i Open Food Facts, które sam uruchamiasz; AI wymaga konta.

## Konto

Zalogować się można e-mailem i hasłem albo przez Google, Facebook, VK ID lub Yandex ID (dostępne są tylko przyciski widoczne w aplikacji). Logowanie obsługuje Supabase: przechowuje Twój e-mail oraz, przy logowaniu przez jedną z tych usług, podstawowe dane profilu, które ona przekazuje (imię, e-mail, link do zdjęcia profilowego, identyfikator konta). Wiadomości do logowania (potwierdzenie adresu, reset hasła) są wysyłane na Twój adres wyłącznie w tym celu, przez usługę pocztową Resend (Resend, Inc., USA). Resend otrzymuje Twój adres e-mail i treść wiadomości oraz przechowuje dziennik wysyłki do 30 dni.

Token sesji jest zapisany na Twoim urządzeniu.

## Synchronizacja z serwerem

Gdy jesteś zalogowany, na serwer trafiają:

- treningi i Twoje ćwiczenia;
- plany i programy;
- pomiary ciała;
- dziennik żywienia, Twoje produkty i ustawienia żywienia.

Synchronizuje PowerSync, a dane są w Supabase (Postgres), region: UE, Frankfurt. Region PowerSync: UE, Irlandia.

Zabezpieczenia na poziomie wierszy sprawiają, że każdy widzi tylko swoje dane. Dane z trybu gościa są wysyłane na serwer przy pierwszym logowaniu.

## Zdjęcia postępów

Aplikacja odczytuje tylko zdjęcia, które sam wybierzesz.

Po zalogowaniu zdjęcia trafiają do prywatnego magazynu Supabase Storage, do osobnego folderu Twojego użytkownika. Bez konta zostają na urządzeniu.

## Dane o zdrowiu i Twoja zgoda

Waga, pomiary ciała, zdjęcia postępów, treningi i dziennik żywienia są danymi dotyczącymi zdrowia. Prawo (RODO, art. 9 ust. 2 lit. a) wymaga Twojej wyraźnej zgody na ich przechowywanie.

Przed rejestracją lub logowaniem zaznaczasz pole wyboru: zgadzasz się, aby te dane były przechowywane na serwerze w celu synchronizacji. Bez tego nie zalogujesz się, ale tryb gościa działa w pełni.

Zgodę możesz wycofać w każdej chwili: wyloguj się i usuń konto (Ustawienia → Konto). Dane na serwerze zostaną skasowane.

## Funkcje AI

AI to „Trener AI”, „Dietetyk AI” oraz AI w bibliotece ćwiczeń (akcja „Nie to? Zapytaj AI”: wyszukiwanie i szkic ćwiczenia). Działają tylko po zalogowaniu.

Zapytanie przechodzi przez naszą funkcję Supabase Edge do usługi Groq (USA). Wysyłane jest:

- Twoje pytanie lub fraza wyszukiwania (w wyszukiwaniu maksymalnie 200 znaków);
- kilka ostatnich wypowiedzi z czatu.

Domyślnie, po Twojej zgodzie na AI, wysyłane jest też (możesz to wyłączyć u góry czatu lub w Ustawienia → AI):

- dla trenera, gdy włączone jest „Uwzględnij moją historię”: podsumowanie treningów z 8 tygodni (ćwiczenia, najlepsze ciężary, liczba treningów);
- dla dietetyka, gdy włączone jest „Uwzględnij mój dziennik”: Twój cel i sumy kalorii oraz makroskładników z 7 dni, bez listy produktów.

Tylko jeśli sam włączysz „Uwzględnij moje parametry”: wzrost, waga, płeć i wiek.

Nie wpisuj na czacie danych osobowych, którymi nie chcesz się dzielić: treść wiadomości jest wysyłana w takiej postaci, w jakiej ją napiszesz.

Jeśli pod odpowiedzią AI naciśniesz „Zgłoś odpowiedź” i potwierdzisz, treść tej odpowiedzi, rodzaj czatu (trener lub dietetyk) i Twój identyfikator użytkownika zostaną zapisane na naszym serwerze (Supabase, UE, Frankfurt), aby deweloper mógł przejrzeć obraźliwe odpowiedzi i ulepszyć aplikację. Twoje pytanie nie jest wysyłane. Zgłoszenia są usuwane razem z kontem.

Nigdy nie wysyłamy: imienia, e-maila, identyfikatora użytkownika, zdjęć ani innych pomiarów.

W Groq włączono Zero Data Retention: zapytania nie są zapisywane ani używane do trenowania.

Serwer zapisuje tylko dzienny licznik użycia (identyfikator użytkownika, dzień, rodzaj, liczba) na potrzeby limitów. Jest usuwany razem z kontem.

Odpowiedzi AI nie są poradą medyczną.

## Wyszukiwanie produktów (Open Food Facts)

Tylko gdy klikniesz wyszukiwanie lub zeskanujesz kod kreskowy, tekst zapytania lub kod oraz adres IP urządzenia trafiają do openfoodfacts.org. To otwarta baza produktów spożywczych tworzona przez wolontariuszy.

Wyszukane produkty są zapamiętywane na urządzeniu.

## Kroki i Health Connect

Na Androidzie aplikacja może odczytywać liczbę kroków z Health Connect (uprawnienia READ_STEPS i READ_HEALTH_DATA_HISTORY), tylko do odczytu.

Kroki są jedynie wyświetlane. Nie zapisują się w bazie aplikacji, nie są nigdzie wysyłane i nie używa ich AI.

Dostęp wyłączysz w ustawieniach Health Connect.

## Aparat

Aparat służy tylko do skanowania kodów kreskowych. Żadne obrazy nie są zapisywane.

## Powiadomienia

Powiadomienia są wyłącznie lokalne: tworzy je samo urządzenie. Nie używamy tokenów push.

## Eksport i kopie zapasowe

Dane możesz wyeksportować do JSON lub CSV przez systemowe menu udostępniania (Ustawienia → Eksport i import). Na Androidzie można włączyć automatyczną kopię do wybranego folderu.

Te pliki trafiają tam, gdzie je wyślesz. Dalej to Ty za nie odpowiadasz.

## Bez śledzenia

W aplikacji nie ma analityki, raportów o błędach, reklam ani śledzenia. Danych nie sprzedajemy.

## Jak długo przechowujemy dane

Dane na serwerze są przechowywane, dopóki ich nie usuniesz lub dopóki istnieje konto.

Liczniki użycia AI i zgłoszenia odpowiedzi AI są przechowywane do usunięcia konta.

Dostawcy usług serwerowych przechowują krótkie logi techniczne (czas zapytania, błędy) przez ograniczony czas ustalany przez dostawcę.

Dane na urządzeniu zostają, dopóki ich nie usuniesz lub nie odinstalujesz aplikacji.

## Usuwanie konta i danych

W aplikacji: Ustawienia → Konto → „Usuń konto i wszystkie dane”. To usuwa:

- konto;
- wszystkie zsynchronizowane dane, zdjęcia i zgłoszenia odpowiedzi AI na serwerze;
- dane osobowe na urządzeniu (płeć, data urodzenia, czaty i zgody AI, cel kroków, ustawienia automatycznej kopii, zgoda na przechowywanie na serwerze);
- pliki zdjęć postępów i pamięć podręczną wyszukiwania produktów na urządzeniu.

Pliki wyeksportowane lub zapisane automatyczną kopią poza aplikacją nie są usuwane: usuwasz je sam.

Przed usunięciem możesz zapisać dane: Ustawienia → Eksport i import. Usunięcia nie można cofnąć.

## Twoje prawa

Masz prawo do:

- dostępu do swoich danych i otrzymania ich kopii;
- sprostowania danych;
- usunięcia danych;
- ograniczenia przetwarzania lub sprzeciwu wobec niego;
- wycofania zgody w dowolnym momencie;
- wniesienia skargi do polskiego organu nadzorczego: Prezesa Urzędu Ochrony Danych Osobowych (UODO).

Wiele z tego zrobisz w samej aplikacji. W pozostałych sprawach napisz na kudlachkiryl@gmail.com.

## Wiek

Z aplikacji można korzystać od 16. roku życia. Jeśli masz mniej lat, nie zakładaj konta.

## Przekazywanie danych do USA

Jeśli wybierzesz logowanie przez Google, Facebook (Meta), VK ID (VK, Rosja) lub Yandex ID (Yandex, Rosja), ta usługa potwierdza Twoją tożsamość zgodnie z własną polityką prywatności, a Supabase otrzymuje Twój e-mail i podstawowe dane profilu. Aplikacja nie przekazuje tym usługom nic więcej.

Wiadomości do logowania są wysyłane przez Resend (USA): otrzymuje on Twój adres e-mail i treść wiadomości i przetwarza je zgodnie z własnymi warunkami przetwarzania danych.

Dane na potrzeby funkcji AI trafiają do Groq w USA. Przekazanie odbywa się na podstawie warunków przetwarzania danych tego dostawcy (standardowe klauzule umowne).

Dane w Supabase są w UE (Frankfurt). Region PowerSync: UE, Irlandia.

## Zmiany polityki

Jeśli aplikacja zacznie przetwarzać dane inaczej, zaktualizuję ten tekst i datę na górze. Aktualna wersja jest zawsze w Ustawienia → Prywatność.

## Kontakt

W sprawach dotyczących danych pisz na kudlachkiryl@gmail.com.

Administrator: Kiryl Kudlach.
