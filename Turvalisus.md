# Digiallkirjastamine ja ligipääsude haldamine.

![](https://cdn.prod.website-files.com/5e6237b884b74554e9aef4df/64db5929a7b183503bc758b3_laptop_with_docs%20(1).png)

1. **[Digitaalallkiri](https://et.wikipedia.org/wiki/Digitaalallkiri)**
* 1.1. Kasutaja autentimine: Süsteem peab andma võimaluse kasutada infosüsteemis kasutajate autentimiseks digitaalallkirja.
* 1.2. Allkirja loomine ja kinnitamine: kasutajad peavad saama luua dokumentidele ja andmetele digiallkirja ning süsteem peab olema võimeline kontrollima allkirjastatud andmete autentsust avaliku võtme abil.
* 1.3. Privaatvõtme turvalisus: digitaalallkirja loomiseks kasutatav privaatvõti peab olema kaitstud volitamata juurdepääsu eest, kasutades kaasaegseid krüptotehnikaid (nt turvaseadmetes salvestamine või HSM-i kasutamine).
* 1.4. Standardite tugi: süsteem peab toetama rahvusvahelisi digitaalallkirja standardeid, nagu X.509 sertifikaatide jaoks ja PKCS#7 allkirjastatud andmete jaoks.
* 1.5. Aegumine: Digitaalallkiri peab sisaldama teavet sertifikaadi kehtivusaja kohta, samuti allkirja uuendamise või tühistamise võimalust selle staatuse muutumisel.

2. **[Juurdepääsu kontroll](https://eopearhiiv.edu.ee/e-kursused/eucip/haldus/245_juurdepsukontroll.html)**
* 2.1. Identifitseerimine ja autentimine: süsteem peab kasutajale juurdepääsuks pakkuma mitmekihilist autentimist (nt paroolid, biomeetria või kahefaktoriline autentimine).
* 2.2. Rollipõhine juurdepääsukontroll: tuleks rakendada rollipõhise juurdepääsukontrolli (RBAC) mudel, kus kasutajatele antakse juurdepääs süsteemidele ja andmetele nende rolli alusel (nt administraator, kasutaja, külaline).
* 2.3. Juurdepääsuõiguste konfigureerimise paindlikkus: süsteem peab toetama võimalust paindlikult konfigureerida juurdepääsuõigusi erinevatele ressurssidele sõltuvalt kasutaja atribuutidest (nt tema osakond, turbetase jne).
* 2.4. Logimine ja jälgimine: kõik süsteemidele ja andmetele juurdepääsuga seotud toimingud tuleb logida. Süsteem peab andma turvaanalüüsi jaoks juurdepääsuaruandeid.
* 2.5. Turvapoliitikad: süsteem peab toetama turvapoliitikate loomist ja rakendamist, sealhulgas minimaalsete ja maksimaalsete juurdepääsuõiguste määramist, samuti lubade ja blokeerimise reeglid.
* 2.6. Juurdepääsuõiguste audit: regulaarne juurdepääsuõiguste auditeerimine peaks olema osa süsteemi toimimisest. Juurdepääsuõigusi peaks olema võimalik perioodiliselt üle vaadata ja uuendada vastavalt turvapoliitika või kasutajarollide muudatustele.
* 2.7. Sidekanalite turvalisus: Kogu juurdepääsukontrolliga seotud andmeedastus (nt paroolide, juurdepääsuvõtmete jne edastamine) peab olema krüpteeritud kaasaegsete krüptoalgoritmide abil.