# Basic interaction with the game
### Starting the game

---

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the game |
| 1 | **GIVEN** | The game is installed |
|  | **WHEN** | I launch the application |
|  | **THEN** | The game starts up in the main menu |

---

### Start a new game

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Start a new game |
| 1 | **GIVEN** | The game is running and I'm in the main menu |
|  | **WHEN** | I select the _New Game_ option |
|  | **THEN** | The game prompts to choose a difficulty and enter a park name |

### Choosing difficulty
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Choose difficulty |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I choose a difficulty |
|  | **THEN** | A new game is started |

### Enter your park's name - *correctly*
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Add your |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I type in a name |
|  | **THEN** | A new game is started |

### Enter your park's name - *incorrectly*
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Add your |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I leave the input blank |
|  | **THEN** | The game prompts to give a valid name |

### Cancel creating new game
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Cancel new game |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I select the cancel button |
|  | **THEN** | The game returns to the main menu |
---

### Load game
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Load a saved game |
| 1 | **GIVEN** | The game is running and I'm in the main menu |
|  | **WHEN** | I select the _Load Game_ option|
|  | **THEN** | The saved game menu opens |

### Choose saved game
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Choose a saved game |
| 1 | **GIVEN** | The game is running and I'm in the saved game's menu |
|  | **WHEN** | I select the preferred save|
|  | **THEN** | The selected game starts|

### Cancel loading game
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Cancel load game |
| 1 | **GIVEN** | The game is running and I'm in the saved game's menu |
|  | **WHEN** | I select the cancel button|
|  | **THEN** | The game returns to the main menu|
---
### Quit to desktop from main menu
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit the game |
| 1 | **GIVEN** | The game is running and I'm in main menu |
|  | **WHEN** | I select the _Quit to desktop_ option|
|  | **THEN** | The game closes|

### Quit to desktop from ingame
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit the game |
| 1 | **GIVEN** | I'm in the game world |
|  | **WHEN** | I select the _Quit to desktop_ option|
|  | **THEN** | A Quit popup will open|

### Quit to main menu
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit to main menu |
| 1 | **GIVEN** | I'm in the game world |
|  | **WHEN** | I select the _Back to main menu_ option|
|  | **THEN** | A Quit popup will open|

### Choose to save
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Save unsaved progress |
| 1 | **GIVEN** | The Quit popup is active |
|  | **WHEN** | I select the Save option|
|  | **THEN** | The game saves and returns to the main menu|

### Choose to not save
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Return to main menu |
| 1 | **GIVEN** | The Quit popup is active |
|  | **WHEN** | I select the _No, thanks_ option|
|  | **THEN** | The game returns to the main menu|

### Cancel to quit
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Cancel quitting the game|
| 1 | **GIVEN** | The Quit popup is active |
|  | **WHEN** | I select the _Cancel_ button|
|  | **THEN** | The game paused menu closes|
---

# Gameplay
### Buying
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the shop menu|
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Shop button|
|  | **THEN** | The shop menu is opened|

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Buy an item|
| 1 | **GIVEN** | The shop menu is active and I have enough money in my balance |
|  | **WHEN** | I attempt to purchase an item|
|  | **THEN** | The item is added to my inventory, and the cost is deducted from my balance|

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Buy an item|
| 1 | **GIVEN** | The shop menu is active and I don't have enough money in my balance |
|  | **WHEN** | I attempt to purchase an item|
|  | **THEN** |A notification appears stating that I do not have enough funds, and the purchase is not completed|
---
### Selling
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the inventory menu|
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Inventory button|
|  | **THEN** | The inventory menu is opened|

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Sell an item|
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I choose an item to sell|
|  | **THEN** | The item is removed from the inventory and I receive money for it|
---
### Building / Storing / Refilling / Upgrading
| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place an item |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I select the item I want to place |
|  | **THEN** | The map opens and the item is in placement mode |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place down selected item |
| 1 | **GIVEN** | The item is in placement mode and I have a valid space available for placement |
|  | **WHEN** | I attempt to place an item |
|  | **THEN** | The item is successfully placed in the game world |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place down selected item |
| 1 | **GIVEN** | The item is in placement mode and the selected area is not suitable for placement |
|  | **WHEN** | I attempt to place an item |
|  | **THEN** | A notification appears stating that the placement is not allowed, and the item remains placement mode |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit from placement mode |
| 1 | **GIVEN** | The item is in placement mode |
|  | **WHEN** | I press the cancel button |
|  | **THEN** | The game returns to the inventory menu |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Close inventory menu |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I press the cancel button |
|  | **THEN** | The inventory menu closes |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Select a placed item |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select an item on the map |
|  | **THEN** | The item becomes selected and information regarding the item pops up |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Put away a placed item |
| 1 | **GIVEN** | The item is selected in the game world |
|  | **WHEN** | I press the Pick up button |
|  | **THEN** | The item is removed from the game world and stored in my inventory |

| 1 | Function | Story |
|---|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Refill an item |
| 1 | **GIVEN** | The item is selected in the game world |
|  | **WHEN** | I press the Refill button |
|  | **THEN** | The item is refilled and the cost is deducted from my balance |

