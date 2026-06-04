# Responsabilità delle Classi

Il progetto segue una netta separazione tra la logica di business e l'interfaccia di visualizzazione.

## Entità e Comportamenti di Gioco
*   **`Entity` (Classe Astratta)**:  
    Classe base per tutti gli attori del gioco (personaggi e mostri). Definisce le statistiche comuni (salute, attacco, difesa, velocità) e le responsabilità di base come subire danni (`takeDamage`) e verificare se l'entità è sconfitta (`isDead`).
*   **`Playable` (Interfaccia)**:  
    Definisce il comportamento che un'entità deve avere per poter essere controllata dal giocatore. Include i contratti per l'assegnazione dell'esperienza, la gestione dell'inventario e l'allocazione dei punti statistica.
*   **`Hero` (Classe Astratta)**:  
    Estende `Entity` e implementa `Playable`. Rappresenta l'eroe controllato dall'utente. Ha la responsabilità di gestire la crescita del personaggio (salita di livello, punti statistica) e l'equipaggiamento attivo (arma e armatura), ricalcolando dinamicamente i bonus alle statistiche.
*   **`NonPlayable` (Interfaccia)**:  
    Definisce il comportamento delle entità non controllabili dal giocatore. Include i contratti per ottenere le ricompense in esperienza e per accedere alla loot table dell'entità.
*   **`Enemy` (Classe Astratta)**:  
    Estende `Entity` e implementa `NonPlayable`. Rappresenta un nemico generico. Gestisce la loot table associata e definisce i punti esperienza rilasciati alla sua sconfitta.

## Oggetti e Gestione Inventario
*   **`Item` (Classe Astratta)**:  
    La radice di tutti gli oggetti collezionabili nel gioco. Definisce la proprietà fondamentale del nome dell'oggetto.
*   **`Inventory`**:  
    Gestisce la collezione di oggetti (`Item`) posseduti da un personaggio. Offre metodi per aggiungere, rimuovere e filtrare gli oggetti per tipologia specifica.
*   **`LootTable`**:  
    Rappresenta la loot table di un nemico. Ha la responsabilità di associare probabilità percentuali di rilascio ai vari oggetti ed eseguire il calcolo del loot casuale alla morte del mostro.

## Orchestrazione e Interfaccia
*   **`BattleManager`**:  
    L'orchestratore del combattimento. Gestisce lo stato e la sequenza dei turni, calcola i danni effettivi basandosi sulle statistiche attive delle entità, calcola la fuga ed esporta i log testuali della battaglia.
*   **`MdPApplication`**:  
    Rappresenta il Controller e la View dell'interfaccia JavaFX. Gestisce l'inizializzazione del layout grafico, riceve gli input dell'utente (click dei bottoni, selezioni nei menu a discesa) e aggiorna gli elementi grafici (finestre modali, tabelle, statistiche) in base allo stato del modello.


# Adesione ai Principi SOLID
Il design del modello è stato progettato tenendo in forte considerazione i principi della buona programmazione orientata agli oggetti:
- **Single Responsibility Principle (SRP)**:  
    Ogni classe ha un unico scopo ben definito. Ad esempio, `Inventory` si occupa solo di gestire la collezione di oggetti, `LootTable` gestisce unicamente le probabilità dei drop, e `BattleManager` controlla esclusivamente le fasi del combattimento, lasciando i dettagli grafici a `MdPApplication` e la persistenza a `GameSaveManager`.
- **Open/Closed Principle (OCP)**:  
    Le classi del modello sono facilmente estensibili senza dover modificare il codice preesistente. Grazie alle astrazioni di `Hero`, `Enemy` e `Item`, è possibile implementare nuovi personaggi, nuovi mostri o nuove tipologie di armi ed oggetti senza toccare la logica interna del motore di combattimento o dei salvataggi.
- **Liskov Substitution Principle (LSP)**:  
    Qualsiasi sottoclasse può sostituire in modo trasparente la classe padre. Ad esempio, il `BattleManager` lavora con l'astrazione `Hero`, il che significa che `Warrior` e `Mage` possono essere scambiati liberamente senza alterare o rompere il comportamento del gioco.
- **Interface Segregation Principle (ISP)**:  
    I contratti comportamentali sono stati suddivisi in interfacce specifiche. Invece di creare un'unica grande interfaccia per tutte le entità, sono state definite `Playable` e `NonPlayable`, assicurando che le classi implementino solo i metodi strettamente necessari al loro ruolo.
- **Dependency Inversion Principle (DIP)**:  
    I moduli di alto livello non dipendono dai dettagli di basso livello, ma dipendono dalle astrazioni. Il motore di combattimento (`BattleManager`) dipende da `Hero` ed `Enemy` (classi astratte) e non dai dettagli concreti di `Warrior` o `Zombie`.
