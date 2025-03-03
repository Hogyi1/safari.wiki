# Basic interactions with the game

### Starting the game

---

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the game |
| 1 | **GIVEN** | The game is installed |
|  | **WHEN** | I launch the application |
|  | **THEN** | The game starts up in the main menu |

---

### Start a new game

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Start a new game |
| 1 | **GIVEN** | The game is running and I'm in the main menu |
|  | **WHEN** | I select the _New Game_ option |
|  | **THEN** | The game prompts enter a park name |

### Choosing difficulty

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Choose difficulty |
| 1 | **GIVEN** | The New Game popup is active and the name is already entered |
|  | **WHEN** | I choose a difficulty |
|  | **THEN** | A new game is started |

### Enter your park's name - _correctly_

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Add your |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I type in a name |
|  | **THEN** | The game prompts to choose a difficulty |

### Enter your park's name - _incorrectly_

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Add your |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I leave the input blank |
|  | **THEN** | The game prompts to give a valid name |

### Cancel creating new game

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Cancel new game |
| 1 | **GIVEN** | The New Game popup is active |
|  | **WHEN** | I select the cancel button |
|  | **THEN** | The game returns to the main menu |

---

### Load game

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Load a saved game |
| 1 | **GIVEN** | The game is running and I'm in the main menu |
|  | **WHEN** | I select the _Load Game_ option |
|  | **THEN** | The saved game menu opens |

### Choose saved game

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Choose a saved game |
| 1 | **GIVEN** | The game is running and I'm in the saved game's menu |
|  | **WHEN** | I select the preferred save |
|  | **THEN** | The selected game starts |

### Cancel loading game

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Cancel load game |
| 1 | **GIVEN** | The game is running and I'm in the saved game's menu |
|  | **WHEN** | I select the cancel button |
|  | **THEN** | The game returns to the main menu |

---

### Quit to desktop from main menu

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit the game |
| 1 | **GIVEN** | The game is running and I'm in main menu |
|  | **WHEN** | I select the _Quit to desktop_ option |
|  | **THEN** | The _Are you sure you want to quit_ popup is displayed|


| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit the game |
| 1 | **GIVEN** | The Are you sure you want to exit popup is active |
|  | **WHEN** | I select the _Yes_ option |
|  | **THEN** | The game closes |

### Quit to main menu

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit to main menu |
| 1 | **GIVEN** | I'm in the game world |
|  | **WHEN** | I select the _Back to main menu_ option |
|  | **THEN** | A Quit popup will open |

### Choose to save

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Save unsaved progress |
| 1 | **GIVEN** | The Quit popup is active |
|  | **WHEN** | I select the Save option |
|  | **THEN** | The game saves and returns to the main menu |

### Choose to not save

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Return to main menu |
| 1 | **GIVEN** | The Quit popup is active |
|  | **WHEN** | I select the _No, thanks_ option |
|  | **THEN** | The game returns to the main menu |

### Cancel to quit

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Cancel quitting the game |
| 1 | **GIVEN** | The Quit or Are you sure to want to quit popup is active |
|  | **WHEN** | I select the _Cancel_ button |
|  | **THEN** | The game paused menu closes |

---

# Gameplay

## Buying

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the shop menu |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Shop button |
|  | **THEN** | The shop menu is opened |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Buy an item |
| 1 | **GIVEN** | The shop menu is active and I have enough money in my balance |
|  | **WHEN** | I attempt to purchase an item |
|  | **THEN** | The item is added to my inventory, and the cost is deducted from my balance |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Buy an item |
| 1 | **GIVEN** | The shop menu is active and I don't have enough money in my balance |
|  | **WHEN** | I attempt to purchase an item |
|  | **THEN** | A notification appears stating that I do not have enough money|

---

## Selling

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the inventory menu |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Inventory button |
|  | **THEN** | The inventory menu is opened |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Sell an item |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I choose an item to sell |
|  | **THEN** | The item is removed from the inventory and I receive money for it |

---

## Building / Storing / Refilling

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place an item |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I select the item I want to place |
|  | **THEN** | The map opens and the item is in placement mode |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place down selected item |
| 1 | **GIVEN** | The item is in placement mode and I have a valid space available for placement |
|  | **WHEN** | I attempt to place an item |
|  | **THEN** | The item is successfully placed in the game world |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place down selected item |
| 1 | **GIVEN** | The item is in placement mode and the selected area is not suitable for placement |
|  | **WHEN** | I attempt to place an item |
|  | **THEN** | A notification appears stating that the placement is not allowed, and the item remains placement mode |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit from placement mode |
| 1 | **GIVEN** | The item is in placement mode |
|  | **WHEN** | I press the cancel button |
|  | **THEN** | The game returns to the inventory menu |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Close inventory menu |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I press the cancel button |
|  | **THEN** | The inventory menu closes |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Select a placed item |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select an item in the game world|
|  | **THEN** | The item becomes selected and information regarding the item pops up |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Put away a placed item |
| 1 | **GIVEN** | The item is selected in the game world |
|  | **WHEN** | I press the Pick up button |
|  | **THEN** | The item is removed from the game world and stored in my inventory |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Refill an item |
| 1 | **GIVEN** | The item is selected in the game world |
|  | **WHEN** | I press the Refill button |
|  | **THEN** | The item is refilled and the cost is deducted from my balance |

---

## Services

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the services menu |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Services button |
|  | **THEN** | The services menu is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Hire a ranger |
| 1 | **GIVEN** | I have enough money and space in my ranger house and services menu is active |
|  | **WHEN** | I attempt to hire a new ranger |
|  | **THEN** | The ranger is in the game world, and the cost is deducted from my balance |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Hire a ranger |
| 1 | **GIVEN** | I do not have enough money in my balance and services menu is active |
|  | **WHEN** | I attempt to hire a new ranger |
|  | **THEN** | A notification appears stating that I do not have enough money to hire the ranger |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Hire a ranger |
| 1 | **GIVEN** | My ranger house is full and services menu is active |
|  | **WHEN** | I attempt to hire a new ranger |
|  | **THEN** | A notification appears stating that there is no available space to hire another ranger |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the economy panel |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Economy button |
|  | **THEN** | The Economy panel is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Modify the ticket price |
| 1 | **GIVEN** | The game is running and I'm in the game world and the Economy panel is active |
|  | **WHEN** | I modify the ticket price |
|  | **THEN** | The new price is applied |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | View tourist statistics |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Tourists button |
|  | **THEN** | The Tourists statistic panel is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Change the game speed |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I change the game speed |
|  | **THEN** | The game runs at the selected speed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Stop the game speed |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the stop button |
|  | **THEN** | The game time stops |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the minimap |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click on the minimap |
|  | **THEN** | The minimap panel is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quickly move to a location |
| 1 | **GIVEN** | The minimap panel is active |
|  | **WHEN** | I select a location on the minimap |
|  | **THEN** | My view moves to the selected location |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | View animal information |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select an animal in the game world |
|  | **THEN** | Information about the selected animal is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | View ranger information |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select a ranger in the game world |
|  | **THEN** | Information about the selected ranger is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Assign a ranger to capture an animal |
| 1 | **GIVEN** | There is a ranger available for capturing an animal and an animal is selected |
|  | **WHEN** | I click on the set target button |
|  | **THEN** | The ranger starts capturing the animal |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Assign a ranger to capture an animal |
| 1 | **GIVEN** | There are no available rangers and an animal is selected |
|  | **WHEN** | I attempt to assign a ranger |
|  | **THEN** | A notification appears stating that no rangers are available |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Move a ranger to a location |
| 1 | **GIVEN** | The location is accessible and a ranger is selected |
|  | **WHEN** | I click in the game world for the ranger to move there |
|  | **THEN** | The ranger moves to the specified location |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Move a ranger to a location |
| 1 | **GIVEN** | The location is inaccessible and a ranger is selected |
|  | **WHEN** | I click in the game world for the ranger to move there |
|  | **THEN** | A notification appears stating that the location is unreachable |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the challenges panel |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click on the challenges button |
|  | **THEN** | The achievement panel is displayed |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Collect a challenge reward |
| 1 | **GIVEN** | I have completed a challenge and the challenges panel |
|  | **WHEN** | I attempt to collect the reward |
|  | **THEN** | The reward is collected into the inventory |

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Close a panel or popup or menu |
| 1 | **GIVEN** | The game is running and I'm in the game world and a panel or popup is displayed |
|  | **WHEN** | I click on cancel button |
|  | **THEN** | The panel or popup or menu closes |

