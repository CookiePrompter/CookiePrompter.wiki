Dette projekt er en måde at implementere den danske Cookiebekendtgørelse på.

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
 * Netminers  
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


## Lav din egen tracker
Det er nemt at tilføje din egen tracker til CookiePrompter, så du kan få dine egne cookies og javascripts ind under CookiePrompter styring.

Du skal lave et enkelt JavaScript modul, der har en injectCode og en eraseCookie funktion, og så vil CookiePrompter kalde disse funktioner på passende tidspunkter.

Du kan tage udgangspunkt i en af de eksisterende trackere her: https://github.com/CookiePrompter/CookiePrompter/tree/master/src

## Bidrag til CookiePrompter
Hvis du gerne vil bidrage til CookiePrompter, kan du sende en Pull Request.

Kun Pull Requests med unittests vil blive taget i betragtning.