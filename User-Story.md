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

### Move
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Move around |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I press WASD and/or move my mouse |
|  | **THEN** | Change position in the game world |

## Buying

### Open shop menu
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the shop menu |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Shop button |
|  | **THEN** | The shop menu is opened |

### Buy an item enough money
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Buy an item |
| 1 | **GIVEN** | The shop menu is active and I have enough money in my balance |
|  | **WHEN** | I attempt to purchase an item |
|  | **THEN** | The item is added to my inventory, and the cost is deducted from my balance |

### Buy an item not enough money

| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Buy an item |
| 1 | **GIVEN** | The shop menu is active and I don't have enough money in my balance |
|  | **WHEN** | I attempt to purchase an item |
|  | **THEN** | A notification appears stating that I do not have enough money|

---

## Selling
### Open inventory menu
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the inventory menu |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Inventory button |
|  | **THEN** | The inventory menu is opened |

### Sell an item
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Sell an item |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I choose an item to sell |
|  | **THEN** | The item is removed from the inventory and I receive money for it |

---

## Building / Storing / Refilling
### Place an item
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place an item |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I select the item I want to place |
|  | **THEN** | The map opens and the item is in placement mode |

### Place down item
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place down selected item |
| 1 | **GIVEN** | The item is in placement mode and I have a valid space available for placement |
|  | **WHEN** | I attempt to place an item |
|  | **THEN** | The item is successfully placed in the game world |

### Place down item incorrectly
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Place down selected item |
| 1 | **GIVEN** | The item is in placement mode and the selected area is not suitable for placement |
|  | **WHEN** | I attempt to place an item |
|  | **THEN** | A notification appears stating that the placement is not allowed, and the item remains placement mode |

### Quit from placement mode
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quit from placement mode |
| 1 | **GIVEN** | The item is in placement mode |
|  | **WHEN** | I press the cancel button |
|  | **THEN** | The game returns to the inventory menu |

### Close inventory menu
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Close inventory menu |
| 1 | **GIVEN** | The inventory menu is active |
|  | **WHEN** | I press the cancel button |
|  | **THEN** | The inventory menu closes |

### Select an item
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Select a placed item |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select an item in the game world|
|  | **THEN** | The item becomes selected and information regarding the item pops up |

### Pick up an item
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Put away a placed item |
| 1 | **GIVEN** | The item is selected in the game world |
|  | **WHEN** | I press the Pick up button |
|  | **THEN** | The item is removed from the game world and stored in my inventory |

### Refill a station
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Refill an item |
| 1 | **GIVEN** | The item is selected in the game world |
|  | **WHEN** | I press the Refill button |
|  | **THEN** | The item is refilled and the cost is deducted from my balance |

---

## Services
### Open services menu
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the services menu |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Services button |
|  | **THEN** | The services menu is displayed |

### Hire a ranger
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Hire a ranger |
| 1 | **GIVEN** | I have enough money and space in my ranger house and services menu is active |
|  | **WHEN** | I attempt to hire a new ranger |
|  | **THEN** | The ranger is in the game world, and the cost is deducted from my balance |

## Hire a ranger not enough money
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Hire a ranger |
| 1 | **GIVEN** | I do not have enough money in my balance and services menu is active |
|  | **WHEN** | I attempt to hire a new ranger |
|  | **THEN** | A notification appears stating that I do not have enough money to hire the ranger |

### Hire a ranger not enough space
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Hire a ranger |
| 1 | **GIVEN** | My ranger house is full and services menu is active |
|  | **WHEN** | I attempt to hire a new ranger |
|  | **THEN** | A notification appears stating that there is no available space to hire another ranger |

### Open economy panel
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the economy panel |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Economy button |
|  | **THEN** | The Economy panel is displayed |

### Change ticket price
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Modify the ticket price |
| 1 | **GIVEN** | The game is running and I'm in the game world and the Economy panel is active |
|  | **WHEN** | I modify the ticket price |
|  | **THEN** | The new price is applied |

### Open tourist statistics panel
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | View tourist statistics |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the Tourists button |
|  | **THEN** | The Tourists statistic panel is displayed |

### Change the game's speed
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Change the game speed |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I change the game speed |
|  | **THEN** | The game runs at the selected speed |

### Stop the ingame time
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Stop the game speed |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click the stop button |
|  | **THEN** | The game time stops |

### Open the minimap
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the minimap |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click on the minimap |
|  | **THEN** | The minimap panel is displayed |

### Quick travel
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Quickly move to a location |
| 1 | **GIVEN** | The minimap panel is active |
|  | **WHEN** | I select a location on the minimap |
|  | **THEN** | My view moves to the selected location |

### Open animal panel
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | View animal information |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select an animal in the game world |
|  | **THEN** | Information about the selected animal is displayed |

### Open ranger panel
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | View ranger information |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I select a ranger in the game world |
|  | **THEN** | Information about the selected ranger is displayed |

### Set to capture animal
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Assign a ranger to capture an animal |
| 1 | **GIVEN** | There is a ranger available for capturing an animal and an animal is selected |
|  | **WHEN** | I click on the set target button |
|  | **THEN** | The ranger starts capturing the animal |

### Set to capture animal not enough ranger
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Assign a ranger to capture an animal |
| 1 | **GIVEN** | There are no available rangers and an animal is selected |
|  | **WHEN** | I attempt to assign a ranger |
|  | **THEN** | A notification appears stating that no rangers are available |

### Move a ranger
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Move a ranger to a location |
| 1 | **GIVEN** | The location is accessible and a ranger is selected |
|  | **WHEN** | I click in the game world for the ranger to move there |
|  | **THEN** | The ranger moves to the specified location |

### Move a ranger to incorrect place
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Move a ranger to a location |
| 1 | **GIVEN** | The location is inaccessible and a ranger is selected |
|  | **WHEN** | I click in the game world for the ranger to move there |
|  | **THEN** | A notification appears stating that the location is unreachable |

### Open challenges panel
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Open the challenges panel |
| 1 | **GIVEN** | The game is running and I'm in the game world |
|  | **WHEN** | I click on the challenges button |
|  | **THEN** | The achievement panel is displayed |

### Collect reward
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Collect a challenge reward |
| 1 | **GIVEN** | I have completed a challenge and the challenges panel |
|  | **WHEN** | I attempt to collect the reward |
|  | **THEN** | The reward is collected into the inventory |

### Close any popup or panel or menu
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Player |
|  | **I WANT TO** | Close a panel or popup or menu |
| 1 | **GIVEN** | The game is running and I'm in the game world and a panel or popup is displayed |
|  | **WHEN** | I click on cancel button |
|  | **THEN** | The panel or popup or menu closes |

---

# NPC functions
## Tourist
### Rent a vehicle when a vehicle is available
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Tourist |
|  | **I WANT TO** | Rent out vehicle |
| 1 | **GIVEN** | A vehicle is available |
|  | **WHEN** | I'm the first in the queue |
|  | **THEN** | The vehicle is taken |
| 2 | **GIVEN** | A vehicle is not available |
|  | **WHEN** | I'm the first in the queue |
|  | **THEN** | My mood changes and I wait more |

### Pay for tickets
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Tourist |
|  | **I WANT TO** | Pay for tickets |
| 1 | **GIVEN** | The park is open |
|  | **WHEN** | I'm the first in the queue |
|  | **THEN** | I pay for the tickets |

### Change my mood
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Tourist |
|  | **I WANT TO** | Change my mood |
| 1 | **GIVEN** | I'm on a visit |
|  | **WHEN** | I see different animals |
|  | **THEN** | My mood changes for the better |
| 2 | **GIVEN** | I'm on a visit |
|  | **WHEN** | I don't see various animals|
|  | **THEN** | My mood changes for the worse |

## Ranger
### Move around
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Ranger |
|  | **I WANT TO** | Move |
| 1 | **GIVEN** | I'm in the park |
|  | **WHEN** | I choose a location |
|  | **THEN** | I move to the location |

### Look for poachers
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Ranger |
|  | **I WANT TO** | Look for poachers |
| 1 | **GIVEN** | There is a raid |
|  | **WHEN** | I move to a different position |
|  | **THEN** | I check for poachers in my area |

### Shoot poachers
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Ranger |
|  | **I WANT TO** | Shoot a poacher |
| 1 | **GIVEN** | There is a raid |
|  | **WHEN** | I see a poacher in my range |
|  | **THEN** | I shoot the poacher |

### Look for animals
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Ranger |
|  | **I WANT TO** | Look for animals |
| 1 | **GIVEN** | I have a task to hunt an animal |
|  | **WHEN** | I move to a different position |
|  | **THEN** | I check for animals in my area |

### Shoot animals
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Ranger |
|  | **I WANT TO** | Shoot an animal |
| 1 | **GIVEN** | I have a task to hunt the animal |
|  | **WHEN** | I see the given animal in my range |
|  | **THEN** | I shoot the animal |

## Poachers
### Look for animals
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Poacher |
|  | **I WANT TO** | Look for animals |
| 1 | **GIVEN** | I have enough health |
|  | **WHEN** | I move to a different position |
|  | **THEN** | I check for animals in my area |

### Capture animals
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Poacher |
|  | **I WANT TO** | Capture an animal |
| 1 | **GIVEN** | I have enough health and there is no poachers in sight |
|  | **WHEN** | I see the given animal in my range |
|  | **THEN** | I capture the animal |

### Shoot a ranger
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Poacher |
|  | **I WANT TO** | Shoot a ranger |
| 1 | **GIVEN** | I have enough health |
|  | **WHEN** | I see a ranger in my range |
|  | **THEN** | I shoot the ranger |

### Retreat
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Poacher |
|  | **I WANT TO** | Retreat |
| 1 | **GIVEN** | I don't have enough health |
|  | **WHEN** | I see a ranger in my range |
|  | **THEN** | I run away |
| 2 | **GIVEN** | I'm fighting a ranger |
|  | **WHEN** | A ranger kills a poacher |
|  | **THEN** | I run away |
| 3 | **GIVEN** | I have enough health |
|  | **WHEN** | I capture an animal |
|  | **THEN** | I run away |

## Animals
### Eat
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Animal |
|  | **I WANT TO** | Eat |
| 1 | **GIVEN** | I'm hungry |
|  | **WHEN** | I see a foodsource in my range |
|  | **THEN** | I eat the foodsource |

### Drink
| \# | Function | Story |
|----|----------|-------|
|  | **AS A** | Animal |
|  | **I WANT TO** | Drink |
| 1 | **GIVEN** | I'm thirsty |
|  | **WHEN** | I see a watersource in my range |
|  | **THEN** | I eat the watersource |

### Die  
| \#  | Function | Story |  
|-----|--------------|-----------|  
|    | **AS A**      | Animal  |  
|     | **I WANT TO**  | Die  |  
| 1   | **GIVEN**     | My health is low |  
|     | **WHEN**      | I reach a certain age or suffer damage  |  
|     | **THEN**      | I die  |  

### Age  
| \#  | Function | Story |  
|-----|--------------|-----------|  
|    | **AS A**      | Animal  |  
|     | **I WANT TO**  | Age  |  
| 1   | **GIVEN**     | Time passes  |  
|     | **WHEN**      | I reach a certain age threshold  |  
|     | **THEN**      | I grow older |  

### Move  
| \#  | Function | Story |  
|-----|--------------|-----------|  
|    | **AS A**      | Animal  |  
|     | **I WANT TO**  | Move  |  
| 1   | **GIVEN**     | I'm not currently in motion  |  
|     | **WHEN**      | I decide to move |  
|     | **THEN**      | I change location|  

### Change state  
| \#  | Function | Story |  
|-----|--------------|-----------|  
|    | **AS A**      | Animal  |  
|     | **I WANT TO**  | Change state  |  
| 1   | **GIVEN**     | My environment or needs change |  
|     | **WHEN**      | I respond to these environmental cues  |  
|     | **THEN**      | I change my state |  

### Reproduce  
| \#  | Function | Story |  
|-----|--------------|-----------|  
|    | **AS A**      | Animal  |  
|     | **I WANT TO**  | Reproduce  |  
| 1   | **GIVEN**     | I have reached a reproductive age and am in suitable conditions  |  
|     | **WHEN**      | I find a mate and am ready to reproduce  |  
|     | **THEN**      | I reproduce and produce offspring  |