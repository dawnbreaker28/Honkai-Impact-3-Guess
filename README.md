# Honkai Impact 3 Guess

A fan-made Python simulation of the Seaside Heated Brawl guessing event in Honkai Impact 3rd. It estimates matchup outcomes by running 10,000 randomized battles and reporting each character's win count.

## Run a matchup

Run the script from the repository root with Python 3. It uses the standard library only.

```bash
python3 "Honkai Impact3.py"
```

The default matchup is Sakura versus Aponia. To try Kevin versus Elysia, change the call under `if __name__ == "__main__":` to `game(1, 2)` in the [simulation script](Honkai%20Impact3.py). Results vary across runs.

## Character IDs

| ID | Character | ID | Character |
| --- | --- | --- | --- |
| 1 | Kevin | 8 | Sakura |
| 2 | Elysia | 9 | Kosmo |
| 3 | Aponia | 10 | Mobius |
| 4 | Eden | 11 | Griseo |
| 5 | Vill-V | 12 | Hua |
| 6 | Jiege | 13 | Pardofelis |

Su is listed as ID 7 in the script and has no battle implementation. Character stats and round logic live in [`Heroes.py`](Heroes.py).
