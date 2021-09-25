### Useful Notes

-   Since we're using [Discord's Application Commands](https://discord.com/developers/docs/interactions/application-commands), commands have **built in documentation**
-   All string inputs are non case sensitive unless specified
-   If an item input is not specific enough, you may be prompted to [confirm](https://github.com/BetrixEdits/Tarkov-Helper/wiki/Searching#Confirming) your search
-   Feel free to copy and pate the command example text and view the response to gain a further understanding of the command

## Table of Contents

-   [Economy](#Economy-Commands)
    -   [Barter](#Barter)
    -   [Exchange Rate](#Exchange-Rate)
    -   [Fee](#Fee)
    -   [Price](#Price)
    -   [Price Notify](#Price-Notify)
    -   [Price Per Slot](#Price-Per-Slot)
-   [Items](#Items)

# Economy Commands

### **Barter** - Calculates the price and profit of a specified barter

-   Lists items required to complete the barter
-   Shows cost of barter compared to up-front Flea Market cost
-   Shows profit gained from using barter versus buying off Flea Market

Ex: `/barter item: redrebel`

### **Exchange Rate** - Convert one currency to another

-   Takes one currency and will show its value converted to the other two currencies

Ex: `/exchangerate currency: rub amount: 1000000`

### **Fee** - Calculate the fee for the sell price of an item and the profit

-   Lists: Fee, Flea Market Price and Profit based on _(selling price - fee)_
-   If price is not specified, then cheapest Flea Market price will be used instead
-   If amount if not specified, then it will assume the selling amount is 1

Ex: `/fee item: redrebel`

### **Price** - Returns price info of a specified item

-   Lists: Current Price, Average 24h Price, Price Per Slot, Best Trader to sell to, Best place to buy from
-   Also has a price history chart with a 24hr range

Ex: `/price item: access`

### **Price Notify** - Notifies you when an item drops below a specified price

Ex: `/pricenotify item: access maximum: 210000`

### **Price Per Slot** - Displays all items within a specified price per slot value

Ex: `/priceperslot minimum: 500000 maximum: 10000000`

# Item Commands
