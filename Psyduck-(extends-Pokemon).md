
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
