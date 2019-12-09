Hvis en hjemmeside skal leve op til cookiebekendtgørelsen, skal brugere, som besøger hjemmesiden, have information og acceptere cookies inden man må sætte eller læse cookies. CookiePrompter er et værktøj til at håndtere information og accept.

CookiePrompter er oprindeligt lavet til Erhvervsstyrelsen, for at håndtere cookies fra statistikværktøjer.  Men værktøjet kan konfigureres og udvides både i forhold til design og funktionalitet – f.eks. til at håndtere flere cookies.

Erhvervsstyrelsen har besluttet at udgive CookiePrompter som Open Source, og den er licenseret med MIT Permissive License.

Hvis du vil bruge CookiePrompter på dit website, kan du finde al dokumentation her i wikien

### Hvem bruger CookiePrompter
 * [Erhvervsstyrelsen.dk](http://erst.dk)
 * [virk.dk](http://virk.dk)
 * [sundhedsstyrelsen.dk](http://sst.dk)




## Installation og Konfiguration

Scriptet skal indsættes nederst på din side, lige før &lt;/body>-tagget.


```html
<!-- her inkluderes CookiePrompter js filen -->
<script src="/Scripts/CookiePrompter-1.1.9.js"></script>

<!-- her initialiseres CookiePrompter scriptet med konfigurationsblokken -->
<script>
    CookiePrompter.init({
        trackers:[{
                name: GoogleAnalyticsTracker,
                config:{
                    account: 'UA-xxxxxxx-4'
                }
        }],
        readMoreUrl: '/home/about'
    });
</script>
</body>

```

### Understøttede statistiksystemer

 * Google Analytics "classic" (ga.js) - [[eksempel|GoogleAnalyticsTracker]]
 * Google Analytics Universal Tracker  - [[eksempel|GoogleAnalyticsUniversalTracker]]
 * SiteImprove - [[eksempel|SiteImproveTracker]]  
 * Netminers - [[eksempel|NetMinersTracker]]
 * Gemius - [[eksempel|GemiusTracker]]

### Udseende

 * [[Styling|Styling-Af-Prompt]]
 * [[Tekst|Teksttilretning]]

### Diverse
 * [[Brug af flere trackers på samme tid|Brug-flere-trackere-samtidigt]]
 * [[Sæt levetid på cookie|Cookie-Expiry]]
 * [[Log til JavaScript konsollen|Log-til-javascript-konsol]]
 * [[Slet cookies|Slet-Cookies]]
 * [[Læs mere side|Læs-mere]]
 * [[Lav din egen tracker|Lav-din-egen-tracker]]
 * [[Håndtering af subdomæner|subdomain-haandtering]]

## Download 

De seneste releases kan du [finde her](https://github.com/CookiePrompter/CookiePrompter/releases)

Hvis du vil se, hvad der er ændret undervejs er der også [[Release notes|Release-Notes]]
Alle releases har også fået et release tag i sourcen.

## Eksempler
Hvis du cloner repositoriet og starter en webserver i roden, ligger der nogle samples der kan afvikles under [/samples](/tree/master/samples).

Bemærk at det er vigtigt at du starter webserveren i root folderen af repositoriet og altså ikke i `/samples` mappen.

Du skal altså gerne ende med en url til eksemplerne der hedder noget i stil med http://localhost:8080/samples


## Sådan builder du filen 


Hvis du er udvikler og vil lave tilrettelser i CookiePrompter har du brug for at builde projektet.
Buildprocessen afvikler unittests og sætter alle JavaScript-filerne sammen til en enkelt fil og laver desuden en minified udgave af det.

 1. Hent projektet.
 2. Installer node.js og grunt (http://gruntjs.com/)
 3. Byg projektet (kør grunt i root)
 4. Der bliver nu kørt unittest på projektet.
 5. Hvis alt går godt, bliver der genereret en fil, du skal bruge: /deploy/cookieprompter.js

Hvis du kun skal anvende CookiePrompter som det er på dit site, har du ikke brug for at builde projektet, men kan tage en version fra Releases.

## Bidrag til CookiePrompter
Hvis du gerne vil bidrage til CookiePrompter, kan du sende en Pull Request.

Kun Pull Requests med unittests vil blive taget i betragtning.