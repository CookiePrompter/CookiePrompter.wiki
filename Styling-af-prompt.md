Hvis du ikke er tilfreds med default styling, kan du selv angive en cssklasse, som containeren skal have

```javascript
CookiePrompter.init({
       trackers:[],
       styling: {
           cssclass:'minegenklasse'
       }
    });
```


_Eller _du kan angive hvilken inline style du vil have på containeren:

```javascript
CookiePrompter.init({
       trackers:[],
       styling: {
            inlinestyle:'border:5px solid red;padding:30px;'
        }
    });
```

Det genererede markup ser sådan her ud:
```html
<div class="eksCookieContainer">
	<div style="border-bottom:2px solid #000;padding: 12px 20px 0 20px;margin-bottom:12px;" id="eksCookiePrompt">
		<div id="eksCookiePromptInner" style="max-width:960px;margin-left:auto;margin-right:auto;">
			<strong>Vi samler statistik ved hjælp af cookies</strong>
			<p>Vi begynder dog først, når du klikker dig videre til næste side. Du kan sige <a href="#" id="eksCookieNo">Nej tak til statistik ved at klikke her</a>. Vi bruger en cookie, for at huske dit Nej. Ønsker du helt at undgå cookies, skal du slå cookies fra i din browser. Du skal dog være opmærksom på, at hvis du slår cookies fra, kan du ikke logge på eller bruge andre funktioner, som forudsætter, at hjemmesiden kan huske dine valg.</p>
			<p><a href="readmore.html#cookieprompt">Læs mere om cookies her</a></p>
			<div><a href="#" class="cpAcceptBtn">Accepter cookies</a><a href="#" class="cpDontAcceptBtn">Accepter ikke Cookies</a></div>
		</div>
	</div>
</div>```
