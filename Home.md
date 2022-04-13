# Benvenuti nella wiki del File Organizer!
Serve aiuto durante l'utilizzo del programma? La risposta è sempre qui!

Per qualsiasi crash/errore o per richieste di funzioni, creare un nuovo thread nella sezione Issues.

_Aggiornato a 4.3_
## 1. Operazioni di spostamento/copia/backup
### 1.1 Spostamento / Copia
Lo spostamento e la copia dei file sono le funzioni base e principali del programma.
* Lo spostamento è auto esplicativo, sposta tutti i file selezionati e visualizzati nella lista, nella cartella di destinazione, senza fare altro.
* La copia dei file è la stessa cosa, ma copiando i file. In questo caso, non si può copiare i file se è abilitato il backup dei file. Questo perché i file sono già copiati all'interno della cartella di destinazione e quindi rimangono in quella di partenza, pertanto un ulteriore copia dei file in una cartella di backup userebbe solo spazio, tempo e risorse del pc.

> La copia richiede molto più tempo rispetto allo spostamento.

> Verrà creato un file `.fileorg` nella cartella di destinazione. NON eliminare questo file: serve al programma per riconoscere la cartella.

### 1.2 Modalità anteprima
La modalità anteprima permette di visualizzare i cambiamenti che verranno fatti ai file e alle cartelle, senza applicarli immediatamente.
Per abilitarla, basta cliccare la spunta "Anteprima" e avviare una qualsiasi operazione. Verranno visualizzate le cartelle create e i file spostati / copiati, quindi si potrà vedere se tutte le modifiche possono andare bene. Se sì, si può togliere la spunta e procedere con l'operazione effettiva.

### 1.3 Undo
L'undo permette di annullare l'ultima operazione di spostamento/copia direttamente dal programma. Nel caso si avesse fatto la copia dei file, questi ultimi verranno eliminati nelle cartelle riordinate, non in quella iniziale (cartella da riordinare).
Per annullare un'operazione, cliccare sul bottone "Undo". Verrà mostrata una piccola finestra in cui si possono vedere i cambiamenti che verranno fatti. SI può scegliere se non mostrare più la finestra.

### 1.4 Blocco della cartella di destinazione
La cartella di destinazione può essere bloccata, in modo che non cambi quando si seleziona un'altra cartella da riordinare.
Ogni volta che si seleziona una cartella da riordinare, ad es: `C:\Users\Kikkiu\Desktop`, la cartella di destinazione viene selezionata in automatico, ed è lo stesso percorso di quella da riordinare + File Sistemati, ad es: `C:\Users\Kikkiu\Desktop\File Sistemati`. Si può cambiare la cartella di destinazione cliccando su "Sfoglia...".
Bloccando la cartella, ciò che è descritto sopra non avviene. Quindi, se viene selezionata la seguente cartella da riordinare: `C:\Users\Kikkiu\Documenti`, la cartella di destinazione rimane `C:\Users\Kikkiu\Desktop\File Sistemati`.

Per bloccare la cartella di destinazione, basta cliccare la spunta "Blocca" a fianco della scritta "Cartella di destinazione".

### 2. Backup
* Creazione backup

Cliccando sulla spunta "Crea backup" si creerà un backup nella posizione selezionata.
> La cartella viene selezionata automaticamente, e il percorso sarà `<percorso cartella da riordinare>\Backups`. Si può cambiare cliccando su "Sfoglia...".

I file vengono copiati così come sono nella cartella di backup. Il programma non fa un backup dei file già riordinati, ma solo dei file nella cartella da riordinare. Dopodiché, procederà con lo spostamento di essi.
***
* Eliminazione dei backup

Cliccando sulla spunta "Elimina backup", tutti i backup presenti nella cartella di backup verranno eliminati. L'azione è irreversibile.
Per farlo, bisogna prima abilitare i backup cliccando sulla spunta "Crea backup", per poi cliccare sul bottone "Elimina backup". Verrà mostrata la cartella che verrà eliminata. In questo caso, la cartella NON viene ricreata subito, ma solamente alla prossima operazione e solo se la spunta "Crea backup" è attiva.
> **IMPORTANTE**: La cartella viene selezionata automaticamente, e il percorso sarà `<percorso cartella da riordinare>\Backups`. Si può cambiare cliccando su "Sfoglia...".
***

## 2. Lista file e cartelle
### 2.1 Opzioni lista file
Cliccando su "Opzioni lista file" si aprirà una finestra che mostrerà la lista dei file nella cartella da riordinare. Si può scegliere se salvare questa lista in un file di testo. Nel file di testo i file verranno salvati con: `<numero del file`, a partire da 0`> + <nome del file>`.

### 2.2 Lista cartelle
Dopo che si è fatta la prima operazione di spostamento / copia, se si seleziona la cartella di destinazione in cui ci sono le cartelle già riordinate (ad es. C:\Users\Kikkiu\Desktop\File Sistemati - File Sistemati è la cartella in cui si sono spostati i file) si può scegliere se fare 3 operazioni:
* ELIMINARE la cartella;
* RINOMINARE la cartella;
* CAMBIARE I TIPI DI FILE COLLEGATI alla cartella.

> I **tipi di file collegati** alla cartella sono tutti i file che verranno spostati all'interno di essa. Ad es: se una cartella ha come file collegati .exe e .txt, tutti i file con queste estensioni verranno spostati in questa cartella.

Per scegliere una di queste azioni, basta selezionare una cartella di destinazione che contenga cartelle create dal programma, poi selezionare una delle cartelle mostrate nella lista di destra e fare tasto destro.

### 2.3 Gestione file
Dopo aver scelto una cartella di destinazione, o una cartella riordinata (che quindi contenga il file nascosto `.fileorg` al suo interno), si può cliccare sul bottone `Gestione file` per aprire una nuova finestra. In questa finestra si può:
* Cercare un file;
* Aprire un file;
* Aprire il percorso di un file;
* Eliminare uno o più file.

> È possibile premere il tasto `Enter` dopo aver cliccato sul casella di testo per cercare un file. Altrimenti, si può cliccare l'apposito bottone di ricerca. Il bottone di refresh della pagina si trova a fianco di quello di ricerca, _in alto a destra_.

> Per selezionare più file contemporaneamente, si può usare la combinazione di tasti `CTRL A` oppure tenere selezionare un file, tenere premuto il tasto sinistro e trascinare fino a dove si vuole. Per aprire un file, si può fare doppio click sinistro, premere `Enter` oppure cliccare sul bottone `Apri file`.

## 3. Aggiornamenti automatici
Ad ogni avvio verranno cercati aggiornamenti collegandosi a questo link: https://github.com/Kikkiu17/File-organizer-ITA/tags. Il programma chiederà se procedere con l'aggiornamento. Se sì, verrà scaricato il nuovo aggiornamento, il programma poi verrà chiuso e verrà aperto il nuovo.

## 4. Errori
È possibile che ci sia un errore quando si prova a fare qualcosa. Si può vedere se compare un messaggio con scritto "Eccezione non gestita nell'applicazione". In quel caso, è consigliato segnalare l'errore su GitHub.

È consigliato scrivermi in privato l'errore, oppure caricarlo su GitHub.
### 4.1. Creare un Issue su GitHub
Se si vuole, si può creare un nuovo **Issue **su GitHub, in modo che possa vedere l'errore e correggerlo. Per farlo, andare sulla pagina principale del programma, cliccare poi su **Issues** (in alto, sotto al percorso), poi, sulla destra, cliccare su **New issue**, e poi scrivere titolo e descrizione. Nella descrizione ci dev'essere l'errore che viene visualizzato nel programma e cosa si stava facendo prima che è comparso l'errore.

## 5. Varie
* Il pulsante aggiorna aggiornerà la lista dei file, permettendo la visualizzazione dei file che verranno riordinati e il funzionamento del programma (in caso si aggiunge/rimuove qualche file/cartella alla cartella da riordinare).
***
