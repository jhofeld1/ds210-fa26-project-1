# Project 1: Guessing Game

**Author:** Jonah Hofeld



### Getting started

Run the simplest version of this game, then follow the instructions on the screen.

```bash
cargo run --bin game -- --strategy random
```

You choose a number and write it down. The computer asks you questions until it guesses
it. The interesting part is how many questions it needs.

Try a few configurations:

```bash
cargo run --bin game -- --strategy bad --min 2 --max 6
cargo run --bin game -- --help
```

These five will fail with `not yet implemented`, because writing them is your job:

```bash
cargo run --bin game -- --strategy linear
cargo run --bin game -- --strategy binary
cargo run --bin game -- --strategy jump
cargo run --bin game -- --strategy lucky
cargo run --bin game -- --strategy clever
```

### The files

```
src/
  game.rs           play a game yourself against the computer
  plot.rs           run every strategy, draw the plot, print the table
  secret_keeper.rs  the other side of the game: who knows the number, and answers
  strategies.rs     every guessing strategy. Five of them are yours, plus two helpers
  measure.rs        run many games and report what happened. This one is yours
  dungeon.rs        your answers from checkpoint 1
  tests.rs          every test in the project
  version.rs        which release of the stencil you have. Ignore it
dungeon_transcript.txt   your bashcrawl session goes in here
```

Most of what you have to write is marked `todo!` and will not compile past it. The handout
says which ones belong to which checkpoint.

**Change only what the handout asks for**: the functions marked `todo!`, the `STRIDE`
constant, the answers in `dungeon.rs`, your session in `dungeon_transcript.txt`, and the
writeup at the bottom of this file. Leave everything else alone.

### About the warnings

A fresh clone builds with a lot of warnings, all of them some version of "you declared this and never used it." That is expected, since you haven't written the code yet.

### Running your tests

All the tests live in `src/tests.rs`, grouped by checkpoint. Run one group:

```bash
cargo test --bin game cp1     # your bashcrawl answers
cargo test --bin game cp2     # do your strategies work, and work as asked?
cargo test --bin game cp3     # everything else
cargo test --bin game         # all of them
```

The filter is a substring of the test's name, so `cargo test --bin game cp2::binary` and
`cargo test --bin game shifted` both work too.

You do not write any of these. A fresh clone fails every one of them, and they go green as
you fill in the `todo!`s.

### The benchmark

```bash
cargo run --bin plot
```

This writes `plot.png` in the project folder and prints the summary table underneath it.
You need both for the writeup.

## Your writeup

Answer the questions from the project handout here, under the headings below. Leave the
headings where they are, and leave everything above this line alone: it is the guide to the
repo and the graders read it too.

Two to three sentences per question unless the handout says otherwise.

### 1. Which strategy is best
According to plot.png, which includes linear, random, binary, lucky, and jump, binary is the best because the curve stays the lowest among the strategies plotted which means it uses the fewest questions on average. My "is_better_than" rule says that the strategy with the lower mean is better, and for equal means, it compares worst-case question count, with the lower worst-case being better. This rule of means agrees with the plot for strategies shown there, while the table shows clever doing the best with an overall mean of 5.73.

### 2. Linear, as a function of n
If max = 110, linear takes 110 questions in the worst case. If max = 120, it takes 120 questions. Therefore in general, the worst-case is f(n) = n. 

### 3. Binary, as a function of n
These steps happen at powers of 2: 1,2, 4, 8, 16, 32, 64. The next and eighth step should happen at 128. From this we can deduce that the binary's cost function is f(n) = ceiling(log2(n)) where log2 is log base 2.

### 4. Jump: its shape, and the stride you picked
From the plot we can see that the jump search has a staircase-like shape between linear and binary. This happens because it jumps by a fixed amount and then uses linear search within the final interval. I used STRIDE = 10. Changing the stride changes both how often it has to jump, and how long the linear search is after the jumps.

### 5. Lucky vs binary
Lucky's extra question is the equality question. If the answer is no to this question, it only elimantes one number while a no to binary's greater-than question eliminates about half of the remaining possibilities. Because the equality question generally gives much less information, luck's mean ends up higher. 
### 6. The best column
The reason why linear, lucky, and random can finish in one question is because their first question can directly guess the secret. Binary and jump cannot because their first question only asks whether the secret is greater than some value, which narrows the possibilities, but does not identify an exact number.

### 7. Would `ask_if_even` beat binary
The question "ask_if_even" would split the remaining possibilities into even and odd numbers, which is roughly a 50/50 split. Binary already asks questions that split the search space into about half, so "ask_if_even" would not consistently provide an advantage over the binary search. 

### 8. Why `clever` is not on the plot
Clever is excluded from the plot because its performance relies on the dealer's history and not just on the max. If it were on the plot, it would tend to behave more like binary early on and later improve as more previously used numbers are ruled out. 

### 9. Something that failed at first, and how you adapted
Originally, I wrote my "is_better_than" function so that it compared mean question count first and then used best-case question count as a tiebreaker, and I answered question 1 using that logic. While working through the writeup (especially question 6), I realized that this choice did not make much logical sense because a strategy can have a very low best case just by getting lucky and asking a number-specific question. I then changed the tiebreaker to worst-case question count instead. 

### 10. The September 21 merge
When the changes conflicted from the merge, I kept the updated naming and structure from the new base repo, but kept the values I had already found from checkpoint one. For example, I used the new STRONGHOLD_OBJECT name with my "Goblet" value, and I checked tests,rs to confirm the correct name before running the tests to make sure the merge worked. 


### AI citation
The model I used was Open AI's ChatGPT. I used the model to: 

1. Help me navigate the merge from checkpoint 

2. Break down the directions into very simple instructions so that I could map out exactly what I needed to build before writing a line of code

3. Debugging my code when I faced issues, errors, and failed tests. 

