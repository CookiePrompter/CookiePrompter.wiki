Det er mulighedt at bruge CookiePrompter på tværs af subdomæner uden at den vil betragte hver enkelt subsite som en særskilt side.

Hvis man er på et subdomæne, kan man tvinge CookiePrompter til at altid at sætte cookien på TopLevelDomain (TLD) eller "root domain" om man vil.

Gøres ved at tilføje dette til konfigurationsobjektet:

    CookiePrompter.init({
      setCookieOnTopLevelDomain:true // default er false
    });

NB: Kræver v2.0.5+ af CookiePrompter.