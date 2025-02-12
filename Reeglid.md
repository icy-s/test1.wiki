# Dokumentide vormistusnõuded.

![image](https://github.com/user-attachments/assets/e144fff6-38eb-40ee-9e48-12e4113f8fe1)

**1. Hoidla struktuur ja korraldus:**
* 1.1. [Kausta- ja failihierarhia](https://et.wikipedia.org/wiki/Failis%C3%BCsteem): hoidla peaks sisaldama selget kaustastruktuuri, et dokumentatsioon oleks hõlpsasti juurdepääsetav ja organiseeritud. Näiteks:

***
1. /docs – dokumentatsiooni põhikaust.
2. /docs/guidelines — kaust soovituste ja kujundusstandarditega.
3. /docs/releases – kaust versioonide ja väljaannete kirjete jaoks.
4. /docs/arch — arhitektuuriliste kirjelduste ja tehniliste kirjelduste kaust.
5. /docs/README.md – põhifail lühitutvustuse ja dokumentatsiooni peamiste linkide jaoks.

***

* 1.2. README.md kasutamine: iga projekt või alamkataloog peaks sisaldama faili README.md, mis kirjeldab lühidalt hoidla sisu, sealhulgas projekti eesmärki, selle põhifunktsioone, nõudeid ja linke dokumentatsioonile.

**2. Dokumentatsiooni koostamine:**
* 2.1. Kasutage [Markdowni](https://et.wikipedia.org/wiki/Markdown): kõik projektiga seotud dokumendid peaksid olema Markdowni (.md) vormingus, et tagada ühilduvus GitHubiga ja tagada dokumentatsiooni loetavus nii lähtekoodis kui ka veebiliideses.

* 2.2. Allahindluse vormindamise standardid:

Selge struktuuri jaoks tuleks kasutada pealkirju: # põhipealkirjade jaoks, ## alampealkirjade jaoks jne.
Teabe korrastamiseks tuleks tekstis kasutada loendeid (nummerdatud ja täppidega).
Koodilõigud peavad olema koodiplokkide piiritlemiseks ümbritsetud kolmekordse tagumise märgiga (```) ja koodi ridade eraldamiseks üksikute tagumiste märkidega (``).
Pildid ja lingid tuleks lisada standardse Markdowni süntaksi abil.
* 2.3. Loetavus ja lihtsus: Dokumendid peaksid olema selged, lühikesed ja kirjutatud lihtsas keeles, et kasutajal oleks neist lihtne aru saada. Arusaadavuse parandamiseks tuleks kasutada struktureeritud hierarhiaid, loendeid ja tabeleid.

* 2.4. Linkide kasutamine: Dokumentatsioon peaks kasutama seotud jaotiste ja väliste ressursside vahel navigeerimiseks hüperlinke. Lingid peaksid olema selged ja kirjeldama ülemineku eesmärki (näiteks Lisateave projekti seadistamise kohta).

* 2.5. Versioonide numeratsioon: asjakohaste dokumentide jaoks tuleks esitada dokumendi või projekti versiooninumber, eriti tehnilise dokumentatsiooni ja muudatuste logide jaoks.