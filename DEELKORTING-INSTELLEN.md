# Deel korting zonder betaalde Cloud Functions

De deelkorting gebruikt alleen Firebase Realtime Database en de browser. Voor deze functie hoef je geen Cloud Function, IP-adresdienst of externe fingerprintdienst te installeren.

## Eenmalig instellen

1. Open Firebase Console en kies het project `webshop-3cf70`.
2. Ga naar **Realtime Database → Rules**.
3. Vervang de bestaande regels door de volledige inhoud van `database.rules.json` uit deze projectmap.
4. Klik op **Publish**.
5. Publiceer de volledige projectmap op GitHub Pages.

## Hoe de apparaatcontrole werkt

Bij het eerste bezoek maakt de website een willekeurige browsercode aan en bewaart die in de lokale browseropslag. Firebase krijgt alleen een hash van die code. Per persoonlijke kortingslink kan dezelfde browsercode maar één keer worden geregistreerd. De eigenaar zijn eigen browsercode wordt niet meegeteld.

Dit is een browser-/apparaatprofiel-ID en geen uniek hardware-ID. De code wordt niet uitgelezen uit de fysieke hardware. Iemand kan opnieuw meetellen door browsergegevens te wissen, een andere browser of een ander browserprofiel te gebruiken. Dit systeem gebruikt geen IP-adres.

## Korting inwisselen

Elke unieke geregistreerde browsercode levert 1 procentpunt op, tot maximaal 10%. De korting geldt vanaf € 10 producttotaal en wordt na het aanmaken van de bestelling als ingewisseld gemarkeerd. De kortingslink blijft hetzelfde; nieuwe unieke browserprofielen kunnen daarna opnieuw korting opbouwen.

## Belangrijke beperking

Omdat deze website zonder betaalde serverfunctie werkt en het account op dit moment geen Firebase Authentication gebruikt, is dit geen fraudebestendige identificatie. Een technisch handige bezoeker kan browseropslag wijzigen of databaseverzoeken nabootsen. De willekeurige browsercode voorkomt normale dubbele bezoeken vanuit hetzelfde browserprofiel, maar bewijst niet wie de bezoeker is.

De bestaande `functions/`-map bevat nog chatnotificaties. De deelkorting zelf roept die functies niet aan en heeft ze niet nodig.
