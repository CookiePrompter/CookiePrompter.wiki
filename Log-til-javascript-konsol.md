Inden man er parat til at sætte CookiePrompter i produktion, kan det nogle gange være rart at vide, hvad der foregår under motorhjelmen.

Hvis du gerne vil have debuginfo skrevet til javascript konsollen, kan du aktivere logning således:

```javascript
 CookiePrompter.init({
       trackers:[]
        enableLog: true
    });
```

De ting, der bliver skrevet ud til konsollen er ret teniske, men det er blandt andet de forskellige situationer CookiePrompter befinder sig i:

```
  a) disabletracking cookie found. Not tracking
  b) ok cookie found, tracking accepted, we are tracking
  c) referrer found from same domain, setting cookie and tracking
  d) first time, let's ask
```