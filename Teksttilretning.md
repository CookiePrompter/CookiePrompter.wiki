Teksten kan justeres til en vis grad ved at erstatte en række tekstnøgler.

Tekstnøglerne bruges i options-objeket når man initialiserer CookiePrompter, på samme måde som andre options:

```javascript
CookiePrompter.init({
        trackers: [],
        readMoreUrl: '/home/about',
        textHeader: 'Er det ok at vi gemmer en cookie af statistikhensyn?',
        textblock1: 'Hvis ikke, kan du sige ',
        textNoThanks: 'glem det!',
        textblock2: 'Vi gemmer dog en cookie for at huske dit nej. Ellers skal du slå det helt fra i din browser. Men så kan du også forvente at der er en helt masse andre ting på nettet, der går i stykker...',
        textReadMore: 'Læs mere om vores brug af cookies',
        textAccept: 'OK', // teksten på OK-knappen
        textDontAccept: 'Nejtak' // hvis denne sættes til '' vises kun ok-knappen
    });
```