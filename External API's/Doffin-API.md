# Doffin - Public API

NOTE: You need to create an account and setup a subscription at "https://dof-notices-prod-api.developer.azure-api.net/" to be able to use their API's. 

Doffin has several different API's that can be used for various purposes. But the one we will focus on the most is the Public API. 

I the public API, you will find two endpoints, "download" and "search". We will mostly be using the search endpoint. 

## Public API - Search 
This API takes several request parameters that can alter the response. 
* numHitsPerPage - Total number of results (hits) displayed on a single page (Max value 100)
  * We have found that this can be set to 1000
* page - The current page of results
* sortBy - PUBLICATION_DATE_DESC is default, ENUM description further down.
* searchString - The search text for filtering the dataset
* type - Indication of type of entry, can be used several times, ENUM description further down. 
* status - The status of the entry, can be used several times, ENUM description further down.
* cpvCode - EU's product & services codes. Relevant ones found further down. 
* location - NUTS Codes that describes different areas in Norway. 
* issueDateFrom - Limits result based on publication date in the response. Format: yyyy-mm-dd
* issueDateTo - Limit result based on  publication date in the response. Format: yyy-mm-dd
* estimatedValueFrom - The estimated value in range (from) 
* estimatedValueTo - The estimated value in range (to) 


### ENUM - sortBY
* DEADLINE
* RELEVANCE
* PUBLICATION_DATE_ASC
* PUBLICATION_DATE_DESC (Default) 
* ESTIMATED_VALUE_ASC
* ESTIMATED_VALUE_DES

### ENUM - type
* PLANNING
* NOTICE_ON_BUYER_PROFILE
* ADVISORY_NOTICE
* PRE_ANNOUNCEMENT
* COMPETITION
* ANNOUNCEMENT_OF_COMPETITION
* DYNAMIC_PURCHASING_SCHEME
* QUALIFICATION_SCHEME
* RESULT
* ANNOUNCEMENT_OF_INTENT
* ANNOUNCEMENT_OF_CONCLUSION_OF_CONTRACT
* CHANGE_OF_CONCLUSION_OF_CONTRACT
* CANCELLED_OR_MISSING_CONCLUSION_OF_CONTRACT

### ENUM - status
* ACTIVE
* EXPIRED
* AWARDED
* CANCELLED

### Relevant CPV Codes
* 48000000 Programvare og informasjonssystemer (inkluderer underkoder) --> betyr at du søker på ALT under 48 gruppen.
* 48100000 Bransjespesifikk programvare (inkluderer underkoder)
* 48151000 Kontrollsystem, datamaskiner
* 48161000 Administrativt bibliotekssystem
* 48200000 Nettverks, internett og intranett programvare
* 48300000 Programvare for dokumentopprettelse, tegning, bilde, tidsplanlegging og produktivitet (inkluderer underkoder)
* 48322000 Programvare for grafikk (inkluderer underkoder)
* 48323000 Programvare for datamaskinassistert fabrikkering (Computer aided manufacturing (CAM)) (inkluderer underkoder)
* 48324000 Programvare for diagramfremstilling (inkluderer underkoder)
* 48325000 Programvare for formutvikling (inkluderer underkoder)
* 48326000 Programvare for kartlegging (inkluderer underkoder)
* 48329000 Bildebehandlings- og arkiveringssystem
* 48400000 Programvare relatert til forretningsvirksomhet (inkluderer underkoder)
* 48445000 Programvare for håndtering av kundekontakter (inkluderer underkoder)
* 48500000 Kommunikasjons- og multimediaprogramvare (inkluderer underkoder)
* 48600000 Operativsystemer og programvare for databaser (inkluderer underkoder)
* 48612000 Databasestyringssystem
* 48613000 Elektronisk datastyring
* 48700000 Programvare verktøy (inkluderer underkoder)
* 48800000 Informasjonssystemer og servere (inkluderer underkoder)
* 48810000 Informasjonssystemer
* 48814000 Medisinske informasjonssystemer
* 48900000 Diverse programvarepakker og computersystemer
* 48910000 Dataspill, programvare egnet for barn og skjermsparere. (inkluderer underkoder)
* 48911000 Dataspill (inkluderer underkoder)
* 48912000 Programvare egnet for barn (inkluderer underkoder)
* 48913000 Skjermsparere (inkluderer underkoder)
* 48930000 Trenings- og underholdningsprogramvare (inkluderer underkoder)
* 48931000 Treningsprogramvare (inkluderer underkoder)
* 48932000 Underholdningsprogramvare (inkluderer underkoder)
* 48940000 Programvare til mønsterdesign og kalenderfunksjon (inkluderer underkoder)
* 48941000 Programvare til mønsterdesign (inkluderer underkoder)
* 48942000 Programvare til kalenderfunksjon (inkluderer underkoder)
* 48950000 Skipslokaliseringssystem og høyttaleranlegg (inkluderer underkoder)
* 48960000 Driver- og systemprogrampakke (inkluderer underkoder)
* 48961000 Ethernett-drivere (inkluderer underkoder)
* 48962000 Grafikkortdrivere (inkluderer underkoder)
* 48970000 Programvare for printing (inkluderer underkoder)
* 48971000 Programvare til oppsett av adressebøker (inkluderer underkoder)
* 48972000 Programvare for etikettproduksjon (inkluderer underkoder)
* 48980000 Programmeringsspråk og verktøy
* 48981000 Programpakke for kompileringsverktøy (inkluderer underkoder)
* 48982000 Programvare for konfigurasjonshåndtering (inkluderer underkoder)
* 48983000 Programvare for programutvikling (inkluderer underkoder)
* 48984000 Programvareverktøy for grafisk brukergrensesnitt (inkluderer underkoder)
* 48985000 Programmeringsspråk (inkluderer underkoder)
* 48986000 Programvare til programtestning (inkluderer underkoder)
* 48990000 Programvarepakke for regneark og utvidet funksjonalitet (inkluderer underkoder)
* 64000000 Post- og telekommunikasjonstjenester (inkluderer underkoder)
* 64200000 Telekommunikasjonstjenester (inkluderer underkoder)
* 64214400 Utleie av fastlinjer
* 72000000 Datatjenester: rådgivning, programvareutvikling, internett og systemstøtte
* 72100000 Rådgivning vedrørende maskinvare (inkluderer underkoder)
* 72200000 Programmering av software og rådgivning
* 72212220 Utviklingstjenester relatert til Programvare for internett og intranett
* 72212222 Utviklingstjenester relatert til Programvare for webserver
* 72220000 Systemtjenester og tekniske konsulenttjenester
* 72227000 Konsulentvirksomhet i forbindelse med integrasjon av programvare
* 72230000 Utvikling av kundespesifisert programvare
* 72240000 Systemanalyse og programmering
* 72250000 System- og støttetjenester
* 72300000 Datatjenester (inkluderer underkoder)
* 72310000 Databehandling (inkluderer underkoder)
* 72315200 Drift av datanettverk
* 72320000 Databasevirksomhet (inkluderer underkoder)
* 72510000 Datamaskinrelaterte driftstjenester
* 72514000 Drift av dataanlegg
* 73200000 Konsulentvirksomhet i forbindelse med forskning og utvikling
* 73210000 Konsulentvirksomhet i forbindelse med forskning
* 73220000 Konsulentvirksomhet i forbindelse med utvikling
* 73300000 Planleggingsarbeid og utførelse av forskning og utvikling (inkluderer underkoder)
* 79311100 Utforming av undersøkelse
* 79311200 Utførelse av undersøkelse
* 79311300 Analyse av undersøkelse
* 79315000 Sosialforskning
* 79340000 Reklame og markedsføringstjenester (inkluderer underkoder)
* 79400000 Bedriftsrådgivning og administrativ rådgivning og beslektede tjenester
* 79410000 Bedriftsrådgivning og administrativ rådgivning
* 79411100 Bedriftsutvikling og rådgivning (inkluderer underkoder)
* 79412000 Rådgivning i forbindelse med økonomisk forvaltning
* 79413000 Rådgivning innen markedsføring (inkluderer underkoder)
* 79415200 Konsulentvirksomhet i forbindelse med design
* 79418000 Rådgivning vedrørende innkjøp
* 79420000 Ledelsesrelaterte tjenester
* 79421000 Prosjektledelse, med unntak av bygge- og anleggsarbeid
* 79822500 Grafisk design
* 79961100 Reklamefotografering
* 80420000 E-læringstjenester (inkluderer underkoder)

