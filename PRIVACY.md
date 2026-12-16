# Privacy en controleerbaarheid

Versie 16 december 2026.

De calculator vraagt geen naam, adres, klantnummer, account of jaarafrekening. Invoer en berekeningen worden in de browser verwerkt. De huidige applicatiecode bevat geen functie voor het verzenden van ingevulde energiegegevens naar een server, geen analytics-script en geen centrale database.

## Lokale opslag
Met Bewaar instellingen worden invoerwaarden en herkomstlabels opgeslagen in localStorage van de browser. Herstel instellingen leest die gegevens terug. Op een gedeeld apparaat kunnen anderen met hetzelfde browserprofiel deze gegevens mogelijk terugzien. Verwijder de sitegegevens via de browserinstellingen om ze te wissen. Een afgedrukt of als PDF opgeslagen rapport blijft onder uw eigen beheer.

## Hosting en externe links
GitHub Pages levert de website en het lokale JavaScript-bestand. GitHub kan daarbij technische bezoekersgegevens verwerken, waaronder IP-adressen. Zie [GitHub privacyverklaring](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Externe bronlinks openen websites met eigen privacyvoorwaarden.

## Zelf controleren
Bekijk index.html en isde.js in de openbare repository. Open de ontwikkelaarstools van de browser (F12), kies Network, herlaad de pagina en wis de lijst met verzoeken. Wijzig daarna invoerwaarden, selecteer een warmtepomp en bekijk de resultaten. Er horen daarbij geen netwerkverzoeken met invoergegevens te ontstaan. Onder Application / Local Storage kunt u de lokale opslag controleren.

Dit is een beschrijving van de huidige code, geen onafhankelijke beveiligingsaudit of garantie tegen toekomstige wijzigingen, browserextensies of kwetsbaarheden.
