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
