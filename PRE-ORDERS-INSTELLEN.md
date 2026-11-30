# Nooit meer op voorraad en pre-orders instellen

1. Open **Sitebeheer → Filamentbeheer**.
2. Zoek de gewenste kleur en vink **Deze kleur komt nooit meer op voorraad** aan als deze kleur definitief verdwijnt. Deze kleur wordt dan niet meer bestelbaar en eventuele pre-orderinstellingen voor die kleur worden uitgeschakeld.
3. Per filamentkleur staat **Pre-orders per product**. Zoek het product waarvoor je vooruitbestellingen wilt toestaan.
4. Vink **Pre-order aan** aan en vul bij **Aantal pre-orders** het maximum in. Herhaal dit alleen voor producten waarvoor pre-orders mogen.
5. Klik onderaan de filamentkleur op **Opslaan**.

Wanneer de gewone filamentvoorraad niet genoeg is voor de volledige winkelwagenregel, kan de klant alleen bestellen als voor die combinatie van kleur en product pre-orders aanstaan en er nog voldoende pre-orderplekken zijn. Het aantal wordt bij het plaatsen van de bestelling via een Firebase-transactie verlaagd. Bij onvoldoende pre-orderplekken wordt de bestelling geweigerd. Bestellingen die als pre-order zijn geplaatst krijgen in Sitebeheer een PRE-ORDER-label.

Na uploaden naar GitHub publiceer je ook `database.rules.json` via Firebase Console → Realtime Database → Rules.
