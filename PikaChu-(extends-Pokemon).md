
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
