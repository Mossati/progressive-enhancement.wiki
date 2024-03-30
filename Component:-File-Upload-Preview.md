# Component File Upload Preview
De file upload preview component heeft als core function om een gebruiker te tonen welke afbeelding ze hebben
gekozen in een input veld van type file.

## Schets

## HTML
Voor de HTML heb ik 2 elementen gebruikt om de component te bouwen, ik heb gebruik gemaakt van een input veld van type "file" hierdoor
kan ik afbeeldingen importeren op de website.
Daarnaast heb ik een label gebruikt die dient als container voor de afbeelding.

```html
<label for="file" id="output">Selecteer een afbeelding</label>
<input type="file" id="file" name="file" accept="image/*">
```

## Browsers
De HTML heeft alleen maar 2 elementen die door elke browser worden ondersteund, de CSS code word ook ondersteund maar
de flex properties zijn voor sommige browsers nog onbekend.

![image](https://github.com/Mossati/progressive-enhancement/assets/47789542/da52dc34-dd4e-42bb-81f7-cc8cfb612d5a)

## CSS
Voor de CSS heb ik besloten om het input veld een display none te geven dit is omdat het input veld van type "file" niet gestyled
kan worden, het input veld dient als een trigger voor de label om bestanden te importeren.
De label element kan bestanden openen omdat het met de id van de input is verbonden en dus de taak overneemt.

```css
input[type="file"] {
				display: none;
			}

			label {
				background-color: var(--green);
				background-repeat: no-repeat;
				background-position: center;
				background-size: contain;
				padding: 1em;
				border-radius: 0.5em;
				border: 0.2em solid var(--blue-50);
				width: 50em;
				height: 20em;
				display: block;
				margin-bottom: 1em;
				display: flex;
				justify-content: center;
				align-items: center;
				font-weight: bold;
				cursor: pointer;
			}
```

## Javascript
Voor Javascript heb ik code geschreven die de IDs van het input veld en de label ophaalt, vervolgens wordt er op het input veld een
eventListener toegevoegd die als actie "change" heeft zodat de code past werkt als er iets veranderd aan het input veld.
Daarna wordt de afbeelding gelezen en wordt de background-image van de label veranderd naar de juiste afbeelding.

```js
let fileImage = document.querySelector('#file');
			let outputImage = document.querySelector('#output');

			fileImage.addEventListener('change', function() {
    			let file = this.files[0];
    			if (file) {
      				var reader = new FileReader();
      				reader.onload = function(event) {
        			outputImage.style.backgroundImage = "url('" + event.target.result + "')";
      			};
      			reader.readAsDataURL(file);
    			}
  			});
```

## Testen
De file upload preview component werkt goed op alle browsers.