Som standard er levetiden på den cookie, der bliver sat for at fortælle at brugeren ikke vil trackes hhv gerne vil trackes sat til 365 dage.

Den kan skræddersys med den option, der hedder `expiryDays`.

Herunder sættes udløb til 500 dage.

```javascript
    CookiePrompter.init({
        expiryDays: 500,
        trackers: []
    }); 
```