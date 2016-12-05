**[Wiki in costruzione ... ]**


Gruppo di lavoro la creazione di un progetto relativo ai dati dell'ambiente.

Partecipanti: Andrea Nelson Mauro, Vincenzo Patruno, Lorenzo Perone, Giovanni Pirrotta, Davide Taibi, Andrea Borruso, Patrick Hausmann

##### Fonti e risorse #####

* http://opendatalombardia.github.io/lariachetira
* http://www.vincenzopatruno.org/openpuglia/pm10_anno.html
* http://www.gpirrotta.tk/arpa/
* http://arcipelagoareac.it/CSV/
* http://www.sistemapiemonte.it/ambiente/srqa/consultadati.shtml
* http://www.arpa.sicilia.it/storage/#titoloinizio
* https://dati.arpae.it/
* http://ambienteinforma-snpa.it/?p=5470
* c'è poi questa ricerca di @alfcrisci http://link.springer.com/article/10.1007/s11356-015-5099-x

##### prime considerazioni... #####
(vinc)

_C'è una variabilità enorme da regione a regione sulle modalità con cui le arpa regionali rilasciano i dati.
Il dato che interessa catturare è la media giornaliera per singolo inquinante rilevato su ogni centralina di rilevamento._

_In definitiva: serve l'anagrafica delle centraline della rete di monitoraggio regionale. Una cosa tipo questa https://www.openpuglia.org/api/?q=getcentraline per tutte le regioni. Attenzione che capita che ci sono centraline mobili e fisse, per cui sta cosa va cmq monitorata. l' anagrafica quindi non è una cosa fissa ma cambia. Ogni centralina rileva un certo numero di inquinanti che sono di tipo diverso a seconda del fatto che la centralina serve per monitorare l'inquinamento urbano o quello industriale_

_Dopo la Puglia, avevo cominciato a fare lo stesso lavoro per il Lazio. Il problema è che come cambi arpa, cambiano le modalità di pubblicazione del dato. Arpalazio lo fa pubblicando i dati su una pagina web del sito, arpa campania genera invece dei pdf giornalieri. E così via. Quindi un gran casino.
Ad ogni modo i dati vanno presi da chi li produce. Non ha molto senso ad esempio scrapare i dati da Moniqa, ma va fatto un lavoro di scraping sulle fonti primarie._

