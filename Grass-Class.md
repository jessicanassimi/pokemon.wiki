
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
