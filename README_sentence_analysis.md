# sentence_analysis

## Description

`sentence_analysis` is a character-by-character text processing algorithm that reads a sentence terminated by a period (`.`) and computes three statistics about it using exactly three counter variables:

- **Length** — the total number of characters in the sentence, including the terminating period.
- **Words** — the total number of words, assuming words are separated by single spaces.
- **Vowels** — the total number of vowel characters (both uppercase and lowercase: `a, e, i, o, u, A, E, I, O, U`).

The algorithm demonstrates fundamental programming concepts including sequential reading, loop control with a sentinel value, conditional counting, and the use of accumulator variables.

---

## Algorithm Source

```algo
ALGORITHM sentence_analysis
VAR
    ch         : CHARACTER
    length     : INTEGER := 0
    words      : INTEGER := 0
    vowels     : INTEGER := 0
BEGIN
    Read(ch)
    WHILE ch <> '.' DO
        length := length + 1
        IF ch IN ['a','e','i','o','u','A','E','I','O','U'] THEN
            vowels := vowels + 1
        END IF
        IF ch = ' ' THEN
            words := words + 1
        END IF
        Read(ch)
    END WHILE
    length := length + 1
    words  := words + 1
    Write(length)
    Write(words)
    Write(vowels)
END
```

---

## How It Works

### Initialization
Three integer counters are declared and initialized to zero before the loop begins:

| Variable | Type      | Initial Value | Purpose                        |
|----------|-----------|---------------|--------------------------------|
| `ch`     | CHARACTER | —             | Holds the current character    |
| `length` | INTEGER   | 0             | Counts total characters        |
| `words`  | INTEGER   | 0             | Counts words via spaces        |
| `vowels` | INTEGER   | 0             | Counts vowel characters        |

### Loop Logic
The algorithm reads one character at a time and loops as long as the current character is not a period (`'.'`). On each iteration:

1. `length` is incremented by 1 for every character.
2. If the character is a vowel, `vowels` is incremented by 1.
3. If the character is a space `' '`, `words` is incremented by 1 (marking a word boundary).
4. The next character is read.

### Post-Loop Adjustments
After the loop exits (when `'.'` is encountered):

- `length` is incremented once more to count the period itself.
- `words` is incremented once more to count the final word, which ends with a period and therefore has no trailing space.

### Output
The algorithm writes the three final counter values: `length`, `words`, and `vowels`.

---

## Worked Example

**Input sentence:** `Hello there.`

| Step | ch    | length | vowels | words | Note                    |
|------|-------|--------|--------|-------|-------------------------|
| 1    | `H`   | 1      | 0      | 0     | consonant               |
| 2    | `e`   | 2      | 1      | 0     | vowel                   |
| 3    | `l`   | 3      | 1      | 0     | consonant               |
| 4    | `l`   | 4      | 1      | 0     | consonant               |
| 5    | `o`   | 5      | 2      | 0     | vowel                   |
| 6    | ` `   | 6      | 2      | 1     | space → word boundary   |
| 7    | `t`   | 7      | 2      | 1     | consonant               |
| 8    | `h`   | 8      | 2      | 1     | consonant               |
| 9    | `e`   | 9      | 3      | 1     | vowel                   |
| 10   | `r`   | 10     | 3      | 1     | consonant               |
| 11   | `e`   | 11     | 4      | 1     | vowel                   |
| 12   | `.`   | —      | —      | —     | sentinel → exit loop    |
|      |       | **12** | **4**  | **2** | post-loop adjustments   |

**Output:**
```
length = 12
words  = 2
vowels = 4
```

---

## Key Concepts Illustrated

| Concept                  | Where it appears                                      |
|--------------------------|-------------------------------------------------------|
| Sentinel-controlled loop | `WHILE ch <> '.' DO` — loop stops at a special value |
| Accumulator pattern      | `length := length + 1` repeated on every iteration   |
| Conditional counting     | Vowel and space checks inside the loop body           |
| Post-loop correction     | Final `+1` adjustments for period and last word       |
| Character input          | `Read(ch)` called once before and once inside loop    |

---

## Assumptions & Constraints

- The sentence **must end with a period** (`.`). Without it, the loop will not terminate.
- Words are separated by **exactly one space**. Multiple consecutive spaces will over-count words.
- The algorithm is **case-insensitive** for vowel detection — both `'e'` and `'E'` are counted.
- The period is **included** in the character count but does **not** count as a vowel or trigger a word increment.
- The input sentence must contain **at least one word** (empty input before `.` will produce `words = 1` due to the post-loop correction).

---

## Pseudocode Notation Reference

This algorithm uses Pascal-style structured pseudocode. Key notation conventions:

| Symbol / Keyword      | Meaning                              |
|-----------------------|--------------------------------------|
| `:=`                  | Assignment                           |
| `<>`                  | Not equal to                         |
| `IN [...]`            | Membership test (value in a set)     |
| `WHILE ... DO`        | Pre-condition loop                   |
| `END WHILE`           | Close the while block                |
| `IF ... THEN`         | Conditional check                    |
| `END IF`              | Close the if block                   |
| `Read(x)`             | Read one value from input into `x`   |
| `Write(x)`            | Output the value of `x`              |
| `BEGIN ... END`       | Main algorithm body                  |

---

## Related Algorithms

- `three_nb_add` — reads three integers and outputs their sum.
- `quadratic_roots` — computes roots of a quadratic equation using the discriminant.
- `largest_of_three` — finds the largest value among three integers.
- `sum_loop` — repeatedly reads two numbers until their sum exceeds 20.
