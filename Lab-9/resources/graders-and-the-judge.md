# Graders, and how far to trust a judge

**Helps with:** Lab 9, checkpoint 2, steps 5 and 6. Optional.

## The idea

A grader looks at one output and says pass or fail. There are three kinds, and these are the standard names.

- **Code-based.** A program compares the output with a known fact. Free, instant, and the same every time. Your eval set file calls this kind `code`.
- **Model-based.** A second model reads the output against a rubric you wrote. People also say LLM judge. Your file calls this kind `judge`.
- **Human.** A person reads a sample. Slow, and still the standard the other two are measured against.

The rule of thumb: anything with a right answer goes to code. Use a judge only for what code cannot see, such as tone or whether a claim is supported. Use a human to check the judge.

## Why it matters

Two published findings.

Researchers at Berkeley studied how people build evaluations (Shankar and others, "Who Validates the Validators?", 2024). They found what they named criteria drift: people need criteria in order to grade outputs, but it is grading outputs that teaches them what their criteria are. You cannot write a good rubric from your desk.

A second paper (Panickssery, Bowman and Feng, "LLM Evaluators Recognize and Favor Their Own Generations", 2024) found that models asked to grade text scored their own outputs higher than other text that human readers judged to be of equal quality. A judge built on the same model as your feature is marking its own homework.

Together: a judge is useful and cheap, and it is exactly as honest as the rubric you gave it and the checking you did.

## Worked example

You did a version of this in the Week 9 recording, with five replies to an airline customer. Here is the full procedure for your own feature.

1. **Two people, ten outputs, no talking.** Each marks pass or fail.
2. **Count agreements.** Say you agree on 7 of 10. Look at the three you disagreed on. One of you thought a correct but cold reply should pass. Now you have found a rule you had not written.
3. **Write the conditions.** Not "is it good?" but things you can point at:

```
PASS only if all are true:
- it answers the question that was asked
- every claim appears in the facts provided
- if the facts do not cover it, it says so
Otherwise FAIL, and quote the sentence that broke the rule.
```

4. **Grade the ten again** with the conditions. You should now agree on 8 or more. If not, a condition is still vague.
5. **Give the judge the same conditions and the same ten outputs.** Compare its verdicts with yours. Eight or more matching: use it on the rest. Fewer: the rubric is unclear to the model too. Fix the rubric, not the product.
6. **Make it quote.** A judge that must quote the offending sentence can be checked by a person in five seconds.

## Common mistakes

- **Three judged checks and no code check.** Look again at your output. Is there a date, a number, a name, an id? That part has a right answer.
- **A rubric with an adjective in it.** "Polite and helpful" passes everything a modern model writes.
- **A column that is all green.** A grader that never fails is not grading. Read ten of what it passed.
- **Asking the judge about facts it cannot know.** It has no access to your calendar unless you gave it the calendar.
- **Writing the rubric before reading any output.** See criteria drift, above.

## Check yourself

1. Which of your checks could a program decide? What fact would it compare against?
2. On how many of ten outputs did you and your teammate agree before you wrote conditions, and after?
3. If your judge passed every output, what would you do next, and how long would it take?
