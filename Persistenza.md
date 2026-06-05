# Organizzazione dei Dati e Persistenza
Il progetto utilizza la libreria **Jackson** per serializzare e deserializzare lo stato di gioco in formato **JSON**.
## Struttura dello Stato di Gioco
La classe `GameState` è un semplice contenitore (POJO) che aggrega tutti i dati necessari a rappresentare una partita:
*   L'eroe controllato dal giocatore (`Hero`).
*   Il nemico attualmente in combattimento (`Enemy`).
*   Il registro della battaglia (`List<String>`).
## Salvataggio e Caricamento
La classe `GameSaveManager` è l'unico punto di accesso per la persistenza. Utilizza un `ObjectMapper` di Jackson per:
*   **Salvare** (`saveGame`): Serializza un oggetto `GameState` in un file JSON formattato con indentazione.
*   **Caricare** (`loadGame`): Deserializza un file JSON ricostruendo l'oggetto `GameState` completo.
Il salvataggio viene attivato dall'utente tramite un `FileChooser`. Il nome del file viene generato automaticamente nel formato `save_<nome>_<data>.json`.
## Proprietà Escluse dalla Serializzazione
Alcune proprietà derivate o calcolate sono annotate con `@JsonIgnore` per evitare ridondanza nel file di salvataggio:
*   `Entity.isDead()`: Valore derivato dalla salute.
*   `Hero.getStatPoints()`, `Hero.getEquippedItems()`: Valori ricalcolati dinamicamente.
*   `Inventory.getWeapons()`, `Inventory.getArmors()`: Viste filtrate dell'inventario.
*   `Enemy.getLoot()`: Risultato calcolato dalla `LootTable`.

## Gestione del Polimorfismo
La serializzazione di gerarchie polimorfiche richiede che Jackson sappia quale sottoclasse concreta istanziare per un campo di tipo astratto (es. un `Hero` può essere un `Warrior` o un `Mage`).
Questo è risolto tramite le annotazioni `@JsonTypeInfo` e `@JsonSubTypes` sulle classi astratte:
| Classe Base | Sottotipi Registrati             |
|-------------|----------------------------------|
| `Hero`      | `Warrior`, `Mage`                |
| `Enemy`     | `Zombie`, `Skeleton`             |
| `Item`      | `Sword`, `Shield`, `HealthPotion`|

Jackson aggiunge una proprietà `"type"` al JSON (es. `"type": "warrior"`) che gli permette di ricostruire l'oggetto corretto durante il caricamento.