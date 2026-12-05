<p align="center">
  <img src="./docs/assets/osa-neon-city.svg" alt="OSA: graffiti i opancerzona osa nad neonowym miastem" width="1200" />
</p>

# Control Desk

**Wielojęzyczny panel demonstracyjny dla operacji agencji zatrudnienia.**

Sprawdź, jak rekruter i koordynator mogliby uporządkować kandydatów, aktywnych pracowników, dokumenty i pilne sprawy w jednym widoku.

## Co znajdziesz w tej wersji

- Widoki kandydatów, pracowników, firm, skrzynki, urlopów i dokumentów.
- Interfejs ma warianty PL, EN, NL i TR.
- Podgląd płac pokazuje estymacje i pozycje do sprawdzenia, nie rozliczenia.

## Pierwszy krok

`npm ci`, następnie `npm run dev`. Przejdź z kolejki działań na pulpicie do kandydatów albo podglądu płac. `npm run lint` sprawdza kod.

## Granice tego wydania

Widoki czytają dane przykładowe. Nie obsługują realnych akt osobowych, wypłat ani rozliczeń prawnych.

## Zajrzyj do kodu

- [`app/page.tsx`](./app/page.tsx)
- [`lib/mock-data.ts`](./lib/mock-data.ts)
- [`lib/i18n.ts`](./lib/i18n.ts)
- [`app/payroll/page.tsx`](./app/payroll/page.tsx)

---

**OsaTechGPT · Neon City** | [Portfolio](https://osatechgpt.dev)
