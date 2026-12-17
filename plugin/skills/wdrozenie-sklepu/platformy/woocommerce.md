# Mapa panelu: WooCommerce (WordPress)

Wersja z 13.12.2026 (WordPress 7.2, WooCommerce, panel po polsku). Sprawdzona na sklepie testowym 13.12.2026 (ekran edycji, opis, przycisk Aktualizuj). Gdy panel wygląda inaczej, zatrzymaj się i zapytaj (zasada 8).

- **Adres panelu:** `<adres sklepu>/wp-admin/`. Logowanie: `<adres sklepu>/wp-login.php`, robi je właściciel.
- **Lista produktów:** menu po lewej **Produkty → Wszystkie produkty**. Szukajka nad listą, po prawej.
- **Edycja produktu:** najedź na nazwę → **Edytuj** (nie „Szybka edycja”, nie „Kosz”).

## Pola na ekranie edycji produktu

| Co z planu | Gdzie | Uwagi |
|---|---|---|
| Opis karty, FAQ (jako tekst) | duże pole pod tytułem (**Opis produktu**) | edytor ma zakładki „Wizualny” i „Kod”; wklejaj w „Kod”, jeśli treść ma nagłówki HTML |
| Krótki opis (przy cenie) | pole **Krótki opis produktu** niżej | gwarancja, dostawa, zwrot w 1–2 zdaniach |
| Parametry | ramka **Dane produktu** → zakładka **Atrybuty** → „Dodaj nowy” → nazwa + wartości, zaznacz „Widoczne na stronie produktu”. Zmiana istniejącego (np. „Kraj pochodzenia”): Atrybuty → „Rozwiń” → pole wartości → **Zapisz atrybuty**. Ten przycisk od razu zapisuje zmianę w sklepie, więc też czeka na „tak” | pokazują się w zakładce „Informacje dodatkowe” na karcie |
| Waga, wymiary | **Dane produktu** → **Wysyłka** → Waga, Wymiary | — |
| Tekst alternatywny zdjęć | **Obrazek produktu** (prawa kolumna) → kliknij zdjęcie → pole „Tekst alternatywny” | zapis zdjęcia osobnym przyciskiem w oknie |
| Zapis | niebieski przycisk **Aktualizuj** w ramce „Opublikuj” (prawa kolumna, góra) | tylko po „tak” (zasada 3) |

## Czego nie ruszasz

**Cena regularna / promocyjna**, **Magazyn** (stany), zakładka **Powiązane**, **Kosz**, menu **WooCommerce → Ustawienia** (płatności, wysyłka, podatki), **Wtyczki**, **Wygląd** (motywy, edytor), **Użytkownicy**. Działanie z planu dotyczy tych miejsc → instrukcja dla właściciela.

## Dane strukturalne i FAQ jako wynik w Google

WooCommerce sam dodaje podstawowe dane `Product`. FAQ jako dane strukturalne wymaga wtyczki SEO (np. Yoast, Rank Math) albo bloku FAQ – to robi właściciel albo osoba od strony; agent przygotowuje treść (poziom 1).

## Wnioski z testu (13.12.2026, sklep testowy)

- Edytor pamięta ostatnią zakładkę (Wizualny / Kod). Po wejściu sprawdź, która jest aktywna; treść z nagłówkami wklejaj w „Kod”.
- Zaraz po otwarciu edytor może pokazywać „Liczba słów: 0”, zanim się wczyta. Poczekaj chwilę, zanim zapiszesz kopię starego tekstu.
- Po „Aktualizuj” na górze pojawia się komunikat „Product updated” / „Zaktualizowano produkt”. Brak komunikatu → zmiana niezapisana.
- **Opis produktu** wyświetla się w zakładce „Opis” pod zdjęciem, poniżej pierwszego ekranu. Przy cenie widać tylko **Krótki opis**. Gwarancję, dostawę i najważniejszy parametr wpisuj też w krótki opis, inaczej klient ich nie zobaczy bez przewijania.
