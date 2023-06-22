## Analyseren ![telescope](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/6088b582-5f71-4652-874d-089b6047c0ed)

Deze sprint begon ik eerst met het doorspitten van komende weken wat ik kond verwachten. Vervolgens kreeg ik een workshop over het inventariseren van de DLC. Dit deden we klassikaal in een Miro omgeving en benoemden we zoveel mogelijk principes en conventies die we al onder de knie hadden. Dit gaf voor mij weer een goed beeld van alle convensies die ik kan gebruiken per fase.

<img width="850" alt="Schermafbeelding 2023-06-05 om 11 00 30" src="https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/288df5f3-d6e6-4df1-bc91-3c1e286571a5">

Voor de opdrachtgever heb ik ook een debriefing opgezet en opgestuurd via de mail. 
Van ons team hadden we individueel een debriefing opgesteld en de mijne had gewonnen, die hebben we ook opgestuurd.

<img width="677" alt="Schermafbeelding 2023-06-21 om 13 10 52" src="https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/a7d23362-90b2-4830-9f13-598c42d635b4">


## Ontwerpen ![edit](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/9596cc78-61c9-44eb-8688-cd00301324ae)

Op dinsdag 6 juni ontving ik de bestanden voor de API. Omdat er geen API live staat, zal ik dit lokaal moeten opzetten. 
Ook kreeg ik een proefabonnement voor De Correspondent om onderzoek te doen naar de app. Ik fotografeerde de high fidelity flow van de app en zette dat in een Figma ontwerp.

![Schermafbeelding 2023-06-06 om 11 59 36](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/fe70af91-400e-4dc9-babc-542b6b398eb7)

Hierop had ik mijn eigen schets gemaakt:
![Schermafbeelding 2023-06-20 om 14 16 56](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/078cf61d-87d9-41e5-8f2c-9de42017c239)

De week daarop, maandag 12 juni kreeg ik een workshop over creative coding. We kregen deze workshop na aanleiding van het tweedaags congres CSS Day. Laten we websites weer cool maken was het idee. We kregen de opdracht om eerst collages te maken en daaruit diverse schetsen te maken.

De eerste schetsen waren bedoelt voor een horrific carousel die ook vrij psychidelisch eruit zou zien.

![Schermafbeelding 2023-06-12 om 20 18 31](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/2864bbb8-ba95-45c7-825f-18b60c01b92e)

Het tweede concept was een cheesy loader die niet draaide maar leek te druipen.

![Schermafbeelding 2023-06-12 om 20 17 54](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/f5efb494-662b-4292-841e-e8ea0fc3b0ee)

Tot slot had ik een loading screen geschetst in een risograph-achtige stijl. 
Het grappige was dat ik een tussendoortje had boven m'n vel papier waarmee ik van de kruimels het ruis-effect maakte.

![Schermafbeelding 2023-06-12 om 20 18 40](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/580f4bf6-944f-45be-ac24-5a5928cce6db)

## Bouwen ![devices-code](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/0e3ad2c2-3100-48a0-a9a3-9b1f254d5759)

De website heb ik gebouwd met twee pagina's: de `overzichtspagina` en de `detailpagina`.

### Overzichtspagina

De overzichtspagina is verbonden met de algemene .json API die ik eerder heb geupload. Hierdoor kon ik in node een externe link toevoegen om de data op te halen. De variabel noemde ik collectionJson

```js
const collectionsJson = "https://raw.githubusercontent.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/main/course/collections.json" 

```

Visueel heb ik met behulp van het `article` element alle podcasts weten in te laden.
Dit maakte ik mogelijk om er een array omheen te zetten.

```html
		<!-- Genereert alle shows -->
		<% if (data && data.length) { %> <%
		data.forEach(collection => { %>
		<article>
			[...]
		</article>
		<% }); %> <% } %>
```

<img width="1447" alt="Schermafbeelding 2023-06-22 om 10 30 39" src="https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/924833b6-78e0-466e-9674-963dfce28991">

Ook pastte ik een LottieFiles animatie toe om een goeie eerste indruk te krijgen en zo de zero state te optimaliseren.
Voor de browsers die geen `lottie-player` ondersteunen heb ik een stilstaand frame in een `svg` geplaatst om toch een beeld te kunnen tonen.

```html
    <div>
    <script src="https://unpkg.com/@lottiefiles/lottie-player@latest/dist/lottie-player.js"></script>
<lottie-player>
[...]
</lottie-player>
<svg>
</svg>
</div>
```

![Schermafbeelding 2023-06-20 om 14 45 53](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/a6c5e6e6-7378-4a5d-bcfc-0940c3dfb468)

### Detailpagina

Op de detailpagina had ik een functie toegvoegd die een `background-color` dynamisch en afhankelijk van de show op de `body` plaatst.

```html
<body style="background-color: #<%= item.attributes.style.backgroundColor %>;">
```

Net als bij de overzichtspagina had ik hier ook een overzicht gebouwd van afleveringen in een `array`.

```html
	<section class="collection-episodes">
		<div>
			<h1>Alle afleveringen</h1>
		</div>
		<% if (itemData && itemData.data &&
		itemData.data.length) { %>
		<ul>
			<% itemData.data.forEach(item => { %>
			<li>
				<span>
					<h2><%= item.attributes.title %></h2>
				</span>
				<button type="button" title="afspelen">
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="icon icon-tabler icon-tabler-player-play"
						width="24"
						height="24"
						viewBox="0 0 24 24"
						stroke-width="2"
						stroke="currentColor"
						fill="none"
						stroke-linecap="round"
						stroke-linejoin="round"
					>
						<path
							stroke="none"
							d="M0 0h24v24H0z"
							fill="none"
						></path>
						<path d="M7 4v16l13 -8z"></path>
					</svg>
				</button>
			</li>
			<% }) %>
		</ul>
		<% } %>
	</section>
```

![Schermafbeelding 2023-06-20 om 14 46 00](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/ccc69b90-8952-4dd7-a730-43eb8c3d15aa)

## Integreren ![world-upload](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/d5d53630-cbe6-4bab-8ac5-618c774c2c90)

Voor het integreren heb ik gebruik gemaakt van render.com om mijn project live te zetten. 

<img width="1263" alt="Schermafbeelding 2023-06-22 om 09 48 29" src="https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/c623d8bf-2af3-4923-b6c9-b2d3f948a9c9">

## Problemen met code pushen in Github Desktop.

![Schermafbeelding 2023-06-19 om 20 07 02](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/40f0538c-377a-4c84-af58-f19a43f2a0ab)

In de laatste week lukte het mij niet om te pushen naar Github. Ik had daarvoor had in ons Discord kanaal een vraag te sturen of sommige mensen een oplossing hadden.

![Schermafbeelding 2023-06-20 om 15 31 53](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/42353079-01e8-4166-af58-3913b26d86e8)

Uiteindelijk heb ik de leertaak opnieuw moeten forken en de boel opnieuw moeten inrichten. Zo had ik de `wiki` en `read.me` overgebracht. Issues geplaatst en gekoppeld aan het projectboard. Het pushen werkten vanaf nu weer.

Ik kreeg in eerste instantie een kleine paniek van hoe nu verder. Ook vanwege het tijdsdruk en de radeloosheid had ik toen besloten, naar mijn mening wel een radicale beslissing, om de repository opnieuw te forken. Maar achteraf gezien sta ik wel achter mijn keuze en heb ik er geen spijt van. Mochten anderen hier in de toekomst tegenaan lopen heb ik de kennis hoe dit opgelost kan worden.

## Testen ![report-search](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/a7b8ed1c-04cc-42ff-aea9-e88fa35ede80)
 
## Pagespeed Insights

Voor het testen heb ik gebruik gemaakt van Pagespeed Insights. Als eerste testte ik de overzichtspagina. 
Daar kreeg ik de volgende resultaten uit:

<img width="1565" alt="Schermafbeelding 2023-06-21 om 09 16 17" src="https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/305af28c-ab90-4250-b765-fc8fda9b5ded">

Dit was het resultaat op mobiel. Uitstekende score over het algemeen. Wat ligt er dwars op de prestaties?


https://pagespeed.web.dev/analysis/https-stefan-de-correspondent-sprint-12-onrender-com/wig7h2fef4?hl=nl&form_factor=mobile

<img width="1565" alt="Schermafbeelding 2023-06-21 om 09 16 13" src="https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/c99aba4e-6a19-43fd-89ce-93c74b113f26">

Desktop daarin tegen had op alle vlakken een goede score.  

https://pagespeed.web.dev/analysis/https-stefan-de-correspondent-sprint-12-onrender-com/wig7h2fef4?hl=nl&form_factor=desktop

## Device test
Ik had mijn site getest op een mobiel van de HvA. Deze bleef verrassend goed overeind.

![Schermafbeelding 2023-06-20 om 13 57 36](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/4c4f3d1e-e78b-44e3-9c56-1636568d8cb1)

Dit gold vooral voor de homepage, de detailpagina had zo z'n visuele afwijkingen.

![Schermafbeelding 2023-06-20 om 13 58 06](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/243f4839-b49d-40a1-b410-c129d1861a2f)

Zo was de afbeelding te breed voor mobiel, maar dit loste ik makkelijk op om de `width: 16em` te maken.

## Visuele test

Naast het testen op het `low-key` device, deed ik ook verschillende brillen op om te kijken hoe goed en hoe ver de site overeind bleef staan.

De bril met een omgekeerde Retinitis Pigmentosa:

![Schermafbeelding 2023-06-20 om 14 30 29](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/eef2c4a3-c341-4a30-979e-efca8b312127)

De bril met een geel filter:

![Schermafbeelding 2023-06-20 om 14 30 46](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/3a0f23b0-bc7b-4943-8efa-52e1fbab2e88)

De bril met Macula degeneratie:

![Schermafbeelding 2023-06-20 om 14 30 53](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/4e5b7892-2a92-402b-afb3-53e9656a97b4)

Overzicht van alle brillen die ik op heb gezet.

![Schermafbeelding 2023-06-20 om 14 31 03](https://github.com/Stefan-Espant/de-correspondent-sprint-12-proof-of-concept/assets/89298385/04ec9bce-f878-46f9-82c7-0d4d0362b96d)
