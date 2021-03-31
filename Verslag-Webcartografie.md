### **Onderwerp, doelgroep en designkeuzes**
Ik heb gekozen voor het onderwerp ‘het Romeinse Rijk’. Ik heb voor dit onderwerp gekozen omdat ik hier altijd al geïnteresseerd in ben geweest. Daarnaast zocht ik ook een onderwerp waar ik genoeg data over zou kunnen vinden, daarom heb ik eerst een beetje gekeken op internet of er genoeg data beschikbaar was. 

Als doelgroep heb ik gekozen voor mensen die meer willen weten over het Romeinse Rijk. Op de website komt niet echt specifieke info, maar meer algemeen.

De kleuren die ik wil gebruiken op mijn website, hebben te maken met het Romeinse Rijk. De kleur donkerrood is bijvoorbeeld een kleur die veel gebruikt werd in die tijd. Deze kleur zal dan ook vaak terugkomen in de visualisaties. Ik heb onderstaande kleuren zoveel mogelijk gebruikt bij de visualisaties en het design.

* #D32929
* #FACD1E
* #FFF5E6
* #E5DBB7
* #CAC198	
* #7F2122

De lettertypes die ik heb gekozen zijn Montserrat en Merriweather. Montserrat is een sans-serif lettertype en deze wordt dan ook gebruikt voor de stukken tekst. Een sans-serif is makkelijker leesbaar voor grotere stukken tekst online. Merriweather is een serif lettertype en deze wordt gebruikt voor de titels en het menu. In de tijd van het Romeinse Rijk werden ook serif lettertypen gebruikt, vandaar dat ik ook gekozen heb voor zo’n lettertype. Daarnaast is dit lettertype goed leesbaar.

Verder heb ik het design van de website heel simpel gehouden, hierdoor blijft de focus liggen op de datavisualisaties.

### **Technische aspect**
De website is gemaakt met HTML, CSS en Javascript (en NPM). Alle bestanden staan op Github: https://github.com/yolanbottema/webatlas. De website zelf is niet via Github Pages geüpload. Dit komt omdat mijn delta website hier al op staat (van HWUD) en ik niet 2 websites op dezelfde naam kan uploaden. Vandaar dat ik de website op mijn eigen domeinnaam heb gezet (via Netlify): https://webatlas.yolanbottema.nl. Doordat NPM en NodeJS geïnstalleerd zijn, moesten er ook wat dingetjes omgezet worden voor de kaarten waarin geoJSON bestanden staan. Normaal gesproken waren dat .js bestanden (bij leaflet), deze zijn weer omgezet naar .geojson bestanden. 

De layout van de pagina’s heb ik gemaakt met behulp van flexbox. Hierdoor worden de elementen mooi uitgelijnd.

Ook heb ik, ten behoeve van de snelheid van de website, defer en lazyload toegevoegd. Ik heb de pagina's van mijn website gecheckt op snelheid en dat was niet best. 

#### Leaflet
Er zijn een paar kaarten gemaakt met leaflet. Eén over de verspreiding van het Romeinse Rijk. Hiervoor is een dataset gebruikt waarin de provincies staan van het Romeinse Rijk. De dataset (GeoJSON) is gehaald van Github. Ik wilde ervoor zorgen dat je over de kaart kan bewegen met je muis en dat je dan de naam van de provincie ziet. Dit is uiteindelijk gelukt met behulp van een leaflet tutorial. Een andere kaart gaat over de gebouwen van Pompeii. Deze leaflet kaart is gecombineerd met Geoserver. Voor de Pompeii kaart is een legenda gemaakt, die alleen aangaat als er een bepaalde laag aan staat. Dit werkt redelijk, maar nog niet optimaal. Zoals in het technische aspect al benoemd, moesten er wat dingen omgezet worden wat betreft de scripts. Door NodeJS en NPM kon ik mijn script dus niet meer inladen zoals normaal (JS bestand), deze moest weer teruggezet worden naar een GeoJSON bestand.

#### Esri
Ik heb ook een kaart gemaakt via ArcGis Online. De data hiervan is een wms layer van de Harvard Universiteit. Zij hebben ‘The Digital Atlas of Roman and Medieval Civilizations’. Van die wms lag heb ik de wegen laag eruit gepakt, daarna heb ik deze kaart heb ik via een embed op mijn website gezet. 

#### ChartJS
Ook zijn er twee grafieken gemaakt met ChartJS. De data voor de eerste grafiek (doodsoorzaken romeinse keizers) heb ik van github gehaald, bekeken en hieruit de informatie gehaald die nodig was voor de grafiek. De andere grafiek gaat over het aantal soort gebouwen in Pompeii. Het werken met ChartJS is niet heel moeilijk. Ik heb hier ook mee gewerkt tijdens HWUD, waardoor het vrij soepel ging. Het verzamelen van de benodigde data voor de eerste grafiek nam wel wat tijd in beslag omdat het nogal wat keizers zijn. 

#### Datawrapper
Met datawrapper heb ik een andere grafiek gemaakt over de leeftijd van overlijden van de Romeinse Keizers. Ook het verzamelen van deze data kostte wel weer wat tijd. De dataset is van dezelfde bron (bestand) als de grafiek die gemaakt is met ChartJS. Ook het gebruik van Datawrapper spreekt voor zich. De grafiek is door middel van een iframe op de website geplaatst.

#### Kepler.gl
Er is een kaartje gemaakt waarop te zien is hoeveel keizers er per provincie geboren zijn. Dit kostte mij wel veel tijd. Ik heb de kaart van de provincies, die ik eerder heb gebruikt voor de leaflet kaart, in QGIS gezet. Vervolgens heb ik een nieuwe database in PostGis gemaakt en in deze database het bestand (map.GeoJSON) ingeladen. Daarna heb ik in het Excel bestand alle geboorteplaatsen van de keizers opgeschreven. Dit kostte nogal wat tijd omdat er veel keizers zijn. Ook waren in Italië waren de provincies aangegeven in romeinse cijfers, door middel van een Wikipedia kaart heb ik kunnen achterhalen hoe deze provincies ook wel genoemd werden. Dit heb ik erbij gezet in het databestand en tevens heb ik dit aangepast voor de eerste kaart van de provincies, waardoor het daar ook meteen goed staat. Daarna heb ik de tabel ingeladen in de database. Door middel van SQL _(SELECT k.name, t.aantal, t.locatie, k.geom FROM tabel AS t JOIN kaart AS k ON t.name = k.name;)_ heb ik de aantallen geboren keizers per provincies gejoind met de GeoJSON waar de provincies op staan. Deze query-laag heb ik geëxporteerd als een GeoJSON bestand. Daarna heb ik deze dataset geüpload op Kepler. Dit heb ik vervolgens gevisualiseerd. Daarna heb ik de html code van de kaart gedownload van Kepler en dit in een iframe gezet op de website. Voor Kepler was ook een Mapbox token nodig.

#### Mapbox
Voor de kaart met allemaal oude plaatsen in het Romeinse Rijk is er gebruik gemaakt van Mapbox. De dataset is van github. Ik heb een eigen style gemaakt voor de kaart. Daarna heb ik de kaart met behulp van uitleg van Mapbox op de website gezet. Het was in het begin wel even puzzelen, maar het is uiteindelijk gelukt. Ook wilde ik graag dat als je op een feature klikt, dat je dan de naam te zien krijgt van die plek (een pop-up). Dat is ook gelukt met behulp van de documentatie die op mapbox staat. Het positioneren van de kaart lukte niet helemaal, dit komt waarschijnlijk omdat er twee kaarten staan die js gebruiken (leaflet en mapbox). Dit is uiteindelijk opgelost door de functie ‘defer’ tussen het script te zetten <script src=”#” defer></script>.

Nadat ik overgestapt was op NPM, werkte het inladen van een lokaal geojson bestand niet goed. Daarom heb ik de hele (grote) dataset er zelf in moeten zetten. Dit vertraagt de website wel een beetje. Ik heb er ook niet echt een oplossing voor gevonden.

#### Geoserver
Ook geoserver is gebruikt. Hiervoor is er data gezocht over Pompeii. Daarna is de data gevisualiseerd in QGIS, de stijl is opgeslagen en geüpload op geoserver. Ook de data zelf is geüpload op geoserver. Het was even puzzelen hoe ik geoserver op een leaflet kaart actief kon maken, maar ook dit is uiteindelijk gelukt door niet de hele URL te gebruiken, maar alleen een deel ervan.

#### OpenLayers
Open layers is geïnstalleerd via NodeJS en NPM. Dit was een hele klus en Joran heeft hierbij geholpen. Daarna heb ik een datasetje gemaakt van de 7 heuvels van Rome en deze er geprobeerd in te zetten. Dit was best wel lastig en hier ben ik ook heel lang mee bezig geweest. Uiteindelijk is dit wel gelukt. Het lukte alleen niet om ook een pop up bij de punten te zetten. Ik heb lang gezocht hoe ik dat werkend kon krijgen, maar tevergeefs.  

#### Sketchfab
Deze tool stond ook op de lijst. Ik heb de wolf die hoort bij de oprichting van Rome gebruikt om te laten zien. Deze tool was makkelijk op de website te zetten, want het werkt via een embed. 

#### Vici.org
Op deze website vond ik een mooie kaart, de Archeologische Atlas van de Oudheid. Deze heb ik ook embed op de website. Dit hoort niet bij de tools, maar ik vond het een leuke kaart.

#### Flourish
Voor de laatste pagina heb ik een kaart gemaakt waarin Romeinse nederzettingen te zien zijn in Nederland. Ik heb via Flourish een kaart gemaakt met een foto marker. In het begin was het even uitzoeken hoe het programma precies werkte, maar nadat ik dat doorhad ging het vrij soepel. De kaart is via een iframe op de website geplaatst. Het goed plaatsen van de kaart op de website lukte in het begin niet helemaal goed via de script code, daarom is er toch maar voor gekozen om het via een iframe op de website te plaatsen. Ook blijft de website soms (heel lang) laden. Waarschijnlijk probeert Flourish iets in te laden wat heel lang duurt (google analytics?).

### Proces
Het bedenken van een onderwerp was in het begin best lastig. Je moet namelijk een onderwerp vinden waarvan genoeg data te vinden is online, zodat je genoeg verschillende kaarten kan maken en de verschillende tools kan gebruiken. Het werken met leaflet was in het begin weer even zoeken, omdat ik er al een tijd niet meer mee gewerkt heb. Nadat ik mijn onderwerp wist, kon ik al vrij snel een aantal kaarten/grafieken bedenken die ik wilde maken. Ik was op tijd begonnen met het maken van de kaarten. Deze hadden dan ook prioriteit. De vormgeving en de begeleidende teksten zouden later wel komen, als eerst de kaarten en grafieken maar werkten. Ik heb er dan ook voor gekozen om mijn vormgeving vrij simpel te houden, zo blijft de website rustig en overzichtelijk.

Soms verliep het proces niet altijd even soepel en heb ik veel op internet moeten rondkijken naar oplossingen/tutorials, maar ik ben er meestal wel uitgekomen. Ook hebben Joran en ik elkaar geholpen als we niet uit dingen kwamen. Als ik iets niet wist, heb ik aan Joran gevraagd of hij het bijvoorbeeld wel wist en of hij tegen hetzelfde probleem aan liep en vice versa. Mapbox werkt bijvoorbeeld niet heel lekker met NPM. Dat is iets waar ik en Joran tegenaan liepen.

Alle bronnen die ik heb gebruikt staan in de bronnenlijst op de website.
