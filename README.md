# Visual Narrative Engine: "The Last Botanist"

### The Concept
A consistency test using Midjourney v6. The goal was to keep a specific character (Unit-734) looking exactly the same across 5 different camera angles and lighting setups.

**The Story:** A rusty sanitation droid in a cyberpunk city discovers the last living flower and decides to protect it.

### The Engineering Approach
Instead of rolling the dice on random prompts, I used a modular prompt structure.

**1. The "Constant" (Character Object)**
I defined the robot with fixed keywords that I never changed:
> *spherical body, matte orange rusted metal, single glowing blue lens, caterpillar treads*

**2. The "Variables" (Environment)**
I changed the lighting and angle while locking the character seed.
* *Shot 1:* Wide Angle + High Contrast (Isolation)
* *Shot 3:* Macro Lens + Soft Focus (Discovery)

### Files in this Repo
* `/Story_1_The_Last_Botanist`: The final 5 frames.
* `Prompt_Log.md`: The exact prompts I used, including the failures and how I fixed them.
