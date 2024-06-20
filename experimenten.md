# Experimenten
Om tot een finaal ontwerp te komen zijn er best wat experimenten met code uitgevoerd.

## Threejs
Er is geprobeerd een theater na te bouwen in 3d door middel van three.js en 3d modellen die in blender gebouwd zijn. Het idee hierachter was om verschillende soorten decorstukken op het podium neer te zetten. Op basis van op welke pagina je bent zou de camera van standpunt verwisselen naar iets wat relevant is voor die pagina (bijvoorbeeld een decorstuk van een kiosk voor de shop pagina).

![image](https://github.com/lynnwolters/meesterproef/assets/94062754/bc193b9a-3894-4b1b-95cf-d65c9cfa1507)
![image](https://github.com/lynnwolters/meesterproef/assets/94062754/be51618c-a3c4-4396-b712-e2a02ea3d3f0)

Er is gekozen hier niet mee verder te gaan omdat het te 'clean' is en dit niet bij de stijl van de Man met de Hamer past.

## CSS
### Theaterzaal
Er zijn wat pure CSS testjes gedaan om een theaterzaal na te bootsen op een abstracte en realistische manier. Het werkte voor ons goed om hier in codepen wat digitale schetsjes van te maken om te zien wat wel en niet werkt.

![image](https://github.com/lynnwolters/meesterproef/assets/94062754/f6c6ded0-e9a3-4cda-bfe8-812b2f702e27)
![image](https://github.com/lynnwolters/meesterproef/assets/94062754/086f1fb8-22ec-47c0-963a-5617ac8a35e5)

### Deur
De deur die als loader wordt gebruikt heeft nogal wat fases gehad. Eerst is er een kamer opgebouwd met transform: skew, maar dit was uiteindelijk geen goed idee omdat het niet 'echt' 3d was.

<img width="1440" alt="Scherm­afbeelding 2024-06-18 om 13 09 44" src="https://github.com/lynnwolters/meesterproef/assets/94062754/554ade0e-9fce-4de7-89ef-5293c031880b">

Door de muur aan de rechterkant nog een keer te bouwen en als overlay neer te zetten werkt de deur ook in de 3d cube. De onzichtbare muur krijgt hier een position:relative en hierdoor kan de deur zich mooi verhouden tegen diens parent.

<img width="1440" alt="Scherm­afbeelding 2024-06-18 om 13 14 48" src="https://github.com/lynnwolters/meesterproef/assets/94062754/05ee917f-400c-4c96-9818-1c5c65bc75a0">
<img width="1440" alt="Scherm­afbeelding 2024-06-18 om 13 14 22" src="https://github.com/lynnwolters/meesterproef/assets/94062754/9169e810-5ac6-464f-ba44-db92610a3759">

