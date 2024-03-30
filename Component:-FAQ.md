# Component FAQ
Het faq component is een details element met als core function om informatie te tonen aan de gebruiker door feedforwards
te tonen dat de koptekst open geklapt kan worden om meer informatie te tonen.

## Schets

## HTML
Om het faq component na te maken heb ik besloten om een details element te gebruiken met daarin een summary element voor
de koptekst en ook nog een paragraph element voor de inhoud van het details element.
Het details element zorgt ervoor dat je tekst kan uitklappen om meer informatie te tonen.

```html
<details>
<summary>Wat is frontend development?</summary>
<p>
Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.
</p>
</details>
```

## Browsers
Ik heb CanIUse gebruikt om te checken of de elementen werken op verschillende browsers.
Tijdens het testen van verschillende elementen ben ik erachter gekomen dat alleen Internet Explorer
niet alles ondersteund maar die browser wordt ook niet meer ondersteund.

![image](https://github.com/Mossati/progressive-enhancement/assets/47789542/96d39309-c270-4fc7-a6c1-00fc17045231)


## CSS
Voor CSS heb ik gekozen om CSS nesting te gebruiken om mijn code klein en simpel te houden.
Ik heb een algemen styling gemaakt voor het details element dat gebruikt wordt door alle 3 details elementen.
Daarnaast heb ik op basis van het nth-of-type (positie van het element in de HTML structuur) de kleuren toegepast op de elementen
wanneer ze open gemaakt worden.

```css
details {
				margin-bottom: 1em;
				color: var(--blue);

				& summary {
					padding: 1em;
					border: 0.1em solid var(--blue);
					border-radius: 0.5em;
					font-weight: 500;
					cursor: pointer;
					display: inline-block;
				}

				& summary::before {
					content: "+";
					margin-right: 0.5em;
					font-size: 1em;
					font-weight: 500;
					transition: 0.3s ease;
				}

				& p {
					border-radius: 0.5em;
					padding: 1em;
					width: 45em;
					font-weight: 500;
					border-top-left-radius: 0;
				}
			}
```

## Test
Het faq component werkt in meerdere browsers best goed.
