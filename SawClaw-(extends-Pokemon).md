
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
