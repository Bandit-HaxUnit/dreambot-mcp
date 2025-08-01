# org.dreambot.api.methods.skills.SkillTracker

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/skills/SkillTracker.html)

Created by Nezz on 11/3/2014.


## Methods

- `static long getGainedExperience ​( Skill s)()` — Gets the gained experience since skill tracking began
- `static int getGainedExperiencePerHour ​( Skill s)()` — Gets gained experience per hour based on Skill start time
- `static int getGainedLevels ​( Skill s)()` — Gets gained levels of Skill
- `static int getStartExperience ​( Skill s)()` — Gets the starting experience value of the Skill.
- `static int getStartLevel ​( Skill s)()` — Gets the Starting level of the Skill
- `static long getStartTime ​( Skill s)()` — Gets the start time of the Skill
- `static long getTimeToLevel ​( Skill s)()` — Get the estimated amount of time in milliseconds until the next level at the current hourly rate.
- `static boolean hasStarted ​( Skill skill)()` — Checks if a skill has tracking started successfully
- `static void reset ​( Skill s)()` — Resets the current values of a Skill in the tracker
- `static void resetAll()` — Sets all skill trackers to 0
- `static void start()` — Starts tracking all skills, will reset the tracker if already started
- `static void start ​(boolean reset)()` — Starts tracking all skills with option to reset values if skill has been previously started
- `static void start ​( Skill s)()` — Starts tracking a skill, will reset the tracker if already started
- `static void start ​( Skill ... skill)()` — Starts tracking one or more skill, will reset the tracker if already started
- `static void start ​( Skill s,
     boolean reset)()` — Starts tracking a skill with option to reset values if skill has been previously started
