AUTOINSPEKTOR — AKTUALIZACJA

ZAKRES
- Zachowano dotychczasowe moduły A (Pulpit) i B (serwis) oraz ich dotychczasowe dane i funkcje.
- Dodano moduł „Badanie”: wyłącznie termin następnego badania technicznego, możliwość zmiany i usunięcia terminu.
- Dodano moduł „Polisy”: OC, AC, NNW, Assistance i ochrona prawna. Każdy rodzaj ochrony można zapisać osobno wraz z ubezpieczycielem, numerem polisy, okresem ochrony, kosztem, uwagami i opcjonalnym dokumentem.
- Na pulpicie pokazane są najbliższe terminy badań i końca ochrony ubezpieczeniowej.
- Nazwa aplikacji: AutoInspektor.

DANE
- Aplikacja używa dotychczasowego klucza localStorage: autoinspektor_v2_data.
- Nowe pola inspectionDates i policies są dodawane bez usuwania istniejących pól.
- Ponieważ użytkownik potwierdził, że nie ma jeszcze danych do zachowania, można wdrożyć aktualizację bez eksportu kopii.
- Dane pozostają lokalne w przeglądarce/urządzeniu; nie są synchronizowane między urządzeniami.

WDROŻENIE
1. Rozpakuj ZIP na komputerze.
2. Otwórz repozytorium GitHub AutoInspektor.
3. Wgraj i zastąp pliki: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
4. Zatwierdź zmiany (Commit changes).
5. Jeśli GitHub Pages jest wyłączone po ustawieniu repozytorium jako prywatnego, sama zmiana plików nie przywróci strony. Potrzebny będzie hosting dla publicznej aplikacji albo plan GitHub obsługujący Pages z prywatnego repozytorium.
6. Po publikacji otwórz stronę aplikacji w Safari i odśwież ją. Jeśli stara wersja jest buforowana, zamknij aplikację i otwórz stronę ponownie.

UWAGI
- Terminy są prezentowane w aplikacji, ale ta wersja nie wysyła automatycznych powiadomień systemowych iOS/Android.
- Dokument polisy: maksymalnie 2 MB na plik.
- Przed użyciem na innym urządzeniu trzeba przenieść dane przez eksport/import JSON.
