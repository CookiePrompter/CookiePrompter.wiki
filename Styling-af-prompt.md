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
			<strong>(textHeader)</strong>
			<p>(textBlock1) <a href="#" id="eksCookieNo">(textNoThanks)</a>. (textBlock2)</p>
			<p><a href="readmore.html#cookieprompt">(textReadMore)</a></p>
			<div><a href="#" class="cpAcceptBtn">(textAccept)</a><a href="#" class="cpDontAcceptBtn">(textDontAccept)</a></div>
		</div>
	</div>
</div>
```