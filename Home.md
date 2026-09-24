## EDItX-liitännäisen määrittelyt

EDItX-liitännäisessä voi määrittää erilaisia asetuksia EDItX-hankintaan liittyen. Liitännäinen löytyy Ylläpito -> Liitännäiset -> EDItX

<img width="1048" height="867" alt="kuva" src="https://github.com/user-attachments/assets/cbeb600a-2e0a-4fcb-89d8-1ca477573992" />

Käsittelysäännöt:

* **Tilauksen valtuuttajan borrowernumber**: Käytetään Koha-käyttäjänä, joka luo tilauskorit ja tilaukset.
* **Sallitut hyllypaikat**: Pilkulla eroteltuna hyllypaikat, jotka hyväksytään, kun FundNumberista eli tilikoodista poimitaan kirjasto, hyllypaikka ja vuosi -tiedot.
* **Vaihtoehtoiset ProductForm-määritykset**: Pilkulla eroteltuna hyllypaikat, joille käytetään productform_alternative-mäppäystä eli hyllypaikan niteille annetaan vaihtoehtoinen nidetyyppi. Esim. lasten ja nuorten hyllypaikoilla oleville niteille eri nidetyyppi kuin aikuisten hyllypaikoilla oleville niteille.
* **Automaattinen tietueiden yhdistäminen**: Kun tämä aktivoidaan, yrittää EDItX-tuonti etsiä tietokannasta jo olemassa olevista tietueista vastaavuuksia ja yhdistää uuden tilauksen tiedot jo olemassa olevaan tietueeseen, jos sellainen löytyy.
* **Käytä Finna-materiaalityyppiä**:  Kun tämä aktivoidaan käytetään tietueen 942c-kentässä ns. Finna-materiaalityyppejä, jotka vastaavat Koha-Suomen yhteisiä aineistotyyppejä.

Virheilmoitukset:

* **Vastaanottajat**: Pilkulla eroteltuna sähköpostiosoitteet, joihin lähetetään tieto epäonnistuneista tilaussanomien käsittelyistä.
* **Lähettäjä**: Tähän voi määrittää, mikä osoite näkyy virheilmoitusviestien lähettäjänä.

<img width="1036" height="703" alt="kuva" src="https://github.com/user-attachments/assets/ccd8bdfb-7f03-450a-9b93-f37f6f4d9c6f" />

Product form -mäppäykset:

* **CSV-mäppäykset**: Mäppäys, jossa määritetään, mikä Kohan nidetyyppi vastaa mitäkin ONIX-aineistotyyppiä. Jokainen ONIX-tyypin määritys tehdään omille riveilleen muodossa "onix_code,productform,productform_alternative". Jos kenttään kirjoittaa virheellisiä tietoja, tallennetaan ne tyhjinä riveinä ja myös raportoidaan ennen tallennusta.