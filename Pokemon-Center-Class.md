
## **Pokemon Center:**
* Field Variables:
   * Player tanny
      * static because every Pokemon Center in our game will treat our main character
   * ArrayList<Pokemon> storedSpecials= new ArrayList<Pokemon>
      * every Pokemon Center MUST allow you to access all your pokemon!
* Constructor:
   * PokemonCenter(Player mainCharacter)
      * sets Tanny as the main character
* Methods:
   * heal() 
      * heals the Pokemon that the main character is carrying
   * depositPokemon()
      * allows the user to deposit the Pokemon
      * Can’t deposit pokemon if user only has 1
      * asks user what pokemon he or she would like to deposit
      * ask user to enter number of pokemon for healing
      * cancel → -1
      * puts pokemon in correct alphabetical position
   * withdrawPokemon()
      * allows the user to withdraw pokemon 
      * warns the user if there aren’t any pokemon to withdraw
      * doesn't allow user to carry more than six pokemon at a time
      * asks user which pokemon user would like to withdraw
      * asks the user to enter the number next to the pokemon to choose that pokemon
      * cancel → -1
   * releasePokemon()
      * releases this pokemon back into the wild
      * if there are no pokemon in storage to release
         * tells user you don’t have any stored pokemon
         * remind user that they can only release stored pokemon
      * otherwise → asks which pokemon user would like to release
      * cancel → -1
   * buy()
      * allows user to buy a regular pokeball, professional pokeball, weak medicine, strong medicine, or leave depending on the number they enter
      * tells user how much PokeDollars he or she has
      * verifies if the user wants a certain product
   * sell()
      * asks user what he or she would like to sell (Regular Pokeball, Professional Pokeball, Weak Medicine, Strong Medicine)
      * tells them the cost and asks user how many they would like to sell given the amount of PokeDollars he or she has
   * Main method
      * asks the user what he or she would like to do:
         * deposit pokemon, withdraw pokemon, heal pokemon, release pokemon, buy items, sell items or leave
   * getStored()
      * returns the user’s stored pokemon 
   * boolean verify(String question)
      * asks the user to verify their choice by typing “Yes” or “No”
