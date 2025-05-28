#  Õpilasinfosüsteemi Projekt – RAD ja V-Model

## Projekti nõuded
* Õpetajad saavad hallata õpilaste andmeid (nimi, hinded, puudumised)
* Õpilased saavad vaadata ainult enda infot (read-only)
* Admin saab lisada/kustutada kasutajaid


## RAD-protsessi visualiseerimine
![RAD-protsessi visualiseerimine](https://github.com/user-attachments/assets/19c25a44-d3cc-4665-b675-60e99779c846)


## RAD vs V-Model võrdlus

| **Kriteerium**            | **RAD**                                             | **V-Model**                                   |
|---------------------------|------------------------------------------------------|------------------------------------------------|
| **Lähtekoht**             | Kiire MVP ja esmane vajadus                         | Täpne ja struktureeritud nõuete analüüs        |
| **Testimise hetk**        | Igas iteratsioonis                                   | Pärast arendusfaasi, struktureeritud testid    |
| **Muudatuste võimalus**   | Väga paindlik, pidev täiustamine                    | Vähe paindlik, muudatused rasked hiljem        |
| **Sobivus kiirele MVP-le**| Väga sobiv                                           | Vähem sobiv                                    |
| **Riskitase**             | Keskmine – kiire arendus, vähem testimist           | Madal – põhjalik planeerimine ja testimine     |
| **Klientide kaasamine**   | Aktiivne kaasamine prototüüpide ja tagasiside kaudu | Vähem kaasamist, kindel nõuete faas            |


## Otsus ja põhjendus

Selle õpilasinfosüsteemi projekti puhul eelistan kasutada **RAD (Rapid Application Development)** metoodikat, kuna see võimaldab kiiret arendust ja kohest kasutajate tagasisidet. Kuna süsteem ei ole elutähtis ega kriitilise turvalisusega, on sobiv alustada lihtsa prototüübiga, mida saab iteratiivselt täiustada õpetajate ja õpilaste vajaduste põhjal. RAD toetab aktiivset suhtlust lõppkasutajatega, mis aitab tagada, et süsteem vastab pärisvajadustele. Samas plaanin kombineerida **V-Model** metoodikast struktureeritud testimise faasid, et süsteemi lõppversioon oleks töökindel. Seega loob kombineeritud lähenemine paindliku, aga kontrollitud arendusprotsessi, mis sobib hästi haridusasutuse sisekasutuseks mõeldud infosüsteemile.



## Kombineeritud arendusprotsess

1. **Nõuete kogumine** (V-Model)
2. **Prototüüpimine** (RAD)
3. **Kasutaja tagasiside** (RAD)
4. **Iteratiivne täiustamine** (RAD)
5. **Tehniline disain ja arhitektuur** (V-Model)
6. **Üksuse testid** (V-Model)
7. **Süsteemi testid** (V-Model)
8. **Lõppversioon ja kasutuselevõtt**


## Õppematerjalide tabel

| **Metoodika** | **Allika pealkiri**                                      | **Link**                                                                 | **Valiku põhjendus**                           | **Õpitav sisu**                                       |
|---------------|-----------------------------------------------------------|-------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------|
| **RAD**       | Rapid Application Development (RAD) Explained – YouTube   | https://www.youtube.com/watch?v=MvyVR5soJjI                                            | Visuaalne ja lühike ülevaade                   | RAD-i etapid, prototüübi roll, eelised                |
| **V-Model**   | V-Model in Software Engineering – GeeksForGeeks           | https://www.geeksforgeeks.org/software-engineering-sdlc-v-model/ | Süsteemne ja põhjalik kirjeldus                | V-Modeli põhimõtted, testimisfaasid ja seosed disainiga|

