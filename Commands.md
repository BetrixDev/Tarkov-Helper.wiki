### Useful Notes
- Since we're using [Discord's Slash Commands](https://discord.com/developers/docs/interactions/slash-commands) commands have **built in documentation**, this page will simply show you examples and responses to commands
- All string inputs are non case sensitive unless specified
- All inputs are required unless specified by using *<**type**-optional>*
- If an item input is not specific enough, you may be prompted to [confirm](https://github.com/BetrixEdits/Tarkov-Helper/wiki/Searching#Confirming) your search

# Commands

## General Commands

### **Barter**: Calculates the price and profit of a specified barter
```html ----- using html for coloring :)
/Barter <string>item
```
**Example**: <br> ![Barter-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/bartere.png)

**Response**: <br> ![Barter-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/barterr.png)


![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Bitcoin Farm**: Calculate the amount of money obtained from a certain amount of GPUs
```html
/BitcoinFarm <int>gpus <int-optional>compare-gpus
```
**Example**: <br> ![BitcoinFarm-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/bitcoinfarme.png)

**Response**: <br> ![BitcoinFarm-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/bitcoinfarmr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Boss**: Returns information on the specified boss
```html
/Boss <string>boss
```
**Example**: <br> ![Boss-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/bosse.png)

**Response**: <br> ![Boss-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/bossr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Caliber**: Retrieves a list of a bullets in a calibers and its penetration/damage values
```html
/Caliber <string>caliber <string-optional>sort
```
**Example**: <br> ![Caliber-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/calibere.png)

**Response**: <br> ![Caliber-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/caliberr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Dogtag**: Gets the price of a dogtags from its level
```html
/Dogtag <int>level
```
**Example**: <br> ![Dogatg-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/dogtagr.png)

**Response**: <br> ![Dogatg-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/dogtagr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Dogtag**: Gets the price of a dogtags from its level
```html
/Dogtag <int>level
```
**Example**: <br> ![Dogtag-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/dogtagr.png)

**Response**: <br> ![Dogtag-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/dogtagr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Exchange Rate**: Convert one currency to another
```html
/ExchangeRate <string>currency <int>amount  
```
**Example**: <br> ![ExchangeRate-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/exchangeratee.png)

**Response**: <br> ![ExchangeRate-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/exchangerater.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Fee**: Convert one currency to another
```html
/Fee <string>item <int>amount <int>price
```
**Example**: <br> ![Fee-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/feee.png)

**Response**: <br> ![Fee-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/feer.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **List Guns**: Returns all guns the fire the specified caliber
```html
/ListGuns <string>caliber
```
**Example**: <br> ![ListGuns-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/listgunse.png)

**Response**: <br> ![ListGuns-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/listgunsr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Map**: Returns information and maps of a certain location
```html
/map <string>map
```
**Example**: <br> ![Map-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/mape.png)

**Response**: <br> ![Map-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/mapr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Need for Quest**: Shows if the specified item is needed for a quest
```html
/NeedForQuest <string>item
```
**Example**: <br> ![NeedForQuest-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/needforqueste.png)

**Response**: <br> ![NeedForQuest-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/needforquestr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Price**: Returns the price of the specified item
```html
/Price <string>item
```
**Example**: <br> ![Price-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/pricee.png)

**Response**: <br> ![Price-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/pricer.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Price Per Slot**: Returns all items within the specified price per slot value
```html
/PricePerSlot <int>minimum <int>maximum
```
**Example**: <br> ![PricePerSlot-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/priceperslote.png)

**Response**: <br> ![PricePerSlot-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/priceperslotr.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Quest**: Retrieves basic information about a quest as well as a link to the wiki
```html
/PricePerSlot <int>minimum <int>maximum
```
**Example**: <br> ![PricePerSlot-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/priceperslote.png)

**Response**: <br> ![PricePerSlot-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/priceperslotr.png)

**Gunsmith quests** will also have their "shopping list" displayed in the message aswell: <br>
![Shopping-List](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/shoppinglist.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Spawn Chance**: Gets the spawn chances of the specified item in containers
```html
/SpawnChance <string>item
```
**Example**: <br> ![SpawnChance-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/spawnchancee.png)

**Response**: <br> ![SpawnChance-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/spawnchancer.png)

![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Stat**: Returns the unique properties of the specified item
```html
/SpawnChance <string>item
```
**Example**: <br> ![Stat-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/state.png)

**Response**: <br> ![Stat-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/statr.png)

- The stat command will display different properties depending on the item
- List of all supported item types: 
    - **Ammo**
    - **Headphones**
    - **Body Armor**
    - **Armored Rig**
    - **Keys**
    - **Tacticle Rig**
    - **Night Vision Goggles**
    - **Guns**
    - **Backpack**
    - **Grenade**
    - **Glasses**
    - **Face Shields**
    - **Helmet**
    - **All Weapons Mods**
    - **Container**
    - **Food**
    - **Drinks**
    - **Medkits**
    - **Stims**

    
![Bar](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/BarImage.png)

### **Xpto**: Calculate the experience needed to reach a certain level
```html
/Xpto <int>current <int>end
```
**Example**: <br> ![Xpto-Example](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/xptoe.png)

**Response**: <br> ![Xpto-Reponse](https://raw.githubusercontent.com/Tarkov-Helper/Image-Database/main/wiki_images/xptor.png)