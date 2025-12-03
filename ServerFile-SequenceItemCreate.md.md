# 🎯 SequenceItemCreate.ini Documentation

This file controls the **Sequence Drop System**, used to define item drop groups based on:
- Mob quantity
- Mob level range
- Item grades (tier)

Incorrect settings can break the feature, so follow these rules carefully.

---

## 🔢 [SEQUENCE_GROUP_COUNT]

```ini
[SEQUENCE_GROUP_COUNT]
COUNT=1

Meaning

Defines how many sequence groups exist in the file.

✔ Each group must have a valid configuration.
✘ Missing groups or invalid syntax may cause server crashes or sequences not working.

📌 Vanilla files contain up to 7 groups, but the system supports 8 maximum.

🧩 Sequence Group Structure

Example group:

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


<html><body>
<!--StartFragment--><h3 data-start="1110" data-end="1134">Properties Explained</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Property | Description
-- | --
SEQUENCE=X | Number of mobs required to trigger the sequence drop. Dynamically checked in gameplay.
GRADE_0-9 | Item grade availability and level range mapping (see below).

</div></div><!--EndFragment-->
</body>
</html>
