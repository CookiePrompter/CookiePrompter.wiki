For at kunne leve op til cookie-bekendtgørelsen, skal brugere have mulighed for at fravælge cookies, når de besøger hjemmesider. CookiePrompter er et genbrugeligt værktøj til at løse dette problem.

Projektet er primært lavet til at lade brugerne selv afgøre, om de vil acceptere 3. parts cookies - primært cookies fra statistikværktøjer - men det kan konfigureres og udvides både i forhold til design og funktionalitet.

CookiePrompter er Open Source og licenseret med MIT Permissive License

Hvis du vil bruge CookiePrompter på dit website, kan du finde al dokumentation her i wikien

```javascript
  CookiePrompter.init({
    trackers:[{
            name: GoogleAnalyticsTracker,
            config:{account: 'UA-xxxxxxx-4'}
        }],
    readMoreUrl: '/home/about'
  });
```

## Konfiguration
### Understøttede tredjeparts trackere

 * Google Analytics - [[eksempel|GoogleAnalyticsTracker]]
 * SiteImprove - [[eksempel|SiteImproveTracker]]  
 * Netminers - [[eksempel|NetMinersTracker]]
 * Gemius - [[eksempel|GemiusTracker]]

### Udseende

 * [[Styling|Styling-Af-Prompt]]
 * [[Tekst|Teksttilretning]]

### Diverse
 * [[Tracking af landing page|TrackLandingPage]]
 * [[Log til JavaScript konsollen|Log-til-javascript-konsol]]
 * [[Aktivt Samtykke|Aktivt-samtykke]]
 * [[Slet cookies|Slet-Cookies]]
 * [[Læs mere side|Læs-mere]]
 * [[Lav din egen tracker|Lav-din-egen-tracker]]

## Download 

De seneste releases kan du [finde her](tree/master/releases)

Hvis du vil se, hvad der er ændret undervejs er der også [[Release notes|Release-Notes]]
Alle releases har også fået et release tag i sourcen.

## Eksempler
Hvis du cloner repositoriet og starter en webserver i roden, ligger der nogle samples der kan afvikles under [/samples](/tree/master/samples).

Bemærk at det er vigtigt at du starter webserveren i root folderen af repositoriet og altså ikke i `/samples` mappen.

Du skal altså gerne ende med en url til eksemplerne der hedder noget i stil med http://localhost:8080/samples


## Sådan builder du filen

 1. Hent projektet.
 2. Installer grunt (http://gruntjs.com/)
 3. Byg projektet (kør grunt i root)
 4. Der er nu genereret en fil, du skal bruge: /deploy/cookieprompter.js

## Bidrag til CookiePrompter
Hvis du gerne vil bidrage til CookiePrompter, kan du sende en Pull Request.

Kun Pull Requests med unittests vil blive taget i betragtning.