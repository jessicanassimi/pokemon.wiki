
## **Player:**
* Field variables
   * ArrayList<Pokemon> pokemonList
   * ArrayList<Pokemon> storedSpecies
   * Location location
   * Bag bag
   * Int money
* Constructor (ArrayList<Pokemon> pokemon, Location loc)
   * constructs a player with given pokemon and location
* Methods
   * public ArrayList<Pokemon> getPokemon()
      * returns an ArrayList of pokemon
   * public ArrayList<Pokemon> getStored()
      * returns stored pokemon
   *  public void set(int i, Pokemon newPoke)
      * takes int representing index of ArrayList and Pokemon representing desired pokemon
      * allows user to set a pokemon in their ArrayList
   *  public Location getLocation()
      * returns the player’s location
   * public Bag getBag()
      * returns the player’s bag
   * public void move(Location newLoc)
      * moves the player to a given location
   * public void battle(Player opponent)
      * creates an instance of a Battle (object)
   * public boolean isStillFighting
      * boolean returns whether the battle is still happening
   * public void addPokemon(Pokemon temp)
      * adds pokemon to storedSpecies when a pokemon is caught
   * public void addMoney(int cash)
      * adds money to the user’s money
   * public void loseMoney(int cash)
      * subtracts money from the user’s money
   * public int getMoney()
      * returns money
   * public boolean arePokemonAlive()
      * checks if pokemon has fainted or not
   * public void printStatus()
      * prints the status such as the pokemon, the exp, the health,  & level
