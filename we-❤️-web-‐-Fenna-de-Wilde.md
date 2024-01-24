**Sprint 5 - vrijdag 19 januari 2024**

# Fenna de Wilde 
_Creative front-end developer_
> **Bakken & Bæck** - Noorse tech driven design studio. <br>
> **Build** - Digital agency met focus op branding, strategie en e-commerce.

# Accessibility
Fenna heeft aan de hand van haar werk voor crypto wallet Phantom een aantal <br>
belangrijke design keuzes op het gebied van toegankelijkheid behandeld.

## Focus state voor keyboard gebruikers
Gebruikers met motorische beperking zijn afhankelijk van keyboard navigatie, <br>
dit geldt ook voor gebruikers van screen readers. Focus states geven visuele <br>
feedback over het geselecteerde element en verbeteren de keyboard navigatie. 

**:focus-visible** <br>
Specifiek gericht op elementen die focus ontvangen via het toetsenbord of <br>
ander invoermiddel dat opzettelijke focus suggereert. 
> Het is mogelijk om de tabindicator te stylen naar eigen design ipv <br>
het standaard blauwe lijntje.

## Aria attributes
_Accessible Rich Internet Applications_ <br>
Geven aanvullende informatie aan hulptechnologieën over gedrag en structuur <br>
van elementen. (Fenna laat een aantal attributen zien die op de website van <br>
Phantom worden gebruikt).

**Aria-label** <br>
Geeft een label aan elementen die geen zichtbare label hebben. Handig voor <br>
bv. buttons met icons of als de zichtbare tekst niet genoeg content biedt.

`<button>Sluiten</button>
  { aria-label="Sluit venster" }
`
<br>

**Aria-controls** <br>
Gebruikt om een bedieningselement te koppelen aan het element dat het <br>
controleert. Screenreaders kunnen deze verbinding begrijpen en dan meer <br>
context bieden aan gebruikers. (Handig voor bedieningselementen, zoals link, <br>
button of tab).

`<button id="playButton">Afspelen</button>
 { aria-controls="videoPlayer" }`
<br>

**Aria-expanded** <br>
Geeft de status aan van een element dat kan worden in- en uitgeklapt, zoals <br>
een dropdown menu. Schakelt tussen states 'true' en 'false'.

Bij een zichtbaar menu `aria-expanded="true"`. <br>
Bij verborgen menu `aria-expanded="false"`.

**Aria-live** <br>
Vertelt screenreader om dynamische veranderingen (onmiddellijk) aan te <br>
kondigen en kent 3 waardes.
* `aria-live="off"` - Standaardwaarde, inhoudsupdates worden niet <br>
 automatisch aangekondigd.
* `aria-live="polite"` - screenreader kondigen niet - essentiële <br>
updates aan wanneer ze inactief zijn.
* `aria-live="assertive"` - essentiële updates worden onmiddellijk <br>
aangekondigd, zelfs als de screenreader bezig is.

## Toegankelijke carousels
Fenna heeft uitgebreid onderzoek gedaan naar de meest toegankelijke manier <br>
om carousels te maken. Deze stappen heeft zij gebruikt:

* Carousel container: `role="region"`, of `<section>` + <br>
`aria-roledescription="carousel"` of `aria-label`. <br>
* Carousel slide: `role="group"` + `aria-roledescription="slide"` <br>
of `aria-label` (geeft aan op welke slide je bent).
* Verborgen slide: `aria-hidden="true"` + `tabindex="-1"`.
* Carousel controls: `role="group"` + `aria-label` die aangeeft <br>
waarvoor controls bedoeld zijn.

> Vermijd het gebruik van 'LI'. Bij verborgen slides, komt het aantal niet <br>
> overeen met werkelijke aantal. Screenreader informeert niet over huidige <br>
element of bij binnenkomen/ uitgaan.


## Focus guards en esc key configuratie voor models en overlays
Zorgen dat gebruikers met een keyboard binnen de modal kunnen navigeren <br>
zonder per ongeluk de focus te verplaatsen een elementen buiten de modal. <br>
Helpt voor logische en voorspelbare tabvolgorde. 

> Handig hiervoor: `<dialog>` element.


## Goede kleurcontrasten, lettergroottes en lijnlengtes.
**Kleurcontrast** <br>
WAI heeft een kleurcontrast formule gemaakt die zorgt voor voldoende contrast <br>
tussen de tekst en achtergrond. Deze formule beoordeelt de lichtheid van <br>
kleuren van 1 tot 21.

* Figma heeft een plug-in voor contrast. (Color contrast checker)
* Lighthouse audit
* Chrome DevTools - element inspecteren

**Lettergroottes + lijnlegtes** <br>
* Voor optimale leesbaarheid is de lettergrootte minimaal 16px. <br>
* Regellengte 50 tot 75 tekens, inclusief spaties. Pas bij grotere <br>
schermen de regellengte hieraan aan. Bv met 'CH'.

## Alt- text voor afbeeldingen
Hierin vertel je beknopt en nauwkeurig wat op de afbeelding staat. Vermijd <br>
het gebruik van 'afbeelding van..'. Bij gebruik CMS: verplicht de gebruiker <br>
om een alt-text toe te voegen door dat invoerveld verplicht te maken.

## Correcte semantiek
Door het gebruik van de juiste semantiek help je screenreaders met het begrijpen <br>
van de opbouw en betekenis van de inhoud en verminderd behoefte aan overmatige <br>
ARIA - attributen. Het verbetert ook de zichtbaarheid van de inhoud in de <br>
zoekresultaten en helpt gebruikers om de website makkelijker te vinden.

## Opties
* Skip tot content button
* Prefers-reduced-motion
* Alle autoplay/ video's moeten gepauzeerd kunnen worden.
* Zelf screenreader gebruiken.

Het was leuk om het verhaal van Fenna te horen. Met alles wat zij al gemaakt <br>
heeft en zeer interessant om de details te horen van de Phantom website. <br>
Deze presentatie heeft mij veel informatie gegeven op het gebied van <br>
toegankelijkheid dus hier ga ik zeker mee aan de slag.

# Bronnen
* [ARIA - MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
* [ARIA states - MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes)
* [Color contrast checker](https://webaim.org/resources/contrastchecker/)
* [Focus-visible - CSS Tricks](https://css-tricks.com/almanac/selectors/f/focus-visible/)
* [WAI](https://www.w3.org/WAI/)
