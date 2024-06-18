# Coding Standards

Er zijn afspraken gemaakt over het schrijven van code voordat er is begonnen met het bouwen. Dit is een goed idee omdat er hierdoor makkelijker samengewerkt kan worden, hulp gevraagd kan worden. Ook ziet het er professioneler uit dan meerdere coding styles die door elkaar heen gaan.

Dingen die toegepast gaan worden zijn:
- Kebabcase in CSS
- CamelCase in JS
- BEM methode om classes een naam te geven
- Nesting alleen op states en pseudo-elementen.
- Animaties direct onder het element waar het van op toepassing is.

## CSS volgorde
Dit is de volgorde waarop de CSS elementen gestructureerd moeten worden:
- height/width
- position
- display
- margin/padding
- transform
- border
- background/opacity
- text/font properties
- transition/animation
- cursor/pointer

## CSS Reset
Voordat er code geschreven kan worden, moet er eerst een CSS reset gedaan worden als volgt:
```css
*,
*::after,
*::before {
    box-sizing: border-box;
}

* {
    margin: 0;
    padding: 0;
}
```

## Comments
Comments kunnen erg handig zijn om structuur toe te passen, maar ook om lastige code uit te leggen. Voor structuur worden dit soort code blocks gebruikt:
```css
/*
###############
          GENERAL STYLING
###############
*/
```

Voor gecompliceerde stukken code worden simpele kleine comments achtergelaten indien nodig.

## Variabelen
Alle stukken code die in een CSS variabele thuishoren, worden daar ook neergezet. Soms in de :root, soms ook bij het element of de kleinere scope waar deze thuis hoort. Alles om het herschrijven van code te minimaliseren en om elegante code te schrijven.

```css
:root {
    --header-color: #ffffff70;
    --form-shadow: .2em .2em .4em rgba(0, 75, 136, 0.842);
    --shake: shake 0.2s ease-in-out 0s 2;
}
```

