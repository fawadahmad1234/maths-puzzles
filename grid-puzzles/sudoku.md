# Sudoku Puzzles

Sudoku is a logic puzzle with numbers. You don't need to do any arithmetic, only careful reasoning.

## Rules

Fill the grid so that every **row**, every **column** and every **box** contains each number exactly once.

- **4 × 4 grid:** use 1 to 4. The boxes are 2 × 2.
- **6 × 6 grid:** use 1 to 6. The boxes are 2 rows × 3 columns.
- **9 × 9 grid:** use 1 to 9. The boxes are 3 × 3.

In the grids below, a dot (.) is an empty square. Each puzzle has exactly one solution.

## Solving strategies

1. **Look for the only possible place.** Pick a number and a box. If that number can only go in one square of the box, write it in.
2. **Look for the only possible number.** Pick a square and list the numbers already in its row, column and box. If only one number is left, it must go there.
3. **Work where the grid is fullest.** Rows, columns and boxes with many numbers already filled are the easiest to finish.
4. **Never guess.** Every number can be found by logic.

## Puzzle 1: 4 × 4 (beginner)

```
. 2 | 4 .
1 . | . .
---------
4 . | 1 .
. . | 3 .
```

<details>
<summary>Show solution</summary>

```
3 2 | 4 1
1 4 | 2 3
---------
4 3 | 1 2
2 1 | 3 4
```

</details>

## Puzzle 2: 4 × 4 (beginner)

```
3 . | . 1
. . | . .
---------
. . | . 3
. 3 | 2 .
```

<details>
<summary>Show solution</summary>

```
3 2 | 4 1
4 1 | 3 2
---------
2 4 | 1 3
1 3 | 2 4
```

</details>

## Puzzle 3: 6 × 6 (easy)

```
. 4 . | . 5 .
. . . | 2 . .
-------------
. 1 3 | 4 . .
. 5 . | . 3 1
-------------
5 . . | 1 6 .
. 2 6 | . . .
```

<details>
<summary>Show solution</summary>

```
2 4 1 | 3 5 6
3 6 5 | 2 1 4
-------------
6 1 3 | 4 2 5
4 5 2 | 6 3 1
-------------
5 3 4 | 1 6 2
1 2 6 | 5 4 3
```

</details>

## Puzzle 4: 9 × 9 (easy)

```
. 1 5 | . . 7 | 4 9 .
2 . . | 8 1 . | 6 . 3
. . . | 2 . 9 | 1 5 8
---------------------
9 8 . | . 3 . | 2 . .
. . . | . . 1 | 3 6 .
5 3 6 | . . 4 | 8 1 9
---------------------
. . . | . . 2 | . . 4
. . 2 | . . 8 | 5 . .
4 9 . | 1 . . | 7 . .
```

<details>
<summary>Show solution</summary>

```
8 1 5 | 3 6 7 | 4 9 2
2 4 9 | 8 1 5 | 6 7 3
3 6 7 | 2 4 9 | 1 5 8
---------------------
9 8 1 | 5 3 6 | 2 4 7
7 2 4 | 9 8 1 | 3 6 5
5 3 6 | 7 2 4 | 8 1 9
---------------------
1 5 3 | 6 7 2 | 9 8 4
6 7 2 | 4 9 8 | 5 3 1
4 9 8 | 1 5 3 | 7 2 6
```

</details>

## Puzzle 5: 9 × 9 (medium)

```
. . 7 | 2 . 9 | 3 . .
4 . . | 1 . . | 2 9 .
6 2 . | . 4 5 | . 7 .
---------------------
2 9 4 | . 3 . | . 6 .
. . . | . 2 . | 5 . .
. 5 . | . . 6 | . . .
---------------------
7 6 2 | . . . | 8 . .
. . 1 | . . . | 4 . 9
. . . | . . . | . 2 .
```

<details>
<summary>Show solution</summary>

```
8 1 7 | 2 6 9 | 3 5 4
4 3 5 | 1 8 7 | 2 9 6
6 2 9 | 3 4 5 | 1 7 8
---------------------
2 9 4 | 5 3 8 | 7 6 1
1 7 6 | 9 2 4 | 5 8 3
3 5 8 | 7 1 6 | 9 4 2
---------------------
7 6 2 | 4 9 3 | 8 1 5
5 8 1 | 6 7 2 | 4 3 9
9 4 3 | 8 5 1 | 6 2 7
```

</details>

For more mathematics lessons and practice, visit [MathsFamily](https://mathsfamily.com/).
