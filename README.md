# 🎅💰🌱 Babbo Sparagno

> *Perché a Natale siamo tutti più buoni, ma a che prezzo?*

**Babbo Sparagno** è una web app pensata per sorteggiare all'interno di un gruppo a chi fare il regalo a Natale e da chi riceverlo.

## 💡 La ratio (ovvero: perché nasce?)
Quando si è tanti a Natale (zii, cugini, cognati, nipoti, amici, colleghi) fare un regalo a ciascuno significa aprire un mutuo e spesso ripiegare su cose di poco valore per rientrare nel budget. E di riflesso ricevere tante cose inutili da rifilare al primo che capita o peggio da cestinare direttamente.

Insomma, spreco mentale e materiale senza fine: a beneficiarne è solo il consumismo.

Perché non concentrare tutti gli sforzi su un unico regalo, davvero pensato per il destinatario?
Così facendo riduciamo stress, sprechi e salviamo lo spirito del Natale.

Questa web app, ispirata al Secret Santa d'oltre oceano[^1] ma declinata all'italiana[^2], permette di:
- **destinare** il tuo intero budget all'acquisto di un unico regalo anziché di sprecare soldi ed energie alla ricerca di tanti discutibili "pensierini";
- **ricevere** un regalo solo sì, ma di sostanza, pensato con cura appositamente per te;
- **sorteggiare** in modo rapido accoppiamenti *donatore-ricevente* con la possibilità di evitare che alcuni membri del gruppo vengano accoppiati e che si ripetano accoppiamenti passati;
- fare tutto questo **senza tracciamento**: tutto avviene localmente nel browser di chi fa il sorteggio, nessun dato viene salvato su server esterni o venduto agli elfi di Lapponia.

[^1] Abbiamo importato dagli Stati Uniti, anche se le radici potrebbero essere romane https://www.fanpage.it/stile-e-trend/moda/babbo-natale-segreto-come-nato-e-quali-sono-le-storie-che-hanno-reso-questo-gioco-un-classico-natalizio/, le peggio cose (https://www.ilpost.it/2026/12/06/elf-on-the-shelf/), perché non una tradizione lodevole per una volta. 

[^2] *Sparagno* significa *risparmio*, ma qui inteso come parsimonia più che come bieca tirchieria.


## 🚀 Come si usa
1. Apri la web app tramite il link [![Apri Babbo Sparagno](https://shields.io🎅_Apri_Babbo_Sparagno-D42426?style=for-the-badge)](https://lucamorlino.github.io/BabboSparagno/) e segui le istruzioni.
2. Fissa un budget e comunica gli accoppiamenti a tutti i membri del gruppo.
3. Goditi un Natale senza sprechi e senza stress.

## 🛠️ Tecnologie
* HTML5, CSS3 e Vanilla JavaScript (zero dipendenze, funziona anche offline).
* Algoritmo di *backtracking* con euristica MRV per trovare istantaneamente una combinazione valida rispettando tutti i vincoli.
