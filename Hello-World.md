Come ogni guida che si rispetti, comincio col presentare un banale "Hello World" che si occuperà di stampare a schermo, per l'appunto, la scritta "Hello World!".

###Librerie
Innanzitutto si devono richiamare le librerie che ci servono, nel nostro caso ci serve stampare a schermo un testo, quindi richiamiamo la libreria dedicata **iostream** in questo modo:

`#include<iostream>`

Proseguiamo con l'utilizzare una breve riga utile per risparmiare tempo durante la scrittura del codice:

`using namespace std;`

Mai dimenticare il ";" alla fine di ogni riga di codice, è fondamentale per il corretto funzionamento del programma.

Adesso proseguiamo con la scrittura del metodo **main** dove vengono eseguite le istruzioni durante l'avvio del programma, in questo modo:

`main() {}`

Abbiamo aggiunto un metodo vuoto(**void**) e ne abbiamo delimitato il campo contenente le istruzioni con le **parentesi graffe {}**

Infine occupiamoci dell'istruzione che stampa a schermo il nostro testo: Il **cout**. utilizzando la seguente sintassi all'interno delle parentesi graffe:

`cout<<"Hello World";`

Il codice completo dovrebbe corrispondere al seguente:

`#include<iostream>`

`using namespace std;`

`main() {`

`cout<<"Hello World";`

`}`

