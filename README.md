# 🎅 Babbo Sparagno

> *Perché a Natale siamo tutti più buoni, ma fino a un certo punto...*

**Babbo Sparagno** è una web app leggera e senza server per organizzare il **Secret Santa tra famiglie** evitando sia i regali tra parenti stretti, sia i doppioni degli anni passati.

## 💡 La ratio (ovvero: perché nasce?)
Quando si è tanti a Natale (zii, cugini, cognati, nipoti), fare un regalo a ciascuno significa aprire un mutuo entro Santo Stefano. 
Ma soprattutto dividere lo sforzo economico in tante amenità oltre a fare un notevole sforzo cognitivo: a beneficiarne è solo il consumismo.
Dopotutto abbiamo importato dagli Stati Uniti[^1] le peggio cose[^2], perché non una tradizione lodevole per una volta. 

[^1]: In verità anche qui sembra siano arrivati per primi gli antichi romani https://www.fanpage.it/stile-e-trend/moda/babbo-natale-segreto-come-nato-e-quali-sono-le-storie-che-hanno-reso-questo-gioco-un-classico-natalizio/
[^2]: https://www.ilpost.it/2026/12/06/elf-on-the-shelf/

Con il metodo **Babbo Sparagno**:
1. **Un regalo a testa:** ognuno compra un solo regalo pensato bene, invece di dieci pensierini di circostanza.
2. **Niente regali in casa:** i membri dello stesso nucleo familiare non si sorteggiano tra loro (tra moglie e marito...).
3. **Niente déjà-vu:** puoi inserire gli abbinamenti degli anni scorsi per evitare di fare il regalo sempre allo stesso cugino.
4. **Zero tracciamento:** tutto avviene localmente nel browser di chi fa il sorteggio. Nessun dato viene salvato su server esterni o venduto agli elfi di Lapponia.

## 🚀 Come si usa
1. Apri la web app tramite il link di **https://lucamorlino.github.io/BabboSparagno/**.
2. Inserisci i partecipanti scrivendo **una famiglia per riga** (nomi separati da virgola).
3. *(Opzionale)* Incolla le **coppie degli anni passati** da escludere.
4. Clicca su **Estrai le coppie** e salva l'elenco generato in fondo per il Natale prossimo!

## 🛠️ Tecnologie
* HTML5, CSS3 e Vanilla JavaScript (zero dipendenze, funziona anche offline).
* Algoritmo di *backtracking* con euristica MRV per trovare istantaneamente una combinazione valida rispettando tutti i vincoli.
