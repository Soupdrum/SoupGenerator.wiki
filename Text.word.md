Generate a bunch of words

## Example:

Get a string of 13 words with the first word capitalized and with the string ending in punctuation:
```
import SoupGenerator as sg

sg.Text.word(13)
```

Get a paragraph of nonsensical words... 4 phrases with 5 to 10 words each:
```
import SoupGenerator as sg
import random

val = ''
for i in range(4):
    val = f'{val}{sg.Text.word(random.randint(5,11)}'
print(val)
```