# Markdown-kieli
**Markdown** on sivukuvauskieli, jolla tuotetaan erilaisia dokumentteja. Useimmat  nykyaikaiset Web-palvelimet tulevat **html**:n lisäksi myös `.md`-tiedostoja

## Koodikatkelmat
Koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella `-merkillä.

```python
print("Hei")
```
## Taulukot
Taulukot luodaan pystyviivojen `|` ja tavuviivojen `-` avulla. Seuraavassa esimerkissä on kolmen sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | `-merkki Markdown: koodin alku ja loppu
Tick |Accent equ | ´`´-merkki
Slash |Kauttaviiva | `/`-merkki
Back slash | Kenoviiva | `\`-merkki

## Sulkutaulukko
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: Nimi suomeksi, Nimi englanniksi ja Symboli ja näppäinkomento

| Suomi | Englanti | Käyttötarkoitus | Näppäinkometo
|---|---|---|---|
Kaarisulku | Round bracket | `(` , `)`-merkit: lisähuomautus, lisävaihtoehto, täsmennystä | Shift + `8-9`-merkit
Hakasulku | Box bracket | `[` , `]`-merkit: täsmennystä kaarisuluissa olevissa asioista | Alt Gr + `8-9`-merkit
Aaltosulkeet | Curly bracket | `{` , `}`-merkit: halutaan listata luettelosta tietyt asiat | Alt Gr + `7`-`0`-merkit
Kulmasulkeet (pienempi tai suurempi merkki) | Angle bracket | `<` , `>`-merkit: käytetään matemaattisissa laskuissa | `<` , Shift + `>`-merkit

> :warning: Githubin markdown ei tue ylä- ja alaindeksejä normaalilla tavalla, vaan joudumme käyttämään ##html""-tageja niiden tekemiseen.

## Ala- ja yläindeksit
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (superscript) saadaan aikaiseksi `</sup>`avulla. Alaindeksi (subscript) taas tehdään `<sub> indeksi </sub>` merkinnällä.

Esimerkiksi neliömetri on m<sup>2</sup> tai veden kemiallinen kaava H<sub>2</sub>0

![image](https://senjaopettaa.fi/wp-content/uploads/2011/07/istock_000007185653xsmall.jpg?w=500)