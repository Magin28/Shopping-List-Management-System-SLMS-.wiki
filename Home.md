📘 Wiki – Aplikacja „Lista Zakupów”
📌 Opis projektu
„Lista Zakupów” to aplikacja okienkowa napisana w języku Python, służąca do tworzenia, edycji oraz eksportowania list zakupów. Projekt został zrealizowany jako desktopowy GUI, z wykorzystaniem biblioteki Tkinter oraz narzędzi do zapisu danych do plików TXT i PDF.

Aplikacja pozwala użytkownikowi w prosty sposób tworzyć wiele list zakupów, dodawać do nich produkty, usuwać pozycje, a na końcu wygodnie zapisać je w wybranym formacie.

🧩 Funkcje aplikacji
✅ Tworzenie wielu list zakupów

✅ Dodawanie i usuwanie produktów z listy

✅ Przejrzysty interfejs graficzny (GUI)

✅ Eksport listy zakupów do pliku .txt

✅ Eksport listy zakupów do pliku .pdf

✅ Obsługa motywów: tryb dzienny i nocny

🛠️ Technologie i narzędzia
Python 3

Tkinter – interfejs graficzny

ReportLab – generowanie plików PDF

Git / GitHub – wersjonowanie kodu i zarządzanie zadaniami

🧠 Struktura aplikacji
main.py – punkt wejścia aplikacji

gui/ – komponenty interfejsu użytkownika

models/ – klasy danych: Product, ShoppingList

export/ – funkcje eksportu do .txt i .pdf

themes/ – obsługa motywów kolorystycznych

👥 Zespół projektowy
Magin28 – logika aplikacji, GUI, integracja

lgur7 – eksport danych, funkcje pomocnicze

CarlosC602 – zarządzanie wieloma listami, struktura klas

turbokoxpl – grafika, tryb ciemny/jasny, optymalizacje

🚀 Jak uruchomić
Upewnij się, że masz zainstalowanego Pythona 3.11+

Zainstaluj wymagane biblioteki:

bash
Kopiuj
Edytuj
pip install reportlab
Uruchom aplikację:

bash
Kopiuj
Edytuj
python main.py