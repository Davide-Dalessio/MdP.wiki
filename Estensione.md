# Meccanismi di Estensione

L'architettura del progetto è progettata per essere facilmente estendibile grazie all'uso di classi astratte e interfacce. Di seguito vengono descritti i punti di estensione principali.

## Aggiungere un Nuovo Eroe

1.  Creare una nuova classe che estende `Hero` (e, indirettamente, implementa `Playable`).
2.  Definire le statistiche base nel costruttore tramite `super(name, maxHealth, attack, defense, speed)`.
3.  Registrare la nuova sottoclasse nell'annotazione `@JsonSubTypes` di `Hero`.

## Aggiungere un Nuovo Nemico

1.  Creare una nuova classe che estende `Enemy` (e, indirettamente, implementa `NonPlayable`).
2.  Definire statistiche base e ricompensa in esperienza nel costruttore.
3.  Implementare il metodo astratto `buildLootTable()` per configurare il loot del nemico tramite la classe `LootTable`.
4.  Registrare la nuova sottoclasse nell'annotazione `@JsonSubTypes` di `Enemy`.
5.  Includere la nuova classe nel metodo `Enemy.getRandomEnemy()` per renderla selezionabile durante il gioco.

## Aggiungere un Nuovo Oggetto

1.  Creare una nuova classe che estende `Weapon` (bonus attacco), `Armor` (bonus difesa), o direttamente `Item` per una nuova categoria.
2.  Registrare la nuova sottoclasse nell'annotazione `@JsonSubTypes` di `Item`.
3.  Aggiungere l'oggetto alla `LootTable` dei nemici desiderati.
