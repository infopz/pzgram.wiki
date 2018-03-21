# Guida a pzgram
## Download e Informazioni Generali
Per scaricare pzgram si puo scegliere uno dei due modi:
* pip: `pip install pzgram`
* GitHub: dalla pagina GitHub del progetto scaricare e estrarre la cartella contenente i file di pzgram. La cartella dovra' essere messa nella stessa cartella del file .py che utilizzera' pzgram

Per creare un bot utilizzando pzgram bastano queste tre righe di codice:
1. Importare pzgram con `import pzgram`
2. Creare l'oggetto che rappresentera' il bot con `bot = pzgram.Bot("API_KEY_FROM_BOTFATHER")`
3. Far partire il bot con `bot.run()`


Importante: Qualsiasi riga di codice scritta dopo bot.run verra' ignorata

## Aggiungere comandi
Per aggiungere un comando al bot, bisogna creare la funzione che verra' richiamata quando verra' ricevuto quel comando.

La funzione puo ricevere questi parametri:
* **message**: Oggetto contentente tutti i dettagli del messaggio
* **chat**:  Oggetto che rappresenta la chat di provenienza
* **bot**: Oggetto che rappresenta il bot stesso


Un esempio di comando molto semplice puo essere:
```python
def ping_command(message, chat):
    print(message.text)
    chat.send("Pong")
```
Una volta creata la funzione, per collegarla al comando bisogna passarla al metodo `set_commands` tramite un dizionario che come chiave ha il nome del comando, e come valore ha il nome della funzione da collegare (Senza includere le parentesi)
```python
comandi = {"ping": ping_command}
bot.set_commands(comandi)
```
Il metodo `set_commands` va richiamato una sola volta, quindi per collegare piu' comandi bastera' aggiungere altre voci al dizionario

## Funzioni aggiuntive
pzGram offre anche altre funzioni che possono essere collegate al bot, che verranno eseguite in determinate situazioni
* **startFunc**: Funzione che viene eseguita all'avvio del bot
* **endFunc**: Funzione che viene richiamata alla chiusura del programma
* **processAll**: Funzione che riceve tutti i messaggi e che puo essere utilizzata per fare operazioni su di essi
* **processMessage**: Funzione che riceve i messaggi che non sono comandi, e che quindi hanno richiamato la loro funzione

`processMessage` e `processAll` possono ricevere gli stessi parametri dei comandi, invece `startFunc` e `endFunc` possono ricevere solamente `bot`.

Ogni funzione e' un parametro dell'oggetto Bot, quindi per collegare una funzione ad una determinata azione del bot, bisognera' fare:
```python
def print_type(message):
    print(message.type)

bot.processMessage = print_type
```
In questo esempio ho collegato a `processMessage` la funzione `print_type`, quindi, per ogni messaggio che arrivera' e non sara' un comando verra' stampato il tipo del messaggio (es. text, photo, sticker, etc..)

## Timer
pzgram mette a disposizione un meccanismo chiamato timer, che consente di eseguire delle funzioni ogni tot di secondi.

Le funzioni timer possono ricevere come parametre solamente `bot`.

Come per le funzioni e i comandi, i timer possono essere collegati al bot tramite il metodo `set_timers` al quale bisogna passare un dizionario che come chiave ha il numero di ogni quanti secondi la funzione si deve ripetere (come int), e come valore il nome della funzione senza parentesi.

Il numero di secondi ha un massimo di 86399 (23h 59m 59s).

```python
def is_alive(bot):
    pzgram.Chat(CHAT_ID, bot).send("Il bot e' ancora online")

bot.set_timers(3600: is_alive)
```
In questo esempio il bot ogni ora invia un messaggio alla chat specificata dicendo che e' ancora online.

## Tastiera Personalizzata
Per inviare insieme a un messaggio la tastiera personalizzata bisogna fare un array di array. Ogni array inserito in quello piu grande rappresenta una riga, e andranno riempiti con delle stringhe.
Esempio
```
keyboard = [["Button1", "Button2"], ["Button3"]]

Button1 Button2
    Button3
```

Una volta creato l'array, bisognera' passarla alla funzione `pzgram.create_keyboard`. Oltre che a passare la tastiera si possono passare altri due parametri:
* one_time: Bool (default: False) Dice se la tastiera' scoparira' dopo aver spinto un bottone
* resize: Bool (default: True) Riduce la grandezza dei pulsanti al minimo (Per evitare di avere una tastiera che occupi meta' schermo)

Una volta preso l'oggetto creato dalla funzione si potra' passare al `chat.send()` o ad un'altro metodo di invio messaggi, come parametro `reply_markup`

Esempio Completo:
```python
arr = [["Button1", "Button2"], ["Button3"]]
keyboard = pzgram.create_keyboard(arr, one_time=True)
chat.send("Spingi un pulsante", reply_markup=keyboard)
```

# Oggetti
Per tutti gli oggetti qui rappresentati i loro attributi e i parametri dei metodi potrebbero cambiare in base al tipo di dato e ai dati forniti da telegram, si consiglia una visione delle [API ufficiali di telegram](https://core.telegram.org/bots/api#available-types) per maggiori chiarimenti e dettagli
## Message
`Message` e' l'oggetto che rappresenta un messaggio e tutto cio che ne riguarda (chat di provenienza, utente, data, etc..)

I parametri principali di `message` sono:
* **type**: Tipo del messaggio (es. text, photo, sticker, location, etc..)
* **sender**: Oggetto User rappresentante l'utente che ha inviato il messaggio
* **chat**: Oggetto Chat rappresentante la chat di provenienza
* **date**: Numero intero rappresentate la data e l'ora di invio del messaggio (Come [Unix Epoch Time](https://it.wikipedia.org/wiki/Tempo_(Unix)))

Gli attributi che non verranno forniti da Telegram saranno comunque presente ma impostati come None.

I metodi attualmente disponibili sono:
* **reply** (con varianti per tipo di dato da inviare): invia un messaggio in risposta al messaggio precedente
* **forward**: richiede un parametro `chat_id` e inoltrera' il messaggio che rappresenta a quella chat
* **delete**: elimina il messaggio rappresentato (Si possono eliminare solamente i messaggi che invia il bot)

## Chat
L'oggetto `Chat` rappresenta una chat di telegram, che puo essere sia un gruppo che la chat con un utente singolo.

I metodi disponibili sono:
* **send** (con varianti per tipo di messaggio): invia un messaggio alla chat
* **forward_message**: richiede il `message_id` del messaggio da inoltrare e il `chat_id` della chat che dovra' ricevere il messaggio inoltrato
* **delete_message**: richiede un `message_id` ed elimina quel messaggio

## User
L'oggetto `User` rappresenta un utente di telegram.

I metodi disponibili sono:
* **send** (con varianti per tipo di messaggio): invia un messaggio all'utente
* **get_profile_photos**: ritorna una lista di liste di foto del profilo di quell'utente. Vedi `Photo`

## Photo, Video, Audio, Voice, VideoNote e Document
Rappresentano i corrispettivi oggetti se inviati in un messaggio

Per tutti questi oggetti l'unico metodo disponibile e' `save`, al quale va passato un percorso di un file che verra' creato e dove verra' salvato l'oggetto
