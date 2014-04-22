CookiePrompter understøtter brug af flere trackere på samme tid.

Herunder eksempel på brug af både Google Analytics og NetMiners
```javascript

CookiePrompter.init({
   iframeParent: "*",
    trackers: [
        {
            name: NetMinersTracker,
            config: {
                scriptLocation: "/script/utils/mynetminers22334455.js",
                netminersAccount: "es"
            }
        },
        {
            name: GoogleAnalyticsTracker,
            config: {
                account: 'UA-xxxxxx-x'
            }
        }
    ],
  readMoreUrl: "/cookiepolitik/"
});
```