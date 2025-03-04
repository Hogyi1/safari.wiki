# Functional requirements

- Perzisztencia [0.5 komplexitás]
- 3D grafika [0.5 komplexitás]
- Vadőrök [0.5 komplexitás]
- Orvvadászok [0.5 komplexitás]
- Minimap [0.5 komplexitás]

## Pre-game preparations

The player have to fulfill the listed requirements to start a new game:

* Add their name
* Choose a difficulty

In case of already existings saved game files the player can choose to continue the saved game.

## Game Start

Once the player starts a new game, they are provided with initial money and instructions to guide them in starting their safari park.

## Game Flow

1. **Initial Steps**\
   With the starting capital, the player must open the park, place up to two animals, purchase the park entrance, buy a jeep, and more.
2. **First Challenge Completion**\
   After the first day, the first challenge will be completed, allowing the player to level up and unlock the next animal.
3. **First Day Revenue**\
   On the first day, the player will receive a fixed amount of revenue, which will enable them to buy food for the animals the next day.
4. **Setting the Entry Fee**\
   From level 2 onward, the player can adjust the entry fee for the park.
5. **Hiring Rangers**\
   From level 4 onward, the player can hire park rangers to help protect the animals and manage the park.
6. **Poachers Arrival**\
   Starting from day 10, poachers may appear and begin to threaten the animals.

As the player progresses, new animals, buildings, and items will unlock at each subsequent level. This starting progression is designed to help the player get the hang of the game, gradually introducing new mechanics and allowing them to build their park step by step.

## Ingame process

### The player

---

The player can do the following actions:

- Buy and sell
  * Animals
  * Facilities
  * Vehicles
  * Services
  * Nature and others
- Build
  * The already bought facilities and others
  * Upgrade the preexisting facilities
- View
  * Challenges
  * Statistics about the economy, animals and tourists
  * Minimap
- Complete challenges for different rewards
- Leveling up to unlock different items
- Save and Load games
- Speed up or stop time
- Control
  * The rangers
- Change
  * The ticket price

### Levels

---

The game offers 15 levels to reach. Each level unlocks an item in the shop and adds new challenges to the _Challenges_ panel. To earn experience points the player can do the following actions:

* Build and upgrade
* Fight back the poachers
* Sell or hunt animals
* Complete challenges
* Get positive reviews from tourists

The Leveling system provides players objectives and motivates them to keep on playing.

### Economy

---

Money is a key element of the game. Players must carefully manage their funds to continue upgrading existing facilities, purchasing new animals, and acquiring other necessary items. If the balance falls below $0, the game ends due to bankruptcy. Money can be earned by selling tickets, completing challenges, or selling items in the shop.

### Difficulty 

---

The game offers three difficulties to choose from:

* _Easy_
* _Normal_
* **Hard**

The difficulty level affects the frequency of poacher attacks, increases the prices in the shop, and introduces more difficult challenges.

The player must choose a difficulty setting before starting a new game, and this choice cannot be changed once the game has begun.

### Challenges

---

For each _level_, the game offers a variety of challenges. The difficulty of these challenges scales based on the selected game **difficulty**. Upon completing a challenge, the player can claim their rewards and earn experience points.

### Time Acceleration 

---

* There are three speed settings to choose from, each accelerating the passage of time. This can be paused, stopping time altogether.
* At night, only poachers and rangers are active, while the animals sleep and the safari park is closed.
* Opening time: 8:00 AM, Closing time: 8:00 PM

### Purchases and Construction

---

* Purchased items are placed in an inventory, which can be accessed under the "Construction" tab to place them in the game.
* Items can be sold below their original price.
* Animals are automatically placed at a starting point and are separated by type (herbivores and carnivores).
* Some items may be locked depending on the level.
* Items must be placed on the grid.

### Categories

- **Buildings**

  This category includes items such as ranger houses, parking lots, initial entrances, and paths. We can also place feeders or watering stations for the animals or any decorative items like fountains or flags that don't serve any functional purpose (This may be changed in later versions). 
- **Animals**

  This section allows you to purchase both animal types. Information about each animal will be displayed in the sidebar, and once purchased, the animals will automatically be placed in their respective areas.
- **Vehicles**

  Here, you can purchase various vehicles, initially starting with only two types. Each vehicle differs in terms of capacity and parking space.
- **Safari**

  This section includes plants, streams, lakes, and other items essential for creating a safari experience.

### Animals

---

* **Health**: The health bar indicates the animal's life points, which decrease with age and can be further affected by illnesses.

#### Animal Types

- **Herbivores**
  - These animals require water. If they don't have enough or can't find any, their health decreases. Their mood will show that they're thirsty, which also affects tourist satisfaction.
  - Herbivores consume plants, which are consumable items in the game. You can also set up feeders to provide them with food, which can be refilled for a cost.
- **Carnivores**
  - Like herbivores, carnivores need a reliable water source. If they don't get enough water, their health will deteriorate, and tourists will notice their distress through their mood.
  - Carnivores can hunt and kill other animals. If not properly fed, they can kill a herbivore in one strike, which can provide food for them for several days.
  - Carnivores can also be targeted by hunters, if directed.

#### Common Needs

- Both herbivores and carnivores need to have access to water. If water is lacking, both animal types will suffer from reduced health and their mood will reflect their thirst. This will negatively impact tourist enjoyment.
- Animals have two primary states: feeding or performing natural behaviors (resting, sleeping, etc.).

#### Behavior

- **Daytime Actions**: During the day, animals will choose a point to wander to if they're hungry or thirsty. If they are neither hungry nor thirsty, they will rest or sleep.
  - If two animals of the same species are close to each other during the day, there is a chance that they will reproduce.
- **Movement**: Rivers, mounts and other generated terrains, slows down the animals' movement, making it harder for them to reach their destination.

#### Vision and Territory

- Animals can only see a specific area around them (e.g., a 10-unit radius), but this range can be increased if they climb to higher ground.
- They can only hunt or interact with their environment within this visible area. Once they've explored a region, they essentially "see" it continuously.

#### Reproduction

- Animals can reproduce once they reach a certain age. The game does not distinguish between genders.

#### Mood

- Animals' moods reflect their immediate state of well-being, such as being hungry, thirsty, tired, resting, or sleeping.

### Tourists

---

* The primary source of income comes from the visitors.

#### Mood Monitoring

Tourists' mood can be monitored and is divided into three main factors:

- **Waiting Time**\
  If there aren't enough jeeps, the waiting time increases, which might decrease their mood and cause them to leave early.
- **Entrance Fee**\
  If the entrance fee is too high, they might decide not to pay and leave instead.
- **Overall Mood**\
  This measures how much they enjoy the safari. The more animal species they can see, the better their mood. It also takes into account the time spent in the safari, as well as the other two factors mentioned above.
- You'll also see which animal is their favorite, likely a randomly selected animal from their tour. The most popular animal is determined by the average preference of all tourists.
- Additionally, tourists will mention what they felt was missing, which is based on the animal that appears least often overall. They may request more of these animals.
- They can also leave positive reviews

### Rangers

---

* Rangers have a base that can be upgraded, or you can buy additional ones to house more rangers.
* They can get injured in battles with poachers and need to rest if their health is low.
* Each ranger is only allowed to capture one animal per day.
* Rangers receive a salary at the beginning of each month or when hired. If there isn't enough money, they will leave the park.
* Rangers have a vision range of 12 units. Within this radius, they can capture animals and engage with poachers.
* You can control the rangers by directing them to specific animals to capture or guiding them to poachers when they appear on the map.

### Poachers

---

* Poachers have health points, and their ability to capture animals depends on their remaining health.
* In each raid, poachers can capture up to two animals.
* Poachers move in random groups and have a vision range of 14 units.
* Depending on the game’s difficulty, poachers may deal more damage.
* If a poacher in the group is killed, the remaining poachers will retreat.
* Poachers avoid rangers when they can, but if they engage in combat, they will fight as a group.

### Minimap

---

* The minimap provides a top-down view of a larger area.
* It can be expanded to view the entire map.
* You can click on the minimap for fast travel.

## The End of the Game

- The game ends once the player reaches day 100 or fails to maintain their money, resulting in bankruptcy.
- If the player succeeds, they can choose to either leave the game or continue in freeplay mode.