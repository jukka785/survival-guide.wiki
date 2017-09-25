# Grep

`-i` ignore the case

`-r` searches directories recursively

`-w` word search

`-A` prints specified N lines after the match

`-B` prints specified N lines before the match

`-C` prints specified N lines before AND after the match

`-v` display all lines NOT matching the specified pattern

`-c` display only a count of matching lines

`-n` precedes each line with the relative line number in the file

### Examples

`grep -A 3 -i -r "mau mau" irclogs/`

`grep -irw "mau" irclogs/`

`grep -ir -n "miu" irclogs/`