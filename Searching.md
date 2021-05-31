# Searching

## Table of Contents
* [Confirming](#Confirming)
* [Searching For Items](#Different-Inputs)
    * [Item Name](#Names)
    * [Short Name](#Short-Names)
    * [ID](#ID)

 <br/>
 <br/>
 
## Confirming
 - When an item search query returns multiple items, the user if asked to cofirm what item they want from a list generate of their search.
- In the example below the user inputed "keycard" and is asked to confirm what item they are refering to

![Confirming-Example](https://raw.githubusercontent.com/BetrixEdits/Tarkov-Helper/master/src/assets/WikiImages/Confirming.png)

<br/>
<br/>

## Different Inputs

### **Names**
- Every item has a name and you can also use these names to search for an item in Tarkov Helper
- To find out what the name of an item is, right-click on the item and click on "inspect" then at the top of the inspect window will be the item's name
 <br/>

![ItemName](https://raw.githubusercontent.com/BetrixEdits/Tarkov-Helper/master/src/assets/WikiImages/Item%20Name.png)

 <br/>
 <br/>

### **Short Names**
- Every Item also has a short name, these are mainly used when an item is in its grid form and is the format most people would refer to an item in
- Since multiple items share the same short name using this method to search might prompt you to [confirm](#Confirming) your search
- To find out what an item's short name is look the at the top right of an item in the grid form 
 <br/>

![ShortName](https://raw.githubusercontent.com/BetrixEdits/Tarkov-Helper/259df1f5761ffda4b71b7dd90a925e5b7bc0749d/src/assets/WikiImages/Short%20Name.png)

 <br/>
 <br/>

### **ID**
- Searching by an item's id the the most accurate way of searching since every item has a unique id and with that means what ever id is inputed is exactly what the user wants to lookup
- Finding an items id can't be done through the game but by using a simple JSON file and ctrl+f it's not too tricky
- [ItemFromName](https://gist.github.com/BetrixEdits/b507f0d1e2705405bedbbb910efbadd0): follow this link to find the item name to id conversion file and search for the item then under the "ID" key will be the item's unique id
```json
  "Highcom Striker ULACH IIIA black helmet": {
    "Name": "Highcom Striker ULACH IIIA black helmet",
    "ShortName": "ULACH",
    "ID": "5b40e1525acfc4771e1c6611"
  }
```