Struttura del mavlink:

6 bytes header :
    0. message header, sempre 0xFE 
    1. message length 
    2. sequence number – da 1 a 255 
    3. System ID – chi sta mandando il messaggio 
    4. Component ID- quale componente del sistema sta mandando il messaggio, (su APM non è utilizzato) 
    5. Message ID ( 0 = heartbeat e tanti altri ) 

Payload variabile: (le informazioni che vogliamo scambiare)

Checksum: Per individuare possibili errori.

SystemID: Coincide con il parametro SYSID_THISMAV in memoria sull’ “APM mittente”, identifica il mittente del messaggio ed è presente in tutti I messaggi, il software che riceve controlla regolarmente questo numero in modo da sapere se il messaggio è rivolto ad esso. Il SystemID deve infatti coincidere con il parametro SYSID_MYGCS in memoria sull’  “APM destinatario”.
Component ID: Su APM coincide con SystemID.
MessageID:  E’ presente in tutti I messaggi, a seconda del messageID ricevuto il software  è in grado di riconoscere il tipo di messaggio, il numero di byte che compongono il payload e il significato dei singoli byte.

Trasmissione:
Ogni dispositivo che utilizza il protocollo mavlink per comunicare, sia esso un drone una GCS o qualsiasi altro apparecchio,  spedisce a 1Hz il messaggio Heartbeat che contiene le informazioni fondamentali (tipo di mezzo, modello autopilota, stato del mezzo, versione del mavlink che utilizza).

Ricezione:
Alla ricezione di un messaggio, ogni dispositivo controlla:
- Checksum
- ID mittente (systemID == sysid_mygcs), scartando il messaggio se non è   per lui
- messageID; se questo è riconosciuto, interpreta correttamente il payload ricevuto per poi utilizzarlo
Inoltre il software registra il tempo trascorso fra due heartbeat ricevuti e il loro numero, in modo da rimanere in sincronia con l’altro dispositivo e sapere se è ancora connesso (la sincronia serve per alcuni scambi di dati, ad esempio quando vengono aggiornati i parametri). L’APM ad esempio può innescare un Failsafe, quando smette di ricevere heartbeat per un periodo di 5 secondi (5 heartbeat)

MAVLink Type Enumerations
Questi enumeratori sono definiti nella libreria Mavlink, contengono interi che rappresentano le parole chiave utilizzate nei messaggi, la lista completa è consultabile sul sito:    https://pixhawk.ethz.ch/mavlink/ 
MAVLink MessageIDs
Sullo stesso sito è presente la lista completa dei messageIDs (e quindi tutti i possibili messaggi mavlink) disponibili con il protocollo. Ogni messageID è accompagnato dal numero intero che lo identifica (0 = heartbeat, 30 = attitude, ecc..) e da una tabella contenente il payload. I payload hanno pesi differenti a seconda del messaggio e sono composti da diversi tipi di variabili.
