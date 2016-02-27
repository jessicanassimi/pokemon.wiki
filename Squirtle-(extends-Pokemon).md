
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
