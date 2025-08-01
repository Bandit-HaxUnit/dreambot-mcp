# org.dreambot.api.methods.skills.Skills

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/skills/Skills.html)

Gets top level for skill

## Fields

- `static int SKILLS_WIDGET` — 

## Methods

- `static int getBoostedLevel ​(@NonNull Skill skill)()` — Gets top level for skill
- `static int[] getBoostedLevels()` — Get all boosted levels
 When level shows 11/9, this method returns 11
- `static int[] getExperience()` — Gets all experience
- `static int getExperience ​(@NonNull Skill skill)()` — Gets experience for skill
- `static int getExperienceForLevel ​(int level)()` — Gets experience for level
- `static int getExperienceToLevel ​(@NonNull Skill skill)()` — Gets experience to next level for skill
- `static int[] getLevels()` — Gets all levels based on experience
 When skill shows 11/9, this method has 9
- `static int getRealLevel ​(@NonNull Skill skill)()` — Gets current level for skill
- `static int getTotalLevel()` — Gets the total level of your character
- `static boolean hoverSkill ​(@NonNull Skill skill)()` — hovers over skill
- `static boolean open()` — Opens the skills Tab
