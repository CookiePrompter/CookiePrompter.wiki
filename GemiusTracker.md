Hvis man vil bruge Gemius til at tracke sidevisninger med, skal man foruden sin Gemius account også fortælle, hvor gemius-scriptet ligger

Gemius account er den værdi, der hedder pp_gemius_identifier i det gemius script I gerne vil indsætte.

Vær opmærksom på, at når først gemius har sat sin tracking cookie én gang, kan det ikke lade sig gøre at slette den programmatisk — her skal brugeren ledes over på http://optout.hit.gemius.pl/removeDK.php

```javascript
CookiePrompter.init({
        trackers: [{
            name: GemiusTracker,
            config: {
                scriptLocation: '/scripts/FakeGemius.js',
                gemiusAccount: '123sdf43'
            }
        }]
    });
```
