### GoogleAnalyticsTracker

Dette er den meste simple måde at bruge CookiePrompter.js på.

Man angiver sin Google Analytics account og en readmore URL, hvor brugeren kan læse mere om cookies på jeres website.

```javascript
CookiePrompter.init({
        trackers:[
            {
                name: GoogleAnalyticsTracker,
                config:{
                    account: 'UA-xxxxxxx-4',
                    params: [
                        ['_setAllowLinker', true],
                        ['_gat._anonymizeIp'],
                        ['_setDomainName', document.location.hostname.replace('www.', '')]
                    ],
            }
        }],
        readMoreUrl: '/home/about'
    });
```

De forskellige paramentre man kan angive i params, kan du læse mere om på [Analytics udviklerdokumentation](https://developers.google.com/analytics/devguides/collection/gajs/) - hvilke parametre man har brug for varierer meget fra site til site.