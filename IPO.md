# IPO Chart: Professor Assistant

A command-line tool that builds random exams from a question bank file.

## Overall program

| Input | Process | Output |
|-------|---------|--------|
| Professor's name | Greet the professor | Greeting message |
| "Create an exam?" answer (yes/no) | Trim and lowercase the answer; loop while it equals "yes" | Menu repeats or program ends |
| Path to question bank file | Check with `os.path.isfile`; re-prompt until the file exists | A valid file path |
| Question bank contents (question line, answer line, repeated) | `read_bank()` reads the file and pairs lines into (question, answer) tuples | List of (question, answer) pairs |
| Number of questions wanted | Validate with `isdecimal` and a range test (1 to bank size) | A valid question count |
| Name for the exam file | Use as the save name | Exam file name |
| Pairs, count, exam file name | `create_exam()` picks pairs with `random.randint` and removes each with `pop` so none repeats | Exam file saved with the chosen questions and answers |

## Function: read_bank(path)

| Input | Process | Output |
|-------|---------|--------|
| `path` (file path) | `lines = file.read().splitlines()`, then `zip(lines[0::2], lines[1::2])` (even lines = questions, odd lines = answers) | List of (question, answer) tuples |

## Function: create_exam(pairs, number, exam_name)

| Input | Process | Output |
|-------|---------|--------|
| `pairs` (question bank list) | Repeat `number` times: pick a random index with `random.randint(0, len(pairs)-1)` and `pop` that pair | Exam file `exam_name` containing each chosen question and its answer |
| `number` (how many questions) | Write each pair as `question`, newline, `answer`, newline | No duplicate questions in one exam |
| `exam_name` (file to save) | | |
