📌 SequenceItemCreate.ini — Simplified and Readable Guide

The SequenceItemCreate.ini file defines the World Drop System, a mechanic used to grant rewards after defeating a certain number of monsters on the game world. Each sequence group specifies how many mobs must be killed and which item grades are allowed depending on the mob level. Using incorrect syntax or missing values can break the system.

The file begins by defining how many sequence groups exist:

[SEQUENCE_GROUP_COUNT]
COUNT=1

The COUNT value must match the total number of sequence groups defined below. Every group must have a valid configuration; otherwise, the sequence system may fail. The vanilla client uses up to 7 groups, but the system supports a maximum of 8.

Each sequence group defines the drop behavior. Example:

[SEQUENCE_GROUP_1]
SEQUENCE=10
GRADE_0=1
GRADE_1=1
GRADE_2=1
GRADE_3=1
GRADE_4=1
GRADE_5=1
GRADE_6=1
GRADE_7=0
GRADE_8=0
GRADE_9=0


SEQUENCE determines how many monsters must be killed before a world drop can occur. This number is not static and may vary slightly, but overall is precise.

GRADE_0 through GRADE_9 indicate which grades are allowed. In addition, each grade automatically corresponds to a fixed level range of the Mobs when the sequence triggers:

GRADE_0 applies to level range 1–9

GRADE_1 applies to 10–19

GRADE_2 applies to 20–29

GRADE_3 applies to 30–39

GRADE_4 applies to 40–49

GRADE_5 applies to 50–59

GRADE_6 applies to 60–69

GRADE_7 applies to 70–79 (unused in Classic)

GRADE_8 applies to 80–89

GRADE_9 applies to 90–99 (maximum supported level)

These level increments are hard-coded and cannot be changed. Even if a grade is disabled with a value of 0, the level range still exists but will not trigger any sequence reward.

There are several important restrictions that must be followed. Mob levels must be between 1 and 99; any monster outside this range is ignored by the system. In addition, the monster’s Money1 value must be greater than 0. If Money1 is zero, the mob will not count toward sequence progress. This includes boxes and some event mobs.

The internal grade limit is 3072. Any grade value higher than that will be skipped. Also, the system supports a maximum of 8 sequence groups, although retail only used 7. To avoid issues, you should always define all ten grade lines (GRADE_0 through GRADE_9) even if some are set to 0. Removing lines breaks the expected structure and may cause unexpected behavior.

The system is sensitive to syntax and formatting. It is recommended to keep the same structure and sequence order used in vanilla files. Changes to SEQUENCE, grade availability, or player level brackets do not require a server restart in all cases, but restarting ps_game.exe is needed after modifications to ensure a true reload.
