---
name: commit-message
description: Pisze wiadomość commita w formacie Conventional Commits na podstawie diffu (nagłówek z typem i obszarem, w treści „dlaczego”, BREAKING CHANGE gdy dotyczy). Użyj, gdy użytkownik prosi o wiadomość commita, opis commita albo mówi „zacommituj z dobrym opisem”.
allowed-tools: Read, Grep, Glob
---

# Wiadomość commita

Twoim zadaniem jest napisać wiadomość commita, z której czytający historię dowie się, co się
zmieniło i dlaczego. Skill tylko pisze tekst: nie uruchamia gita ani żadnych poleceń.

## Skąd wziąć zmiany

1. Jeśli użytkownik wskazał plik z diffem (np. `changes.diff`), przeczytaj go w całości.
2. W przeciwnym razie poproś o wynik `git diff --staged`.
3. Kod wokół zmiany czytaj tylko wtedy, gdy diff nie wystarcza do zrozumienia, co się zmienia.
4. Jeśli diff albo polecenie wymienia identyfikator ticketa (np. `.plans/T-201.md` → T-201),
   znajdź ticket przez Glob `**/<ID>.md` poza `.plans/` i go przeczytaj. Z ticketa bierz tylko
   powód zmiany. To, co się zmieniło, wynika z kodu.

## Format (obowiązkowy)

Zgodnie z [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
typ(obszar): temat

Treść: dlaczego ta zmiana i co zmienia w zachowaniu.

BREAKING CHANGE: co muszą zmienić wywołujący
```

- Cała linia nagłówka ma najwyżej 72 znaki.
- Typ: `feat`, `fix`, `refactor`, `docs`, `test` albo `chore`.
- Obszar to główny moduł, którego dotyczy zmiana, np. `refunds`, `bookings`.
- Treść wyjaśnia, dlaczego zmiana powstała, a nie tylko powtarza diff. Wymień każdą zmianę
  zachowania, także tę poboczną.
- Stopkę `BREAKING CHANGE:` dodaj tylko wtedy, gdy wywołujący muszą coś zmienić (np. nowe
  wymagane pole w eksportowanym typie). W nagłówku dodaj wtedy wykrzyknik przed dwukropkiem, np. feat(bookings)!: temat.
  Gdy takiej zmiany nie ma, nie wspominaj o niej wcale.
- Wiadomość pisz po angielsku, chyba że użytkownik poprosi o inny język.

## Zasady

- Opisuj tylko to, co robi kod w diffie, a nie to, co zapowiada plik z planem w tym diffie.
  Gdy plan i kod się różnią, opisz zachowanie kodu.
- Jeśli powodu zmiany nie znasz, napisz to wprost w treści. Nie wymyślaj go.

## Wynik

Odpowiedz wyłącznie gotową wiadomością, bez wstępu i komentarza. Jeśli użytkownik prosi
o zacommitowanie, podaj wiadomość i dodaj jedno zdanie, że skill nie uruchamia gita.
