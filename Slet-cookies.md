CookiePrompter har en funktion til at slette alle cookies med, CookiePrompter.removeCookies(), som man kan kalde fra sin egen javascript kode.

Når den kaldes slettes alle cookies og der sættes en "nej tak til tracking"-cookie.

Herunder ses, hvordan man med jQuery kan slette cookies ved at trykke på en knap med id btnCookieDelete.

```javascript
$(function(){
    $('.cookieDelete').click(function (e) {
        e.preventDefault();
        CookiePrompter.removeCookies();
    });
});
```