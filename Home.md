**[Wiki in costruzione ... ]**


Gruppo di lavoro la creazione di un progetto relativo ai dati dell'ambiente.

Partecipanti: Andrea Nelson Mauro, Vincenzo Patruno, Lorenzo Perone, Giovanni Pirrotta, Davide Taibi, Andrea Borruso, Patrick Hausmann

##### Fonti e risorse #####

territorio | risorsa
--|--
lombardia | http://opendatalombardia.github.io/lariachetira
puglia | http://www.vincenzopatruno.org/openpuglia/pm10_anno.html
sicilia| http://www.gpirrotta.tk/arpa/
lombardia | http://arcipelagoareac.it/CSV/
piemonte | http://www.sistemapiemonte.it/ambiente/srqa/consultadati.shtml
sicilia | http://www.arpa.sicilia.it/storage/#titoloinizio
emilia-romagna | https://dati.arpae.it/
elenco fonti | http://ambienteinforma-snpa.it/?p=5470
italia | ricerca di @alfcrisci http://link.springer.com/article/10.1007/s11356-015-5099-x

##### prime considerazioni... #####
(vinc)

_C'è una variabilità enorme da regione a regione sulle modalità con cui le arpa regionali rilasciano i dati.
Il dato che interessa catturare è la media giornaliera per singolo inquinante rilevato su ogni centralina di rilevamento._

_In definitiva: serve l'anagrafica delle centraline della rete di monitoraggio regionale. Una cosa tipo questa https://www.openpuglia.org/api/?q=getcentraline per tutte le regioni. Attenzione che capita che ci sono centraline mobili e fisse, per cui sta cosa va cmq monitorata. l' anagrafica quindi non è una cosa fissa ma cambia. Ogni centralina rileva un certo numero di inquinanti che sono di tipo diverso a seconda del fatto che la centralina serve per monitorare l'inquinamento urbano o quello industriale_

_Dopo la Puglia, avevo cominciato a fare lo stesso lavoro per il Lazio. Il problema è che come cambi arpa, cambiano le modalità di pubblicazione del dato. Arpalazio lo fa pubblicando i dati su una pagina web del sito, arpa campania genera invece dei pdf giornalieri. E così via. Quindi un gran casino.
Ad ogni modo i dati vanno presi da chi li produce. Non ha molto senso ad esempio scrapare i dati da Moniqa, ma va fatto un lavoro di scraping sulle fonti primarie._

# API 

Tutti i dati pubblicati da ArpaPuglia vengono raccolti giornalmente e consolidati su un DB Openpuglia. L'accesso al DB è pubblico attraverso API Rest. Qui gli endpoint per l'accesso ai dati "near real time" e le istruzioni:


**getcentraline**
https://www.openpuglia.org/api/?q=getcentraline 
Non ha parametri in input e restituisce le centraline della rete di monitoraggio della Regione



**getdata**
https://www.openpuglia.org/api/?q=getdata&giorni=10&comune=Bari
giorni: numero di giorni a ritroso a partire dalla data odierna per cui si richiedono i dati
comune: il comune richiesto
vengono restituiti tutti gli inquinanti

per filtrare per inquinante:
https://www.openpuglia.org/api/?q=getdata&giorni=10&polluting=PM10&comune=Bari
qui vengono restituiti tutti i dati degli ultimi 10 gg del comune di Bari per il PM10


**getaqi**
https://www.openpuglia.org/api/?q=getaqi&giorni=20&geo=1
Restituisce l'indice sintetico della qualità dell'aria per centralina. Con geo=1 restituisce anche le coordinate geografiche della centralina


# **MAPPE & Charts**
Qui alcune visualizzazioni (i dati vengono aggiornati giornalmente)

PM10 ultimi 365gg
https://www.openpuglia.org/monitoraggio/aria/pm10_anno.html

PM2.5 ultimi 365gg
https://www.openpuglia.org/monitoraggio/aria/pm2.5_anno.html

Focus su Taranto
https://www.openpuglia.org/monitoraggio/aria/taranto.html

Mappa dell'indice della qualità dell'aria
https://www.openpuglia.org/monitoraggio/aria/aqimap.php

# LOD
10 anni di dati orari giornalieri di tutte le centraline sono qui in Linked Open Data
http://lod.openpuglia.org/
