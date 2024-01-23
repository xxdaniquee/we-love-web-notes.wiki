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

**Aria-expanded**

## Toegankelijke carousels
## Focus guards en esc key configuratie voor models en overlays
## Goede kleurcontrasten, lettergrote en lijnlengtes.
## Alt- text voor afbeeldingen
## Correcte semantiek

# Bronnen
* [ARIA - MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
* [Focus-visible - CSS Tricks](https://css-tricks.com/almanac/selectors/f/focus-visible/)
