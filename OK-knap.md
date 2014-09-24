Man kan konfigurere en OK knap, der matcher de-facto standarden for cookie-promptere derude: det skal være muligt at trykke "ok" på et cookiebanner, så det forsvinder.

Gøres ved at tilføje dette til konfigurationsobjektet:

    CookiePrompter.init({
        showOKbutton: true,
        textOKbutton: 'yes sir!'           // hvis dette udelades defaultes til 'OK'  
    });


Den resulterende HTML vil se sådan ud:

    <div class="cpButtons">
        <a href="#" class="cpAcceptBtn">OK</a>
    </div>

Og er ustylet.
Her er et eksempel på en CSS styling, der får linket til at ligne en knap:

    .cpButtons a {
        border: 1px #ccc solid;
        background: #888;
        padding: 2px;
        margin: 2px;
        border-radius: 4px;
        color: white;
    }
