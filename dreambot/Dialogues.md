# org.dreambot.api.methods.dialogues.Dialogues

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/methods/dialogues/Dialogues.html)

Checks if there are any available options that you can click on

## Fields

- `static int CHAT_AREA_WIDGET_ID` — 
- `static int CHAT_BOX_PARENT_ID` — 
- `static int CHAT_ENTER_VALUE_ID` — 

## Methods

- `static boolean areOptionsAvailable()` — Checks if there are any available options that you can click on
- `static boolean canContinue()` — Checks if you can continue in a dialogue via "Click here to continue" or "Click to continue"
- `static boolean canEnterInput()` — Returns true if you are able to enter input into the dialogue (like withdrawing X from bank and such)
- `static boolean canEnterInput ​(@NonNull java.lang.String prompt)()` — 
- `static boolean chooseFirstOption ​(@NonNull java.lang.String... options)()` — This will go through the provided options in order, and will choose the first available.
- `static boolean chooseFirstOptionContaining ​(@NonNull java.lang.String... options)()` — This will go through the provided options in order, and will choose the first available option that contains one of your provided options.
- `static boolean chooseOption ​(int optionIndex)()` — Chooses whether to click the given option index or press the key based on mouse distance and profiled values.
- `static boolean chooseOption ​(@NonNull java.lang.String option)()` — Chooses the index of the given option
 NOT CASE SENSITIVE
- `static boolean clickContinue()` — Attempts to click the continue dialogue
- `static boolean clickOption ​(int optionIndex)()` — Clicks the given option index.
- `static boolean clickOption ​(@NonNull java.lang.String option)()` — Clicks a dialogue option with the mouse
 NOT CASE SENSITIVE
- `static boolean continueDialogue()` — Chooses either to click continue or press space to continue based on a profiled distance of your mouse
- `static @Nullable java.lang.String getNPCDialogue()` — Gets the dialogue text in a conversation.
- `static int getOptionIndex ​(@NonNull java.lang.String option)()` — Gets the index of the option.
- `static int getOptionIndexContaining ​(@NonNull java.lang.String option)()` — Gets the option index that contains the given text.
- `static @NonNull java.lang.String @Nullable [] getOptions()` — Gets all the available options in the dialogue, not including "Click here to continue"
- `static boolean inDialogue()` — Checks if you're currently in a dialogue screen.
- `static boolean isProcessing()` — Checks if the "Please wait..." widget is present, can be found after clicking the continue button
- `static boolean spaceToContinue()` — Uses the space bar to continue
- `static boolean typeOption ​(int optionIndex)()` — Types the key of the given option index.
- `static boolean typeOption ​(@NonNull java.lang.String option)()` — Selects a dialogue option using the corresponding number key
 NOT CASE SENSITIVE
