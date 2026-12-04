# DriveNow - Zespół 67

![CI](https://github.com/swkdjiu/upd-projekt-zespol-67/actions/workflows/ci.yml/badge.svg)

## Opis aplikacji
DriveNow to aplikacja webowa do krótkoterminowego wynajmu samochodów, stworzona dla kierowców poszukujących szybkiego dostępu do aut w mieście oraz administratorów floty. Rozwiązuje problem papierowych protokołów odbioru i zwrotu pojazdu, przenosząc cały proces rezerwacji i weryfikacji stanu auta do przeglądarki. Użytkownicy mogą przeglądać dostępne samochody, rezerwować je na wybrane godziny oraz przesyłać zdjęcia pojazdu przed i po zakończeniu jazdy.

## Wymagania minimalne
| Wymaganie | Realizacja w aplikacji DriveNow |
| :--- | :--- |
| **Logowanie z rolami** | Autoryzacja przez Firebase Authentication z podziałem na role: Administrator floty (dodawanie aut, weryfikacja zgłoszeń) oraz Klient (rezerwacja i wynajem pojazdów). |
| **Dane użytkownika** | Przechowywanie profilu kierowcy (imię, nazwisko, numer prawa jazdy, historia rezerwacji i status konta) w bazie danych. |
| **Upload plików** | Przesyłanie zdjęć stanu karoserii i wnętrza auta przed rozpoczęciem oraz po zakończeniu wynajmu (zapis w Azure Blob Storage / Firebase Storage). |
| **Akcja po zdarzeniu** | Automatyczne powiadomienie (zdarzenie/trigger) po potwierdzeniu rezerwacji, zbliżającym się końcu czasu wynajmu lub zgłoszeniu uszkodzenia. |
| **Frontend + API** | Aplikacja kliencka (SPA) komunikująca się z REST API (Azure Functions / Node.js) obsługującym rezerwacje, flotę pojazdów i użytkowników. |
| **Scenariusz zwiększonego ruchu** | Nagły wzrost liczby zapytań w piątkowe popołudnia, weekendy oraz długie weekendy (np. Majówka), gdy wielu użytkowników jednocześnie wyszukuje i rezerwuje auta. |

## Główne funkcje
1. Rejestracja i logowanie użytkowników z obsługą ról (Klient / Administrator floty).
2. Przeglądanie katalogu dostępnych samochodów z filtrowaniem po klasie, cenie i lokalizacji.
3. Rezerwacja wybranego pojazdu na określony przedział czasowy z automatyczną blokadą dostępności.
4. Zarządzanie flotą pojazdów przez Administratora (dodawanie nowych aut, edycja stawek, oznaczanie serwisu).
5. Przesyłanie dokumentacji zdjęciowej stanu pojazdu przy odbiorze i zwrocie auta.
6. System automatycznych powiadomień o statusie rezerwacji oraz zbliżającym się końcu najmu.