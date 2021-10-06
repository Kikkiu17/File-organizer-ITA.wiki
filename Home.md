# Benvenuti nella wiki del File Organizer!
Serve aiuto durante l'utilizzo del programma? La risposta è sempre qui!

Per qualsiasi crash/errore o per richieste di funzioni, creare un nuovo thread nella sezione Issues.

_Aggiornato a 3.6.0_
## 1. Operazioni di spostamento/copia/backup
### 1. Spostamento/Copia
Lo spostamento e la copia dei file sono le funzioni base e principali del programma.
* Lo spostamento è autoesplicativo, sposta tutti i file selezionati e visualizzati nella lista, nella cartella di destinazione, senza fare altro.
* La copia dei file è la stessa cosa, ma copiando i file. In questo caso, non si può copiare i file se è abilitato il backup dei file. Questo perché i file sono già copiati all'interno della cartella di destinazione e quindi rimangono in quella di partenza, pertanto un ulteriore copia dei file in una cartella di backup userebbe solo spazio, tempo e risorse del pc.
### 2. Backup
* Creazione backup

Abilitando l'opzione "Abilita backup" si creerà un backup nella posizione selezionata.
> In caso non è stata selezionata nessuna posizione, il programma creerà una cartella di backup nella stessa cartella in cui è posizionato il programma. Quindi, se il programma si trova in C:\Users\Kikkiu\Desktop, la cartella di backup sarà C:\Users\Kikkiu\Desktop\Backups

I file vengono copiati così come sono nella cartella di backup. Il programma non fa un backup dei file già riordinati.
***
* Creazione backup ed eliminazione dei precedenti

Abilitando l'opzione "Elimina backup precedenti e crea", tutti i backup presenti nella cartella di backup verranno eliminati. Verrà poi creato un nuovo backup con i file attuali. L'azione è irreversibile.
> **ATTENZIONE**: se la cartella di backup NON è selezionata, il programma all'avvio vi avviserà che quella selezionata è rimasta dalla sessione precedente e verrà eliminata quella. Se si vuole cambiare la cartella di backup, premere sfoglia e sceglierne una nuova.
***
* Eliminazione manuale dei backup

Cliccando su "Elimina backup", tutti i backup nella cartella di backup verranno eliminati e il programma chiederà la conferma per procedere, mostrando la cartella che verrà eliminata
> **ATTENZIONE**: se la cartella di backup NON è selezionata, il programma all'avvio vi avviserà che quella selezionata è rimasta dalla sessione precedente e verrà eliminata quella. Se si vuole cambiare la cartella di backup, premere sfoglia e sceglierne una nuova.

## 2. Cronologia
Cliccando su "Cronologia operazioni", si aprirà una finestra con mostrata la cronologia di tutte le operazioni che sono state fatte in passato, quindi spostamento, copia, ecc. La cronologia è infinita e non verrà mai cancellata automaticamente, salvo casi speciali in cui il file di cronologia non è compatibile con future nuove versioni.
Il file della cronologia si trova in _C:\ProgramData\File Organizer\history.txt_
## 3. Opzioni lista file
Cliccando su "Opzioni lista", si otterrà la stessa lista mostrata quando si sceglie una cartella da riordinare, ma qui si può salvare. Per salvarla, cliccare su "**Seleziona il file su cui salvare...**", selezionare il percorso e il nome per il file, e poi cliccare "**Salva lista**". Verrà creato un file nella cartella specificata con il nome specificato con gli stessi contenuti della lista mostrata.
### 4. Aggiornamenti automatici
Ad ogni avvio verranno cercati aggiornamenti collegandosi a questo link: https://github.com/Kikkiu17/File-organizer-ITA/releases/download/v_{get_hum_ver}_/Organizer-v_{get_hum_ver}_.exe (dove _{get_hum_ver}_ sta per il numero di versione aggiornata del programma). Il programma chiederà se procedere con l'aggiornamento. Se sì, il programma verrà chiuso e verrà aperto il nuovo.

## 4. Varie
* Il pulsante aggiorna aggiornerà la lista dei file, permettendo la visualizzazione dei file che verranno riordinati e il funzionamento del programma (in caso si aggiunge/rimuove qualche file/cartella alla cartella da riordinare).
* Tutti i file usati dal programma si trovano in _C:\ProgramData\File Organizer_