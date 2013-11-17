Hvis man bruger Netminers skal man foruden sin Netminers account også fortælle, hvor Netminers-scriptet ligger

Netminers tracking script skal placeres i en js fil og 'scriptLocation' skal pege på denne fil.

```javascript
CookiePrompter.init({
        trackers: [{
            name: NetMinersTracker,
            config: {
                scriptLocation: '/scripts/mynetminers9123123.js',
                netminersAccount: 'xyz123'
            }
        }]
    });
```

Netminers understøtter sletning af centrale cookies fra CookiePrompter scriptet.
