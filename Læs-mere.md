Man kan indsætte et link til en læs-mere side.

Dette gøres ved at sætte paramtren `readMoreUrl` til den side, hvor der er mere info.

Hvis læs-mere-siden også har CookiePrompter installeret, vil prompten vises på denne side også og altså udskyde brugerens beslutning.

```javascript
    CookiePrompter.init({
        trackers:[],
        readMoreUrl: '/url/til/sideom/cookies'
    });
```

