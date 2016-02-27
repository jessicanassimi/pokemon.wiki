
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
