# Benvenuti nella wiki del File Organizer!
Serve aiuto durante l'utilizzo del programma? La risposta è sempre qui!

Per qualsiasi crash/errore o per richieste di funzioni, creare un nuovo thread nella sezione Issues.

_Aggiornato a 3.7.0_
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
## 4. Aggiornamenti automatici
Ad ogni avvio verranno cercati aggiornamenti collegandosi a questo link: https://github.com/Kikkiu17/File-organizer-ITA/tags. Il programma chiederà se procedere con l'aggiornamento. Se sì, il programma verrà chiuso e verrà aperto il nuovo.
## 5. Errori
### 1. Descrizione
Quando c'è un errore durante l'esecuzione del programma, questo verrà ignorato e l'esecuzione continuerà (ad esempio, se ci sono 100 file e l'errore si verifica quando sta spostando il 50esimo file, questo file viene ignorato e continua con gli altri) e la notifica dell'errore verrà inviata a fine operazione. 
### 2. Come identificare un errore
Di solito c'è un codice, ad es: [WinError xxx] che sta ad indicare che tipo di errore è. Sotto c'è una lista dei codici degli errori più comuni che possono verificarsi in questo programma. È consigliato riferirmi in qualche modo l'errore, o usando la pagina "issues" di GitHub oppure scrivendomi privatamente.
> [WinError 2] The system cannot find the file specified. --- Questo errore si verifica solitamente quando il nome di un file non combacia esattamente con i nomi che sono stati generati nel codice. Non si può fare molto in questo caso.

> [WinError 3] The system cannot find the path specified. --- Questo errore si verifica solitamente quando il percorso di un file o di una cartella non combacia esattamente con i nomi che sono stati generati nel codice. È possibile controllare il percorso esatto, ad esempio, della cartella di backup, comparandolo con il percorso impostato nel programma nel campo apposito.

> [WinError 5] Access is denied. --- Windows ha bloccato l'accesso a un file/cartella. Non si può fare nulla.

> [WinError 80] The file exists. --- Il file/cartella che il programma ha cercato di spostare o copiare esiste già. È possibile controllare il percorso che viene indicato nell'errore con il percorso del file o cartella equivalente in Esplora File.

> [WinError 183] Cannot create a file when that file already exists. --- Il programma ha cercato di creare una cartella, ma questa esiste già. Questo può succedere se la lingua del sistema operativo è diversa dall'italiano. Questo errore si verifica solitamente quando il nome della cartella di destinazione principale è diverso da quello impostato nel programma (può cambiare qualche lettera maiuscola/minuscola). Controllare il nome della cartella principale e cambiare il nome della medesima cartella in Esplora File, in modo che quest'ultima combacia con quella nel programma.

È consigliato scrivermi in privato l'errore, oppure caricarlo su GitHub.
### 3. Creare un Issue su GitHub
Se si vuole, si può creare un nuovo **Issue **su GitHub, in modo che possa vedere l'errore e correggerlo. Per farlo, andare sulla pagina principale del programma, cliccare poi su **Issues **(in alto, sotto al percorso), poi, sulla destra, cliccare su **New issue**, e poi scrivere titolo e descrizione. Nella descrizione ci dev'essere l'errore che viene visualizzato nel programma (almeno codice errore WinError e il percorso che viene mostrato). Se necessario, potrei chiedere di caricare il log.
## 6. Varie
* Il pulsante aggiorna aggiornerà la lista dei file, permettendo la visualizzazione dei file che verranno riordinati e il funzionamento del programma (in caso si aggiunge/rimuove qualche file/cartella alla cartella da riordinare).
* Tutti i file usati dal programma si trovano in _C:\ProgramData\File Organizer_