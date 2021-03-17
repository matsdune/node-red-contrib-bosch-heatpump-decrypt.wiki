# Vikakoodit
### Bosch Compress 6000 AW M vikakoodit:
|Vikakoodi|Lisäkoodi|Vian syy tai kuvaus|Tarkastustoimenpide/syy|Toimenpide|
|---------|---------|-------------------|-----------------------|----------|
|A11|1000|Järjestelmän kokoonpanoa ei ole vahvistettu.|Järjestelmän kokoonpano ei ole täydellinen.|Varmista järjestelmän täydellinen kokoonpano ja vahvista se.|
|A11|1010|Ei tiedonsiirtoa EMS plus -väylän kautta|Tarkista, onko väyläliitäntä virheellinen.|Korjaa liitäntävirheet ja käynnistä säätökeskus uudelleen.|
||||Tarkista, onko väyläliitäntä viallinen. Irrota lisämoduulit EMS-väylästä ja käynnistä säätökeskus uudelleen. Tarkista, aiheutuiko vika moduulien johdotuksista.|Korjaa tai vaihda väyläjohdot. Vaihda viallinen EMS-väylän moduuli.|
|A11|1038|Virheellinen aika/päiväys|Päiväystä/aikaa ei ole vielä asetettu.|Aseta päiväys/aika.|
||||Pitkä sähkökatkos|Aseta päiväys/aika.|
|A11|3061-3064|Ei tiedonsiirtoa shunttimoduuliin (Lämm.piiri 1-4)|Tarkasta kokoonpano (moduuliin määritetty osoite). Valittu asetus vaatii shunttimoduulin.|Muuta kokoonpanoa.|
||||Tarkasta, ovatko EMS-yhdysjohdot shunttimoduuliin vaurioituneet. Shunttimoduulin väyläjännitteen on oltava 12–15 V DC.|Vaihda vaurioituneet johdot.|
||||Viallinen shunttimoduuli|Vaihda shunttimoduuli.|
|A11|3091-3094|Viallinen huonelämpötila-anturi (Lämm.piiri 1-4)|Aseta lämmityspiirin säätötapa huoneohjatusta ulkolämpötilaohjatuksi.|Vaihda järjestelmän säädin tai huoneyksikkö.
||||Vaihda jäätymiseneston huoneasetus ulkoasetukseksi.||
|A11|6004|Ei tiedonsiirtoa aurinkolämmitysmoduulin kanssa.|Tarkasta kokoonpano (moduuliin määritetty osoite). Valittu asetus vaatii aurinkolämmitysmoduulin.|Muuta kokoonpanoa.|
||||Tarkasta, ovatko EMS-yhdysjohdot aurinkolämmitysmoduuliin vaurioituneet. Aurinkolämmitysmoduulin väyläjännitteen on oltava 12–15 V DC.|Vaihda vaurioituneet johdot.|
||||Viallinen aurinkolämmitysmoduuli|Vaihda moduuli.|
|A31-A34|3021-3024|Viallinen menoveden anturi lämmityspiirissä (A31/3021 = Lämm.piiri 1;A32/3022 = Lämm.piiri 2;A33/3023 = Lämm.piiri 3;A34/3024 = Lämm.piiri 4)|Tarkasta kokoonpano. Valittu asetus vaatii menoveden anturin. Muuta kokoonpanoa.Tarkasta shunttimoduulin ja menoveden anturin väliset yhdysjohdot.|Tee kytkentä oikein.|
||||Tarkasta menoveden anturi taulukon mukaan.|Vaihda anturi, jos arvot eivät täsmää.|
||||Tarkasta jännite menoveden anturin liittimessä shunttiventtiilimoduulissa taulukon mukaan.|Jos anturien arvot täsmäävät, mutta jännitteet eivät täsmää, shunttimoduuli on vaihdettava.|
|A51|6021|Viallinen aurinkokennoanturi Tarkasta kokoonpano. Valittu asetus vaatii aurinkokennoanturin.|Muuta kokoonpanoa.|
||||Tarkasta aurinkolämmitysmoduulin ja aurinkokennoanturin välinen yhdysjohto.|Tee kytkentä oikein.|
||||Tarkasta aurinkokennoanturi taulukon mukaan.|Vaihda anturi, jos arvot eivät täsmää.|
||||Tarkasta jännite aurinkokennoanturin liittimessä aurinkolämmitysmoduulissa taulukon mukaan.|Jos anturien arvot täsmäävät, mutta jännitteet eivät täsmää, aurinkolämmitysmoduuli on vaihdettava.|
|A51|6022|Säiliö 1, viallinen alaosan lämpötila-anturi Korvauskäyttö käytössä|Tarkasta kokoonpano. Valittu asetus vaatii puskurisäiliön alaosan anturin.|Muuta kokoonpanoa.|
||||Tarkasta aurinkolämmitysmoduulin ja puskurisäiliön alaosan anturin välinen yhdysjohto.|Tee kytkentä oikein.|
||||Tarkasta yhdysjohdon sähköliitäntä aurinkolämmitysmoduuliin.|Kiristä ruuvit tai kontaktit.|
||||Tarkasta puskurisäiliön alaosan anturi taulukon mukaan.|Vaihda anturi, jos arvot eivät täsmää.|
||||Tarkasta jännite puskurisäiliön anturin liittimessä aurinkolämmitysmoduulissa taulukon mukaan.|Jos anturien arvot täsmäävät, mutta jännitteet eivät täsmää, moduuli on vaihdettava.|
|A61-A64|1081-1084|Järjestelmässä on kaksi master-säätökeskusta.|Tarkasta asennustason parametrit. (Useat säätökeskukset HMC300:n lisäksi ovat REGO-määrityksellä väyläjärjestelmässä.)|Rekisteröi säätökeskus Masteriksi lämmityspiireille 1–4. (Määritä RC100 etäohjaukseksi.)|
|H01,A61-A64|5203|Hälytys E10, vika ulkolämpötila-anturissa T0  (A61 = Lämm.piiri 1;A62 = Lämm.piiri 2;A63 = Lämm.piiri 3;A64 = Lämm.piiri 4)|Tarkasta säätökeskuksen ja ulkolämpötilan anturin väliset yhdysjohdot.|Korjaa puuttuva yhteys.|
||||Tarkasta yhdysjohdon sähköliitännät ulkolämpötilan anturiin ja säätökeskuksen kontaktit.|Puhdista ulkolämpötilan anturin kotelon ruostuneet liittimet.|
||||Tarkasta ulkolämpötilan anturi taulukon mukaan.|Vaihda anturi, jos arvot eivät täsmää.|
||||Tarkasta jännite ulkolämpötilan anturin liittimissä säätökeskuksessa taulukon mukaan.|Jos anturien arvot täsmäävät, mutta jännitteet eivät täsmää, säätökeskus on vaihdettava.|
|H01|5239|Hälytys, vika käyttöveden lämpötila-anturissa TW1 Jos käyttövesitoimintoa ei haluta käyttää, kyseinen käyttövesijärjestelmä on otettava pois käytöstä lämpökeskuksessa.|Käyttövesijärjestelmää ei ole asennettu.|Ota käyttövesijärjestelmä pois käytöstä huoltovalikossa.|
||||Tarkasta säätökeskuksen ja käyttöveden lämpötila-anturin väliset yhdysjohdot.|Jos anturi on viallinen, se on vaihdettava.|
||||Tarkasta yhdysjohdon sähköliitäntä säätökeskukseen.|Kiristä ruuvit ja korjaa löystynyt kontakti tarvittaessa.|
||||Tarkasta käyttöveden lämpötila-anturi taulukon mukaan.|Vaihda anturi, jos arvot eivät täsmää.|
||||Tarkasta jännite käyttöveden lämpötila-anturin liittimissä säätökeskuksessa taulukon mukaan.|Jos anturien arvot täsmäävät, mutta jännitteet eivät täsmää, säätökeskus on vaihdettava.|
|H01/A41|5284/4051|Varoitus: Viimeisin terminen desinfiointi ei onnistunut.|Tarkista, virtaako vettä jatkuvasti lämminvesivaraajasta sen vuoksi, että käyttövettä kulutetaan, tai onko järjestelmässä vuoto.|Lopeta sitten jatkuva käyttöveden kulutus tai muuta termisen desinfioinnin aikaa.|
||||Tarkasta käyttöveden lämpötila-anturin asento taulukon mukaan. Anturi voi olla asennettu väärin tai roikkua ilmassa.|Aseta käyttöveden lämpötila-anturi oikeaan asentoon.|
||||Tarkasta, että säiliön lämpöputket on ilmattu kokonaan.|Ilmaa ne tarvittaessa.|
||||Tarkasta säiliön yhdysputket ja niiden liitännät.|Korjaa yhdysputkiliitäntöjen mahdolliset virheellisyydet.|
||||Tarkasta, että asennetun käyttöveden kiertopumpun kapasiteetti on riittävä.|Jos poikkeamia esiintyy, pumppu on vaihdettava.|
||||Liian suuri hävikki käyttöveden kiertoputkessa|Tarkasta kiertoputki.|
||||Tarkasta käyttöveden lämpötila-anturi taulukon mukaan.|Jos anturin arvot eroavat taulukon arvoista, anturi on vaihdettava.|