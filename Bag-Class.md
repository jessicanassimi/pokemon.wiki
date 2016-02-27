
## **Bag:**
* Field variables:
   * ints denoting pokeballs (regular and pro) and medicines (weak and strong)
* Constructor:
   * default pokeball number to 0
* Methods:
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
