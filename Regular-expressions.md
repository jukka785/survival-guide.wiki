[Regexpal](http://regexpal.com.s3-website-us-east-1.amazonaws.com)

|             |   |
| ------------- |:-------------:|
| .     | Any character except newline |
| \ . | . (dot) |
| a      | The character a      |
| ab | The string ab      |
| a|b | a or b
| a* | 0 or more a's |
| * | 0 or more |
| + | 1 or more |
| ? | 0 or 1 |
| colou?r | "color" or "colour" |
| {2} | exactly 2 |
| {2,5} | between 2 and 5 |
| {2,} | 2 or more

|             |   |
| ------------- |:-------------:|
| \d    | digit |
| \D      | non-digit      |
| \s | whitespace |
| \S | non-whitespace |
| \w | word character |
| \W | non-word character |
| [0-9] | \d |
| [A-Za-z0-9_ ] | \w |
| [ \t\r\n\f ] | \s |
| [ab-d | a, b, c or d |

|             |   |
| ------------- |:-------------:|
| [^]    | negated character set |
| [^@]      | match any character except @      |
| [^@.]      | match any character except @ and .     |
| ^ | beginning of a string |
| $ | end of a string |
| (sub){2} | matches subsub |
| (sub)?pat | matches sub or pat |

| = or

## Examples

|             |   |
| ------------- |:-------------:|
| \w [A-Za-z]oy[ -]?[Bb]oats?    | "a toyboat" or "9 toyboats" or "5 Toy-Boat" |
| \d{3}-\d{2}-\d{4}      | "000-35-6548" or "000-67-6587" |

### ^(www\.)?google\.(com|net)$ 

##### Match:

www.google.com

google.net

### ^pro\w{5,7}[^g]$

##### Match:

projector

protractor

projected


##### Exclude:

proctor

my projector

projecting

projectorlight

### ^[3-7]+$

##### Match:

3456

34567

##### Exclude:

23456

345678

