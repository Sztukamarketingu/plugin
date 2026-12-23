# Plugin „AI w biznesie i marketingu”

Plugin do Claude (Claude Code i Claude Desktop / Cowork) dla uczestników kursu „AI w biznesie i marketingu” (Sztuka Marketingu). Pracujesz w jednym folderze firmy z zespołem agentów, który korzysta z bazy wiedzy kursu:

- **Strategia** – fundament firmy (klient, konkurencja, oferta, cele) i plan marketingowy.
- **Drugi mózg firmy** – Obsidian oraz rytm dnia i tygodnia, w którym porównujesz pracę z celami.
- **Zarząd** – agenci-dyrektorzy (finanse, marketing, sprzedaż, operacje, ludzie), którzy znają Twoją strategię i przygotowują decyzje.
- **Zadania** – plan marketingowy rozpisany na kamienie milowe i zadania na 4 tygodnie, z jednym priorytetem na osobę.
- **Marka i marketing mix** – obietnica z dowodem, głos marki i karta 7P najważniejszej oferty.
- **Plan sklepu** – dla właścicieli sklepów: 3 pierwsze działania, gotowe teksty i pomoc przy wprowadzeniu zmian.

Agenci Treści i Reklamy pomagają już teraz jako pomocnicy Dyrektora marketingu. Ich pełne wersje dojdą w kolejnych modułach.

## Instalacja (raz)

1. Zaktualizuj Claude Code do wersji 2.1.271 lub nowszej (w Claude Desktop aktualizacja jest automatyczna).
2. Dodaj marketplace kursu i zainstaluj plugin. W Claude Code wpisz:
   ```
   /plugin marketplace add Sztukamarketingu/plugin
   /plugin install sztuka-marketingu@sztuka-marketingu
   ```
   W Claude Desktop / claude.ai: Dostosuj → Pluginy → Dodaj marketplace → `Sztukamarketingu/plugin`, potem zainstaluj „AI w biznesie i marketingu”.
3. **Włącz automatyczne aktualizacje.** Claude Code sam aktualizuje tylko oficjalne wtyczki Anthropic. Bez tego kroku zostaniesz na wersji z dnia instalacji. Wklej w rozmowie z Claude Code:
   > Włącz automatyczną aktualizację wtyczki sztuka-marketingu: w ~/.claude/settings.json w extraKnownMarketplaces przy sztuka-marketingu ustaw "autoUpdate": true (jeśli tego wpisu nie ma, dodaj go ze źródłem git https://github.com/Sztukamarketingu/plugin.git)

   Możesz też to zrobić ręcznie: w terminalu `claude` → `/plugin` → Marketplaces → `sztuka-marketingu` → Enable auto-update. Wpis w ustawieniach wygląda tak:
   ```json
   "extraKnownMarketplaces": {
     "sztuka-marketingu": {
       "source": { "source": "git", "url": "https://github.com/Sztukamarketingu/plugin.git" },
       "autoUpdate": true
     }
   }
   ```
   Nowa wersja wczytuje się przy kolejnym uruchomieniu Claude. Aktualizacja od razu, bez czekania: `claude plugin marketplace update sztuka-marketingu`, potem `claude plugin update sztuka-marketingu@sztuka-marketingu`.
4. Połącz plugin z bazą wiedzy kursu (tak samo w każdej aplikacji Claude):
   - **Claude Desktop / Cowork / claude.ai**: w ustawieniach pluginu, zakładka Connectors, przy serwerze `baza` kliknij **Connect**.
   - **Claude Code**: wpisz `/mcp`, wybierz `baza` i uruchom logowanie.
   Otworzy się **panel programu** (`panel.sztukamarketingu.pl`). Jeśli jesteś w nim zalogowany / zalogowana, wystarczy kliknąć **„Zezwól”**. Jeśli nie – wpisz **adres e-mail z zapisu**, dostaniesz mail z **6-cyfrowym kodem** (działa 15 minut), wpisz go i kliknij „Zezwól”. Wrócisz do Claude już połączony / połączona. Dostęp można w każdej chwili cofnąć.

## Pierwsze uruchomienie

1. Utwórz **pusty folder** dla swojej firmy (np. `Moja-firma`) i otwórz go w Claude Code albo jako projekt w Coworku. Jeśli masz materiały (oferta, cennik, notatki), wrzuć je do podfolderu `materialy/`.
2. Napisz **„zaczynamy”**. Agent przywita Cię, obejrzy folder i zaproponuje pierwszy krok.
3. Przy pierwszym użyciu bazy wiedzy Claude zapyta o zgodę na narzędzia serwera `baza`. Wybierz „zawsze zezwalaj”.

## Co powstanie w folderze

- `firma/` – krótkie pliki fundamentu: `firma.md`, `konkurencja.md`, `klient-i-pozycjonowanie.md`, `strategia.md`, `cele.md`, `oferta-i-dowody.md`, `glos-marki.md`, `liczby-firmy.md`, `eksperymenty.md`
- `research/` – raporty z badania konkurencji ze źródłami
- `plan-marketingowy.md` – finał etapu 1
- `CLAUDE.md` – mapa dla agentów kolejnych modułów
- `.postep.json` – zapis, gdzie skończyliście (możesz przerwać w każdej chwili)

## Panel programu (od wersji 0.3.0)

Plugin współpracuje z **panelem programu** (`https://panel.sztukamarketingu.pl/panel`): quiz startowy, plan nauki na 4 tygodnie, postęp, pakiety wiedzy i spotkania grupy.
- Na początku rozmowy agent pyta serwer, **co dalej** (wynik quizu, następny krok).
- Po każdym kroku strategii wysyła do panelu **same statusy** elementów (gotowe / w trakcie / brak) – treść plików firmy zostaje u Ciebie.
- **Pakiety wiedzy:** strategia jest otwarta od razu; kolejne pakiety otwierają się po jej ukończeniu. **Dodatki** (od 0.3.1: Networking, Pulpit firmy) to osobne umiejętności – wiedza i skill – włączane w panelu niezależnie od strategii. `/pakiet` pokazuje, co masz.

## Plan sklepu (od wersji 0.8.0)

Dla właścicieli sklepów, którzy mają w panelu plan skalowania sklepu. Otwórz pusty folder sklepu i napisz **`wczytaj plan`**. Wtyczka pobierze plan z panelu, zada 7 krótkich pytań i pomoże wybrać 3 pierwsze działania. Potem napisz **„zróbmy to działanie”**: dostaniesz gotowe teksty i pomoc przy wprowadzeniu zmiany. Claude zachowuje kopię starego tekstu i pyta o zgodę przed każdym zapisem w sklepie.

Plan nie jest widoczny? Połącz `baza` tym samym adresem e-mail, którym logujesz się do panelu. Możesz też kliknąć w panelu „Pobierz do wtyczki” i włożyć plik `plan-sklepu.json` do folderu sklepu.

## Moduł: drugi mózg firmy (od wersji 0.2.0)

Gdy masz już wybory strategiczne i cele, agent drugiego mózgu zamienia ten sam folder w **pamięć firmy z codziennym rytmem**: pomaga zainstalować **Obsidian** (darmowy), otwiera folder jako sejf, układa miejsce na plan dnia, spotkania, pomysły, decyzje i raporty, a potem codziennie porównuje dzień z celami.

Komendy:
- `/drugi-mozg` – założenie (raz, ok. 1 godziny): Obsidian, foldery, pulpit firmy, sekcja „Drugi mózg” w `CLAUDE.md`
- `/rano` – brief: co dziś najbardziej przybliży Cię do celu
- `/wieczor` – sprawozdanie i wytyczne na jutro
- `/zapisz` – „gdzie to zapisać?”: wrzutka trafia na swoje miejsce
- `/spotkanie` – nagranie lub notatka ze spotkania → ustalenia, decyzje, zadania (najpierw kontrola RODO)
- `/pomysl` i `/awansuj` – bank pomysłów i przeniesienie przemyśleń do decyzji firmy
- `/tydzien` – agenda spotkania tygodniowego i rozliczenie celu
- `/porzadki` – comiesięczny przegląd bazy
- `/zadania` – podłączenie **ClickUp albo Bitrix24**: tam zostają zadania i stamtąd agent bierze postęp prac
- `/encyklopedia` – opcjonalnie: wizualne podsumowanie dla wspólników w **Notion**

Co powstanie: `index.md`, `log.md`, `Pulpit firmy.md`, foldery `warsztat/`, `pomysly/`, `spotkania/`, `dziennik-decyzji/`, `raporty/`, `wiki/`, `prywatne/`, `archiwum/`. Twoje dotychczasowe pliki zostają na swoich miejscach.

## Zarząd firmy (od wersji 0.5.0)

Po strategii (gdy masz kierunek, liczby, klienta, wybory i cele) możesz otworzyć **zarząd**: agentów-dyrektorów, którzy znają Twoją strategię, pilnują swoich liczb, mówią, czego im brakuje, i przygotowują decyzje. Decydujesz Ty.

- `/zarzad` – otwarcie zarządu (skład dopasowany do firmy: usługi, sklep, B2B), narada przy ważnej decyzji (domyślnie metodą kapeluszy: najpierw Twoja intuicja, potem dyrektorzy, którzy jej nie znają), skład i potrzeby zarządu
- `/strateg` (prezes), `/finansowy`, `/marketing`, `/sprzedaz`, `/operacyjny`, `/produkt-zakupy` (sklep), `/ludzie` (gdy masz zespół) – rozmowa z jednym dyrektorem
- Treści i Reklamy to **pomocnicy** Dyrektora marketingu, nie członkowie zarządu

Co powstanie: folder `zarzad/` z teczką każdego dyrektora (jego pamięć o Twojej firmie) i pole `zarzad` w `.postep.json`. Braki, które zgłosi dyrektor, trafiają na listę „do uzupełnienia” i – po Twojej zgodzie – do zadań.

## Moduł Zadania (od wersji 0.6.0, plan ze strategii i priorytety od 0.7.0)

- `/zadania` – podłącza narzędzie do zadań (ClickUp, Bitrix24, Asana… albo wklejona lista), ustala zespół i kto zatwierdza, rozpisuje plan marketingowy na kamienie milowe i zadania na 4 tygodnie, ustala **jeden główny priorytet na osobę** i limit zadań w toku, układa tablicę wyników. Gdy prosisz o nowe zadanie spoza planu, zapyta: „co odkładamy?”.
- `/tydzien` – rozliczenie tygodnia: zobowiązania, tablica, zadania w toku i ruch w priorytetach, co kwartał przegląd zobowiązań („czy zaczęlibyśmy to dziś?”).
- Zapytanie od klienta albo propozycja współpracy („czy brać to zlecenie?”) – ocena według Twoich kryteriów „Kogo i co bierzemy” (`/pomysl`). Odpowiedź do klienta dostajesz jako szkic.

Do panelu programu idą tylko statusy i liczby (np. „priorytety ustalone: tak”, „limit: 3”) – nigdy treść priorytetów, zadań ani imiona.

## Moduł Marka i marketing mix (od wersji 0.9.0)

- `/marka` – 8 krótkich kroków, które prowadzi Dyrektor marketingu: co klienci o Tobie myślą, kim jesteś w ich historii, jedna obietnica z dowodem, po czym Cię poznają, a potem 7P najważniejszej oferty (cenę liczy Dyrektor finansowy) i 1–3 zmiany do planu.
- `/marka krok 4` albo „zróbmy głos marki” – wejście w wybrany krok. Agent powie, czego brakuje z wcześniejszych, i nie zablokuje pracy.

Co powstanie: `marka.md`, `rozmowy-z-klientami.md`, gotowy `glos-marki.md`, karta 7P w `oferta-i-dowody.md`. Agent zapisuje dopiero po Twoim „tak”. Do panelu idą tylko status, liczba kroków i liczba rozmów, nigdy słowa klientów, obietnica ani ceny.

## Narzędzia do researchu (opcjonalnie)

Agent bada konkurencję na prawdziwych przykładach (strony, opinie, reklamy). Działa bez dodatków, ale więcej zobaczy z:
- **Apify** – z katalogu konektorów Claude (Ustawienia → Konektory → Apify → Połącz; darmowe konto),
- **You.com** – własny konektor: `https://api.you.com/mcp?profile=free` (bez konta).

Agent sam sprawdzi, co masz, i podpowie, co warto dodać. Nigdy nie prosi o hasła w rozmowie.

## Gdy coś nie działa

- „Baza wiedzy niedostępna” lub błąd 401 → kliknij „Connect” przy serwerze `baza` (w Claude Code: `/mcp`) i zaloguj się ponownie (e-mail → kod z maila).
- Mail z kodem nie przyszedł → sprawdź spam; upewnij się, że to adres z zapisu na kurs; po 15 minutach poproś o nowy kod.
- „Kod wygasł albo wyczerpano próby” → podaj e-mail jeszcze raz, przyjdzie nowy kod.
- Plugin nie widzi folderu firmy → upewnij się, że otworzyłeś / otworzyłaś folder firmy, a nie katalog domowy.
- Inne problemy → napisz na kontakt@sztukamarketingu.pl.
