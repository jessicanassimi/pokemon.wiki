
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

