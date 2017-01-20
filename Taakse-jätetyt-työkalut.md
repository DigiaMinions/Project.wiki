# Power Bi
https://powerbi.microsoft.com/en-us/

Työkalu datan visualisointiin ja analysointiin. Dokumentaatioissa luvattiin mahdollisuus nettisivulle embeddaamiseen. Ohjelmalle on webclient sekä erillinen desktop-client joissa dashboardeja voi hallinnoida. Dashboardit tallentuvat microsoftin pilveen.

## Ruusut

Power Bi vaikutti todella hyvälle aluksi. Työkalu itse oli melko intuitiivinen käyttää - datasource oli helppo kiinnittää ja graafeja sai nopeasti näkyviin. Power Bi:lle on tehty [**_API_**](https://powerbi.microsoft.com/en-us/blog/intro-pbi-js-api/) kaksisuuntaista tiedonsiirtoa varten, joka mahdollistaa loppuasiakkaalle räätälöidyn parametrisoidun dashboardin näyttämisen.

## Risut

Tieto parametrisoidusta visualisoinnista oli kiven alla. Valitettavasti Power Bi tarvitsi gatewayn jollekkin dedicated hostille pyörimään, jotta olisi voitu tehdä dynaaminen visualisaatio organisaation ulkopuolisille käyttäjille. [**_On-premises -gateway_**](https://powerbi.microsoft.com/en-us/documentation/powerbi-gateway-onprem/) on raskas tekele ja se olisi vaatinut liian kalliin virtuaalikoneen dedicated hostiksi budjettiimme suhteutettuna. Power Bi:llä olisi luultavasti voinut tehdä halutut asiat muuten, mutta asiaa ei tutkittu enempää.

# Open Bouquet

https://openbouquet.io/

Open source työkalu analysointiin. Open Bouquet vaikutti webbisivujen perusteella hyvältä. Heti etusivulla pauhataan käyttäjille suunnatusta analytiikasta ja embeddaamisesta. Palvelu täytyy itse hostata.

## Ruusut

Melko helppo asentaa.

## Risut

Epäselvä käyttöliittymä. Datasource (RDS/MySQL) saatiin kiinni, mutta hankaluuksien takia siirryttiin seuraavaan työkaluun. Osa webbisivun kriittisistä linkeistä, kuten downloadit, eivät toimineet muilla selaimilla kuin chromella.

# Redash

https://redash.io/

Työkalu datan visualisointiin. Hostattava itse.

## Ruusut

Helppo asentaa ja käyttää. Erinomainen organisaation sisäiseen datan visualisointiin. Tukee embeddaamista. Tukee parametreja. Kattava dokumentaatio. Mahdollisuudet ja rajoitteet selvisivät nopeasti testattaessa.

## Risut

Ei tue parametrejä embedattuun visualisointiin. On valittava joko embed tai parametrit.

# Mode Analytics

https://modeanalytics.com/

Työkalu visualisointiin ja analysointiin. 

## Ruusut

Selkeä käyttöliittymä. Suuria firmoja käyttäjinä. Mahdollisuus embedata analytiikka.

## Risut

Ilmaisversiolla ei saanut omaa datasourcea kiinni. Normaali hinta organisaatiolle 250$/kk. Hinnan takia työkalun tutkiminen lopetettiin nopeasti.