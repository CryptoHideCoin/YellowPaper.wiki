Con il termine **Transaction Chain** viene inteso il seguente insieme di elementi:

* Il _Registro Pubblico Decentralizzato_
* La tecnica di approvazione all'ampliamento del registro (_Consensus_)
* La quantità e l'unità temporale di richieste analizzate ai fini dell'ampliamento del registro
* Il sistema delle ricompense ai masternode deputati all'ampliamento dei registro
* Il metodo di sincronizzazione delle informazioni condivise
<br />
Di seguito sono riportate le caratteristiche di un contratto di valore:

| Proprietà | Originale | Descrizione |
| ------ | ------ | ----- |
| Identità | **Identity** | Contiene il valore SHA-256 della composizione della Transaction Chain e costituisce l' ID univoco |
| Modalità | **Mode** | Indica la modalità: Testnet o Official |
| Tipologia | **Type** | Indica se si tratta della rete principale (Main Platform), Raccolta fondi (Crowdfund) o di supporto (support) |
| Configurazione raccolta fondi | **Crowdfund configuration** | Indica la configurazione della raccolta fondi da utilizzare |
| Nome Rete | **Network Name** | Specifica il nome della rete da utilizzare |
| Nome Asset | **Crypto Asset** | Indica il crypto asset di riferimento |
| Programmazione primo avvio | **Schedule first start** | Indica il momento programmato per l'avvio del network |
| Indirizzo pubblico di primo accesso | **Public Wallet Address Premined** | Indica l'indirizzo del portafoglio in cui sarà versato al primo accesso  |
| Tipo di consenso | **Consensus Type** | Specifica il tipo di consenso supportato dalla rete. Valore fisso a : Proof of Stake |
| Intervallo di consenso della rete | **Interval to consensus stake** | Specifica il periodo che intercorre tra un consenso di rete e l'altro. Valore fisso a: Every 24h |
| Riconoscimento per giorno | **Reward per day** | Specifica quanti crypto asset saranno redistribuiti ai masternode per intervallo di consensus to stake |