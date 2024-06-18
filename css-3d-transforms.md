# CSS 3D transforms

Na geprobeerd te hebben de 3D kamer te simuleren met transform:skew (zie hieronder) kwamen we tot de conclusie dat dit niet werkte zoals we wilden in combinatie met transities en het toevoegen van andere elementen.

<img width="1440" alt="Scherm­afbeelding 2024-06-18 om 14 38 29" src="https://github.com/lynnwolters/meesterproef/assets/94062754/3ba4fc5a-98e2-4271-b32b-155f7d884c5f">

Er is dus gekozen om in de CSS 3D transforms te duiken. De box is nu opgebouwd uit 6 vlakken waar de gebruiker als het ware in staat. Hier zijn een paar codepen testjes voor gemaakt om uit te vogelen hoe dit in zijn werk gaat.

<img width="1440" alt="Scherm­afbeelding 2024-06-18 om 14 40 27" src="https://github.com/lynnwolters/meesterproef/assets/94062754/688b93c5-69b5-41f0-a6a4-b5943ae9f79d">
<img width="1440" alt="Scherm­afbeelding 2024-06-18 om 14 41 22" src="https://github.com/lynnwolters/meesterproef/assets/94062754/6359f89f-d9c6-4bb0-b427-af14a2dfb02c">

Om te begrijpen hoe de box uiteindelijk tot stand is gekomen, moeten we even de code in duiken. Dit is de HTML structuur die we hebben toegepast: 

```html
<main class="container">
    <section class="scene__room">
        <div class="scene__room__plane__front"></div>
        <div class="scene__room__plane__back"></div>
        <div class="scene__room__plane__left"></div>
        <div class="scene__room__plane__right"></div>
        <div class="scene__room__plane__top"></div>
        <div class="scene__room__plane__bottom"></div>
    </section>
</main>
```

Dit is niet al te gecompliceerd, het ingewikkelde komt tot stand in de CSS. Eerst is de volgende styling toegevoegd aan de containers:

```css
.container {
    height: 100dvh;

    overflow: hidden;
    transform-style: preserve-3d;

    display: flex;
    justify-content: center;
    align-items: center;
}

.scene__room {
    transform-style: preserve-3d;
    transform: 
        rotateX(15deg) 
        rotateY(-45deg)
        translateY(-60em)
        ;

    display: grid;
    place-items: center;

    border: none;

    background-color: transparent;
}
```

Hierna is het de bedoeling dat alle losse 'planes' gepositioneerd worden d.m.v. transform: translateZ en rotateX + Y.

```css
/* Front */
.scene__room__plane__front {
    width: var(--room-width);
    height: var(--room-height);

    transform: translateZ(calc(var(--room-depth) / -2));

    display: flex;
    flex-direction: column;

    background-color: var(--primary-color);
    opacity: 0;
}

/* Back */
.scene__room__plane__back {
    width: var(--room-width);
    height: var(--room-height);

    transform: rotateY(180deg) translateZ(calc(var(--room-depth) / -2));

    background-color: var(--primary-color);
}

/* Left */
.scene__room__plane__left {
    width: var(--room-depth);
    height: var(--room-height);

    transform: rotateY(90deg) translateZ(calc(var(--room-width) / -2));

    background-color: var(--secondary-color);
    opacity: 0;
}

/* Right */
.scene__room__plane__right {
    width: var(--room-depth);
    height: var(--room-height);

    transform: rotateY(90deg) translateZ(calc(var(--room-width) / 2));
    transform-style: preserve-3d;

    position: relative;

    background-color: var(--secondary-color);
}

/* Top */
.scene__room__plane__top {
    width: var(--room-width);
    height: var(--room-depth);

    transform: rotateX(-90deg) translateZ(calc(var(--room-height) / -2));

    background-color: var(--tertiary-color);
    opacity: 0;
}

/* Bottom */
.scene__room__plane__bottom {
    width: var(--room-width);
    height: var(--room-depth);

    transform: rotateX(90deg) translateZ(calc(var(--room-height) / -2));

    background-color: var(--tertiary-color);
}

```

Hierna is er een kubus opgebouwd waar we de gebruiker in plaatsen, waardoor er een 3D omgeving wordt gesimuleerd in het platte medium dat CSS is.