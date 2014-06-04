### GoogleAnalyticsUniversalTracker

Google Analytics har opgraderet deres tracker i 2014 til "Universal Analytics"

```javascript
CookiePrompter.init({
        trackers:[
            {
                name: GoogleAnalyticsUniversalTracker,
                config:{
                    account: 'UA-xxxxxxx-4',
                    params: [
                        ['cookieDomain', 'www.mitdomæne.dk'],
                        ['anonymizeIp',true]
                    ]
            }
        }],
        readMoreUrl: '/home/about'
    });
```

De forskellige paramentre man kan angive i params, kan du læse mere om på [Analytics udviklerdokumentation](https://developers.google.com/analytics/devguides/collection/analyticsjs/field-reference) - hvilke parametre man har brug for varierer meget fra site til site.