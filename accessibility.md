# Accessibility

Er is rekening gehouden met de toegankelijkheid van de website, zo is er een alt tekst op elke afbeelding te vinden en zijn er custom focus states ontworpen. Deze worden aangeroepen door gebruik van :focus-visible, waardoor de focus state pas zichtbaar wordt op het moment dat er met het toetsenbord wordt genavigeerd.

<img width="364" alt="Scherm­afbeelding 2024-06-19 om 11 53 15" src="https://github.com/lynnwolters/meesterproef/assets/94062754/0131dd5d-dece-4855-95ac-802fbcb903c3">
<img width="733" alt="Scherm­afbeelding 2024-06-19 om 11 53 26" src="https://github.com/lynnwolters/meesterproef/assets/94062754/7b208759-b585-4684-ae14-9a9ee2ae7bd2">

Er is gekeken naar het contrast van de letters op de achtergrond, zodat deze leesbaar zijn voor iedereen.
<img width="432" alt="Scherm­afbeelding 2024-06-19 om 12 17 46" src="https://github.com/lynnwolters/meesterproef/assets/94062754/a761167b-c473-4cdc-aea1-f44c3a8b4a69">
<img width="409" alt="Scherm­afbeelding 2024-06-19 om 12 18 01" src="https://github.com/lynnwolters/meesterproef/assets/94062754/76e7dcb9-b265-4237-90e8-3d01642d83e4">

Er is gebruik gemaakt van een good default -> beweging op de site vindt pas plaats als de gebruiker daar niks over heeft ingesteld. Hierdoor wordt de gebruiker hopelijk niet zeeziek.

```css
  @media (prefers-reduced-motion: no-preference){
      transition: 
      --sp-default 3s 1.25s ease-in-out,
      opacity 1s 2s ease-in-out;
  }
```