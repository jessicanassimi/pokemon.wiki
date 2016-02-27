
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
