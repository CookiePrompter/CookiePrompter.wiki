Hvis man ønsker at vise prompten og ikke sætte tracking cookies før brugeren aktivt giver samtykke til at man gør det, kan man aktivere det sådan her.

```javascript
    CookiePrompter.init({
        explicitAccept: true,
        textAccept: 'Accepter cookies',
        textDontAccept: 'Accepter ikke Cookies',
        trackers: []
    }); 
```

`textAccept` og `textDontAccept` er de to eksplicitte valgmuligheder brugeren præsenteres for.

Der injectes ingen trackers før brugeren har accepteret, så hvis brugeren ignorerer eller siger nej, får man ingen statistik.