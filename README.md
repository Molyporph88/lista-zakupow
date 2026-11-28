# Lista zakupów

## Jak zacząć (wklej w Claude Code)

> Sklonuj repo lista-zakupow (konto Molyporph88) do bieżącego katalogu, jeśli jeszcze go tu nie ma. Przeczytaj README.md i index.html. Powiedz mi, czego potrzebuję na tym komputerze (to pojedynczy plik HTML, więc tylko przeglądarka i git). Uruchom stronę lokalnie, pokaż mi jak ją otworzyć i sprawdź, że działa: da się dodać pozycję, przeciągnąć ją i dane zostają po odświeżeniu. Potem przeprowadź mnie przez publikację na własnym koncie GitHub Pages. Pytaj mnie, zanim cokolwiek wyślesz albo usuniesz. Kodu nie zmieniaj, dopóki o to nie poproszę.

## Co to jest

Lista zakupów na telefon: działy ułożone w kolejności alejek sklepu (Lidl, Biedronka), przeciąganie pozycji, edycja po przytrzymaniu. Jeden plik `index.html`, bez serwera i bez instalowania pakietów.

Grupa: publiczne

## Krok po kroku (bez Claude)

1. Zainstaluj git i dowolną nowoczesną przeglądarkę.
2. `git clone https://github.com/Molyporph88/lista-zakupow` (repo jest publiczne, konto nie jest potrzebne do pobrania) i `cd lista-zakupow`.
3. Otwórz plik `index.html` w przeglądarce (dwuklik albo `open index.html` na macOS). Nie trzeba żadnego serwera ani budowania.
4. Sprawdź, że działa: dodaj pozycję, przeciągnij ją do innego działu, odśwież stronę i zobacz, że dane zostały. Dane są w pamięci przeglądarki (localStorage), więc na innym urządzeniu lub przeglądarce lista będzie pusta.
5. Żeby mieć stronę pod własnym adresem na telefonie: na swoim koncie GitHub zrób fork repo (albo wrzuć pliki do nowego repo), potem Settings > Pages > Deploy from a branch > `main` / root. Adres strony pojawi się w tej samej zakładce po chwili. Oryginalne repo ma włączone GitHub Pages z gałęzi `main`.

## Co trzeba założyć na nowym koncie

- Nic, żeby uruchomić lokalnie.
- Do własnej publikacji na telefon: konto GitHub (darmowe, włączone GitHub Pages).
- Strona pobiera czcionki z Google Fonts (wymaga internetu przy pierwszym otwarciu); konta Google nie potrzeba.

## Szczegóły

Lista zakupów na telefon: działy w kolejności alejek (Lidl, Biedronka), przeciąganie, edycja po przytrzymaniu.
Jeden plik `index.html`, bez zależności. Dane trzymane w przeglądarce (localStorage).
