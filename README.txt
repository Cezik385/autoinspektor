AutoInspektor Professional — pakiet aktualizacyjny

ZAKRES
- Zachowano dotychczasowe ekrany i funkcje wersji 2.0.
- Dodano zakładkę „Badanie”: tylko termin następnego badania technicznego, zmiana i usunięcie terminu.
- Dodano zakładkę „Polisy”: OC, AC, NNW, Assistance i ochrona prawna; ubezpieczyciel, numer polisy, okres ochrony, koszt, uwagi i opcjonalny dokument PDF/zdjęcie.
- Nowe dane są zapisywane razem z dotychczasowymi w localStorage pod kluczem autoinspektor_v2_data.
- Dotychczasowe pola cars, reminders, repairs, inspections i documents pozostają zachowane. Dodano inspectionDates i policies.
- Nie dodano automatycznych powiadomień systemowych.

WAŻNE — PRZED AKTUALIZACJĄ
1. Otwórz aktualną aplikację na urządzeniu, na którym są Twoje dane.
2. Wejdź w Więcej → Eksportuj kopię JSON.
3. Zachowaj pobrany plik JSON poza Safari/iPhonem.
4. Nie czyść danych Safari i nie odinstalowuj PWA przed sprawdzeniem kopii.

WDROŻENIE NA GITHUB PAGES
1. Rozpakuj ten ZIP na komputerze.
2. Otwórz repozytorium cezik385/autoinspektor.
3. Wgraj pliki z paczki: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
4. Zatwierdź zmiany (Commit changes).
5. Po opublikowaniu otwórz aplikację i sprawdź, czy stare auta, przypomnienia, naprawy, inspekcje i dokumenty nadal są widoczne.
6. Sprawdź zakładki Badanie i Polisy, dodając testowy wpis.
7. Dopiero po potwierdzeniu działania usuń testowe wpisy.

ODTWARZANIE DANYCH
Nowa wersja zachowuje ten sam klucz localStorage i rozszerza strukturę bez usuwania starych pól. Jeśli dane nie są widoczne, nie dodawaj nowych wpisów i nie importuj przypadkowej kopii. Najpierw użyj wcześniej wyeksportowanego JSON w zakładce Więcej → Importuj kopię JSON.

OGRANICZENIA
Dane są lokalne dla przeglądarki/urządzenia. Eksportuj regularnie kopię JSON. Dokumenty polis są ograniczone do 2 MB na plik. Terminy są pokazywane w aplikacji, ale ta wersja nie wysyła automatycznych powiadomień iOS/Android.
