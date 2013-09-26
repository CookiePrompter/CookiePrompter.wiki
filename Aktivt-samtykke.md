Hvis man ønsker at vise prompten og ikke sætte tracking cookies før brugeren aktivt giver samtykke til at man gør det, kan man aktivere i konfigurationen.

Der injectes ingen trackers før brugeren har accepteret, så hvis brugeren ignorerer eller siger nej, får man ingen statistik.

Sæt `explicitAccept` til true:

```javascript
    CookiePrompter.init({
        explicitAccept: true,
        textAccept: 'Accepter cookies',
        textDontAccept: 'Accepter ikke Cookies',
        trackers: []
    }); 
```

`textAccept` og `textDontAccept` er de to eksplicitte valgmuligheder brugeren præsenteres for.
