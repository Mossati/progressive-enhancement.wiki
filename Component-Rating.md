# Component Rating
De rating component is een aantal inputs met als core function aangeven hoeveel sterren je selecteert om je rating
achter te laten.

## Schets

## HTML
Om de rating component te maken heb ik besloten om meerdere inputs te bouwen met als type "button", ik was eigenlijk van plan
om de "radio" type te gebruiken wat ik beter vond passen maar je kon er niet doorheen tabben dus ben gegaan voor de "button" type.
De buttons hebben een value met een waarde voor elke ster.

```html
<form method="post">
 <input type="button" id="star-1" name="star" value="1">
 <input type="button" id="star-2" name="star" value="2">
 <input type="button" id="star-3" name="star" value="3">
 <input type="button" id="star-4" name="star" value="4">
 <input type="button" id="star-5" name="star" value="5">
</form>
```

## Browsers
Voor de rating heb ik heel simpel HTML gebruikt wat wordt ondersteund in alle browsers.

![image](https://github.com/Mossati/progressive-enhancement/assets/47789542/02780b3a-bcab-45e1-bcc6-1f3851876de5)

## CSS
Voor CSS heb ik het heel simpel gehouden ik heb een styling gemaakt voor de input zelf met een background-image van de ster svg.
Daarna heb ik een aparte class gemaakt met een background-image van een andere ster svg (filled star).

```css
input {
				width: 3em;
				height: 3em;
				cursor: pointer;
				display: inline-block;
				border: none;
				background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798zM16 23.547l-6.983 3.671 1.334-7.776-5.65-5.507 7.808-1.134 3.492-7.075 3.492 7.075 7.807 1.134-5.65 5.507 1.334 7.776-6.983-3.671z"></path></svg>');
				color: transparent;
			}

			.filledStar {
				background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path></svg>');
			}
```

## Javascript
De core function van de rating component heb ik gemaakt in Javascript, hierbij heb ik alle input velden opgehaald en daarna in een foreach loop
geplaats zodat ik voor elke aparte ster eventListeners kan toevoegen.
Met de mouseover eventListener voeg ik de class "filledStar" toe aan de ster waarover je hovert maar ook de sterren daarvoor, dat doe ik door een for
loop te maken die loopt tot de index, deze geef je me als parameter met elke ster waardoor hij de waarde heeft van de positie van de ster.
Vervolgens met de mouseout eventListener haal ik de "filledStar" class weer weg voor als je niet meer over de sterren heen hovert.
Als laatst heb ik een click eventListener die de class weer toevoegt aan alle sterren voor de geselecteerde ster zodat je jou rating kan zien.

```js
let stars = document.querySelectorAll('input');
let unselected = 0;

stars.forEach((star, index) => {
    star.addEventListener("mouseover", function(){
        for (let i = 0; i <= index; i++) {
            stars[i].classList.add('filledStar');
        }
    });

    star.addEventListener("mouseout", function(){
        if (index > unselected) {
            for (let i = unselected; i <= stars.length - 1; i++) {
                stars[i].classList.remove('filledStar');
            }
        }
    });

    star.addEventListener("click", function() {
        for (let i = 0; i <= index; i++) {
            stars[i].classList.add('filledStar');
        }
        unselected = index;
    });
});
```

## Testen
De rating component werkt goed in meerdere browsers.