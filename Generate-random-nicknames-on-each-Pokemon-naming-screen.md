[Reference commit](https://github.com/CharlesAverill/pokefirered/commit/7d5c539d8c303c799dc511696ef3ec7526c350fc)

This was a pretty simple feature to add but a ton of ROI, choosing nicknames is hard for me.

# The Names

Note: if you don't want to choose your own names, you can just use these preprocessed files for [male](https://github.com/CharlesAverill/pokefirered/blob/7d5c539d8c303c799dc511696ef3ec7526c350fc/src/data/text/nicknames_m.h) and [female](https://github.com/CharlesAverill/pokefirered/blob/7d5c539d8c303c799dc511696ef3ec7526c350fc/src/data/text/nicknames_f.h) nicknames.

Get a list of names from somewhere. I chose to use [this CMU dataset](https://www.cs.cmu.edu/Groups/AI/areas/nlp/corpora/names/) because it came pre-gendered, which was convenient.

To generate the appropriate header files with the formatted names, I ran the following python script:

```python
with open("male.txt", "r") as file:
  names = [n.strip() for n in file.readlines()]

# Filter out some names
names = [n for n in names if len(n) <= 10]
names = [n for n in names if "-" not in n]

with open("src/data/text/nicknames_m.h", "w") as file:
  for name in names:
    file.write(f'static const u8 s{name.replace(" ", "_")}[] = _("{name}");\n')

  file.write("const u8 *const sNicknamesMale[] = {\n")
  for name in names:
    file.write(f's{name.replace(" ", "_")},\n')
  file.write("};\n")
  file.write("#define NUM_NICKNAMES_M ARRAY_COUNT(sNicknamesMale)")


with open("female.txt", "r") as file:
  names = [n.strip() for n in file.readlines()]

# Filter out some names
names = [n for n in names if len(n) <= 10]
names = [n for n in names if "-" not in n]

with open("src/data/text/nicknames_f.h", "w") as file:
  for name in names:
    file.write(f'static const u8 s{name.replace(" ", "_")}[] = _("{name}");\n')

  file.write("const u8 *const sNicknamesFemale[] = {\n")
  for name in names:
    file.write(f's{name.replace(" ", "_")},\n')
  file.write("};\n")
  file.write("#define NUM_NICKNAMES_F ARRAY_COUNT(sNicknamesFemale)")
```

# The Logic

We want to modify the [naming screen](https://github.com/CharlesAverill/pokefirered/blob/7d5c539d8c303c799dc511696ef3ec7526c350fc/src/naming_screen.c) logic.
For simplicity, we're going to silently override the standard nickname screen rules (leave textbox blank if mon doesn't have a nickname, put current nickname in textbox if they do) and instead just fill the name buffer with a random name of the correct gender (or either if the mon is genderless).

We'll modify `DoNamingScreen` like so:

```c
#include "data/text/nicknames_f.h"
#include "data/text/nicknames_m.h"

void DoNamingScreen(u8 templateNum, u8 *destBuffer, u16 monSpecies, u16 monGender, u32 monPersonality, MainCallback returnCallback)
{
    // Pick random name for mon
    if (templateNum == NAMING_SCREEN_NAME_RATER) {
        do {
            if (monGender == MON_MALE) {
                StringCopy(destBuffer, sNicknamesMale[Random() % NUM_NICKNAMES_M]);
            } else if (monGender == MON_FEMALE) {
                StringCopy(destBuffer, sNicknamesFemale[Random() % NUM_NICKNAMES_F]);
            } else {
                if (Random() % 2) {
                    StringCopy(destBuffer, sNicknamesFemale[Random() % NUM_NICKNAMES_F]);
                } else {
                    StringCopy(destBuffer, sNicknamesMale[Random() % NUM_NICKNAMES_M]);
                }
            }
        } while (StringLength(destBuffer) > POKEMON_NAME_LENGTH);
    }

    // ...
```

Finally, in `sMonNamingScreenTemplate`, set `copyExistingString` to `TRUE` to tell the existing logic that `destBuffer` contains a string we want to put into the textbox.

That's it! Have fun not naming!