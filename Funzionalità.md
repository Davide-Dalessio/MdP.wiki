# Funzionalità Implementate

Il gioco si basa sul sistema di combattimento a turni con varie funzionalità di supporto.

## Scelta del personaggio

Nella schermata principale, in caso non si abbia un salvataggio da caricare è possibile scegliere la classe del proprio personaggio tra quelle disponibili.

## Sistema di combattimento

Il loop principale del gioco, il combattimento inizia automaticamente scegliendo a caso uno dei mostri implementati, il giocatore ha a disposizione tre azioni principali:
- **Attacca**: Il personaggio attacca il nemico.
- **Fuggi**: Consente al personaggio di tentare la fuga.
- **Inventario**: Consente di aprire l'inventario e usare consumabili.

Se il personaggio sconfigge il nemico, guadagna punti esperienza e il loot del mostro sconfitto.
Un pulsante dedicato apparirà per iniziare un nuovo incontro.

## Scheda del personaggio

Questa Funzionalità permette di:
- Rinominare il proprio personaggio.
- Allocare punti statistica disponibili.
- Modificare il proprio equipaggiamento.

## Level Up & punti statistica

Guadagnando punti esperienza è possibile salire di livello, questo risulta in:
-Aumento delle statistiche base.
-Ottenimento di punti statistica allocabili attraverso la scheda del personaggio.

## Sistema di equipaggiamento

Questa funzione permette di equipaggiare armi e armature trovate sconfiggendo i mostri, utilizzando gli appositi menu a discesa presenti nella scheda del personaggio.
L'equipaggiamento applica un bonus alle rispettive statistiche.

## Inventario

Attraverso l'inventario è possibile utilizzare consumabili durante la battaglia.

## Salvataggio e Caricamento

Lo stato del gioco può essere salvato o caricato in qualsiasi momento.
Il sistema crea automaticamente una cartella 'saves/' nel percorso del progetto.
È possibile caricare un salvataggio direttamente dal menu pricipale saltando cosi la scelta iniziale del personaggio.