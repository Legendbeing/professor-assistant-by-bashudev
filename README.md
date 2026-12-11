# Professor Assistant

A command-line Python tool that builds random exams from a question bank.

## Files

- `professor_assistant.py` - the program
- `question_bank.txt` - question bank (one line question, next line answer, repeated)
- `m.txt` - small 4-question bank for testing
- `IPO.md` - Input-Process-Output chart
- `README.md` - this file

## How to run

```
python professor_assistant.py
```

1. Enter the professor's name.
2. Answer `yes` to create an exam.
3. Enter the path to a question bank file (e.g. `question_bank.txt`).
4. Enter how many questions you want (1 up to the bank size).
5. Enter a name for the exam file. The exam is saved there.

The program repeats until you answer anything other than `yes`.

## Question bank format

```
Who is the father of Computer science?
Charles Babbage
```

## How it works

- `read_bank(path)` reads the file and pairs question and answer lines.
- `create_exam(pairs, number, exam_name)` picks random pairs with `random.randint`, removing each with `pop` so no question repeats.

See `IPO.md` for the full Input-Process-Output breakdown.
