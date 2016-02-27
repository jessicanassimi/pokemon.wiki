
# **The Ultimate Pokemon Code Handbook**


## **Table of Contents:**  
Play  
Player  
Pokemon Center  
Bag  
Battle  
Grass  
Location  
List of Pokemon  
Bulbasaur (extends Pokemon)  
Charmander (extends Pokemon)  
Pikachu (extends Pokemon)  
Psyduck (extends Pokemon)  
Sawclaw (extends Pokemon)  
Squirtle (extends Pokemon)


## **Play:**
* Field variables
   * Player player
   * PokemonCenter mainCharsCenter
* Constructor
   * Play
      * takes in Player and PokemonCenter
* Methods
   * public static void play()
      * gives the player options for where to go (Wild Grass, Pokemon Center, or Gym) or to save or quit
      * each choice will result in the utilization of its respective method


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


## **Bag:**
* Field variables
   * ints denoting pokeballs (regular and pro) and medicines (weak and strong)
* constructors
   * default pokeball number to 0
* methods
   * public void addRegPokeball()
      * increments regPokeballs by 1
   * public void addRegPokeball(int balls)
      * adds the inputted number of balls to the regPokeballs count
   * public void addProPokeball()
      * increments proPokeballs by 1
   * public void addWeakMedicine()
      * increments weakMedicine by 1
   * public void addWeakMedicine(int medicine)
      * adds the inputted number of weak medicine to the weakMedicine count
   * public void addStrongMedicine()
      * increments strongMedicine by 1
   * public void subRegPokeballs()
      * decrements regPokeballs by 1
   * public void subProPokeballs()
      * decrements proPokeballs by 1
   * public void subWeakMedicine()
      * decrements weakMedicine by 1
   * public void subStrongMedicine()
      * decrements strongMedicine by 1
   * public int getRegPokeballs()
      * returns regPokeballs
   * public int getProPokeballs()
      * returns proPokeballs
   * public int getWeakMedicine()
      * returns weakMedicine
   * public int getStrongMedicine()
      * returns strongMedicine
* Methods taken out: 
   * public boolean useProPokeball()
      * decrements proPokeballs by 1
      * 75% chance of catching a Pokemon
      * returns true if it catches a Pokemon and false otherwise
   * public void useWeakMedicine(Pokemon choice)
      * increases choice’s health by 10
   * public void useStrongMedicine(Pokemon choice)
      * increases choice’s health by 30
   * public boolean useRegPokeball()
      * decrements regPokeballs by 1
      * 50% chance of catching a Pokemon
      * returns true if it captures a Pokemon and false otherwise


## **Battle:**
* Field Variables:
   * private static Pokemon currentPoke;
   * private static int currentPokeIndex;
   * private static Pokemon currentOppPoke;
   * private static int currentOppPokeIndex;
   * private static Player tanny;
   * private static Player opp;
   * static Music pling = new Music("sound/Pling.wav")
   * private static boolean isStillFighting;
   * private static Scanner keyboard = new Scanner(System.in);
* Constructor:
   * public Battle(Player player, Player opposer)
   * constructs a battle mode by setting the two opponents to fight
* Methods:
   * public static void main()
      * states opponent’s pokemon, user’s pokemon, and options the user can choose (Attack, Switch Pokemon, Bag, or Run) and carries out the appropriate option
   * public static void attack()
      * allows user to choose specific attack and carries out the attack, including updating the damage, etc.
   * public static void swap()
      * allows user to choose a different pokemon to attack
   * public static int setNum(String methodName)
      * sets the method number
   * public static void swap()
      * swaps the pokemon
   * public static void bag()
      * goes into the bag inventory and asks user what they would like to use
   * public static void useRegPokeball()
      * gives the user 20% of catching the pokemon
   * public static void useProPokeball()
      * gives the user 50% of catching the pokemon
   * public static void useWeakMedicine()
      * adds 10 health to the pokemon
   * public static void useStrongMedicine()
      * adds 25 health to the pokemon
   * public static void run()
      * gives the user 50% chance of running away
   * public static void oppAttack()
      * prints all the battle stuff for opponent
   * public static void playerBattle() 
      * initiates fights against other player
      * can’t run or catch pokemon 
   *     public static void playerBag()
      * works like the bag and asks the user what they would like to use
* Methods not used:
   * public static boolean allPokemonAlive()
      * checks if all pokemon have fainted


## **Grass:** 
* Field variables:
   * private static Player tanny;
   * private static Pokemon cpuPokemon;
   * private static int cpuPokemonIndex;
   * private static ArrayList<Pokemon> pokemon;
   * private static boolean isInGrass;
   * private static Scanner keyboard = new Scanner(System.in);
   * static Music pling = new Music("sound/Pling.wav");
   * static Music grass = new Music("sound/Grass.wav");
* Constructor(s):
   * public Grass(Player mainCharacter)
      * initializes Grass
* Method(s):
   * static void main()
      * Works with Location (see Location documentation)
      * Depending on user input:
         *  moves current player (Left, Right, Up, Down)
         * print & checks move
   * initializeCPU()
      * pokemon automatically sets a Squirtle to the CPU and sets the level of the Squirtle to the level of the first pokemon of the player (tanny) and subtracts two from it
   * checkMove()
      * 50% chance of battling a pokemon
         * warns user if you don’t have any healthy pokemon & suggests to the user to heal the user’s pokemon
      * 90% chance of finding 100 PokeDollars


## **Location:**
* stores location in a 4 by 4 grid
* Constructor
   * default
   * sets location to the origin (bottom left)
* Methods
   * isRight(), isLeft(), isTop(), isBottom()
      * boolean
      * return true if player is at the respective area of the grid
   * moveRight, moveLeft, moveUp, moveDown
      * void
      * self explanatory
   * void print()
      * code to display the grid in the console


## **List of Pokemon:**
* Squirtle
   * Wartortle
   * Blastoise
* Charmander
   * Charmeleon
   * Charizard
* Bulbasaur
   * Ivysaur
   * Venusaur
* Pikachu
* Jigglypuff
* Oddish
   * Gloom
* Pidgey
   * Pidgeotto
   * Pidegeot
* Psyduck
* Weedle
   * Kakuna
   * Beedrill
* Caterpie
   * Metapod
   * Butterfree
* Sawclaw


## **Bulbasaur (extends Pokemon):**
* Field Variables:
   * Attack attack1, attack2, attack3, attack4 
      * Four moves that Bulbasaur has
   * Attack tackle, vineWhip, razorLeaf, solarBeam
      * All moves Bulbasaur can learn
   * ArrayList<Attack> getUnusedSkills
* Constructor:
   * Bulbasaur()
      * tackle: starter skill
      * vineWhip: Level 8
      * razorLeaf: Level 15
      * solarBeam: Level 22
   * Bulbasaur (int level)
      * same moves as above constructor
      * allows pokemon to evolve
      * automaticSkillAssign()
* Methods:
   * void automaticSkillAssign()
      * automatically adds a new move when the pokemon reaches a certain level
   * boolean evolve()
      * Once pokemon reaches a certain level, evolves the pokemon to either Venusaur or Ivysaur


## **Charmander (extends Pokemon):**
* Field Variables:
   * Attack attack1, attack2, attack3, attack4 
      * Four moves that Charmander has
   * Attack tackle, bubble, waterGun, bite, skullBash, hydroPump
      * All moves Charmander can learn
   * ArrayList<Attack> getUnusedSkills
* Constructor:
   * Squirtle()
      * Scratch: starter skill
      * Ember: Level 9
      * Rage: Level 22
      * Slash: Level 30
      * Flamethrower: Level 38
      * Fire Spin: Level 46
   * Squirtle(int level)
      * same moves as above constructor
      * allows pokemon to evolve
      * automaticSkillAssign()
* Methods:
   * void automaticSkillAssign()
      * automatically adds a new move when the pokemon reaches a certain level
   * boolean evolve()
      * Once pokemon reaches a certain level, evolves the pokemon to either Charizard or Charmeleon


## **PikaChu (extends Pokemon):**
* Field Variables:
   * Attack attack1, attack2, attack3, attack4 
      * Four moves that PikaChu has
   * Attack thunderShock, quickAttack, slam, thunderbolt, thunder
      * All moves PikaChu can learn
   * ArrayList<Attack> getUnusedSkills
* Constructor:
   * public PikaChu()
      * thunderShock: starter skill
      * quickAttack: Level 9
      * slam: Level 22
      * thunderbolt: Level 30
      * thunder: Level 38
   * public PikaChu(int level)
      * same moves as above constructor
      * automaticSkillAssign()
* Methods:
   * void automaticSkillAssign()
      * automatically adds a new move when the pokemon reaches a certain level
   * boolean evolve()
      * always returns false since PikaChu cannot evolve


## **Psyduck (extends Pokemon):**
* Field Variables:
   * Attack attack1, attack2, attack3, attack4 
      * Four moves that Psyduck has
   * Attack scratch, waterGun
      * All moves Psyduck can learn
   * ArrayList<Attack> getUnusedSkills
* Constructor:
   * Psyduck()
      * scratch: starter skill
      * waterGun: Level 8
   * Psyduck(int level)
      * same moves as above constructor
      * automaticSkillAssign()
* Methods:
   * void automaticSkillAssign()
      * automatically adds a new move when the pokemon reaches a certain level
   * boolean evolve()
      * always returns false since Psyduck never evolves


## **SawClaw (extends Pokemon):**
* Field Variables:
   * Attack attack1, attack2, attack3, attack4 
      * Four moves that SawClaw has
   * Attack saw, chomp
      * All moves SawClaw can learn
   * ArrayList<Attack> getUnusedSkills
* Constructor:
   * SawClaw()
      * saw: starter skill
      * chomp: Level 10
   * SawClaw(int level)
      * same moves as above constructor
      * allows pokemon to evolve
      * automaticSkillAssign()
* Methods:
   * void automaticSkillAssign()
      * automatically adds a new move when the pokemon reaches level 10
   * boolean evolve()
      * Once pokemon reaches level 10, evolves the pokemon to Jaw Claw


## **Squirtle (extends Pokemon):**
* Field Variables:
   * Attack attack1, attack2, attack3, attack4 
      * Four moves that Squirtle has
   * Attack tackle, bubble, waterGun, bite, skullBash, hydroPump
      * All moves Squirtle can learn
   * ArrayList<Attack> getUnusedSkills
* Constructor:
   * Squirtle()
      * tackle: starter skill
      * bubble: Level 8
      * waterGun: Level 15
      * bite: Level 22
      * skullBash: Level 35
      * hydroPump: Level 42
   * Squirtle(int level)
      * same moves as above constructor
      * allows pokemon to evolve
      * automaticSkillAssign()
* Methods:
   * void automaticSkillAssign()
      * automatically adds a new move when the pokemon reaches a certain level
   * boolean evolve()
      * Once pokemon reaches a certain level, evolves the pokemon to either Blastoise or Wartortle
