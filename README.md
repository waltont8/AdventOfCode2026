# AdventOfCode2026
Advent of Code solutions for 2026

I'm going to do this year's puzzles in Lean4. Because it's been in the news a lot.

## --- Day 1: Dusty Shed ---
```lean4
def solve (input : String) : Nat :=
  let g := input.splitOn "\n"
    |>.map String.toNat!
    |>.mergeSort (. > .)
    |>.splitBy (· == ·)
    |>.map (fun x => (x.length, x.head!))
    |>.mergeSort (le := fun a b => a.1 ≥ b.1)
    |>.take 3
    |>.map Prod.snd
    |>.prod
  g

def main (args : List String) : IO Unit := do
  let path := args.headD "input.txt"
  let input <- IO.FS.readFile path
  IO.println s!"Part 1, {solve input}!"
```

## --- Day 2: Fulminating Farmland ---
```lean4
def charToState (c : Char) : Nat :=
  match c with
  | 'r' => 0
  | 'o' => 1
  | 'y' => 2
  | 'g' => 3
  | 'b' => 4
  | 'v' => 5
  | _   => 5

def parseStates (s : String) : List Nat :=
  s.toList.map charToState

def transitionCost (current target : Nat) : Nat :=
  ((target + 5 - current) % 6 + 1)

def solve : List Nat → Nat → Nat
  | [], _ => 0
  | (h :: xs), c => (transitionCost c h) + solve xs h

def main (args : List String) : IO Unit := do
  let path := args.headD "input.txt"
  let input <- IO.FS.readFile path
  let states := parseStates input
  let states2 := states.mergeSort (le := fun a b => transitionCost 0 a > transitionCost 0 b)
  IO.println s!"Part 1, {solve states2 0}!"
```

## --- Day 3: Foggy Forest ---
Just felt like a C++ day.
```c++
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define COLS 141
#define ROWS 141

char map[ROWS][COLS];

void init()
{
    char *input_line = NULL;
    size_t lim = 0;

    int line_count = 0;

    while (getline(&input_line, &lim, stdin) > 5)
    {
        strncpy(map[line_count], input_line, COLS);
        ++line_count;
    }
}

bool isHash(int x, int y) {
    if ( (x >=0 && x < COLS)
       &&(y >=0 && y < ROWS)
       &&(map[y][x] == '#') )
        return true;
    return false;
}

int isSquare(int xo, int yo) {
    int ret = 0;
    for (int x=xo+1;x<COLS;x++) {
        if (isHash(x, yo)) {
            int dist = x-xo;
            if (yo+dist<ROWS) {
                if (isHash(x,yo+dist) && isHash(xo,yo+dist)) ret++;
            }
        }
    }

    return ret;
}

int isRotatedSquare(int xo, int yo) {
    int ret = 0;

    for (int x=xo-1;x>=0;x--) {
        for (int y=yo+1;y<ROWS;y++) {
            if (isHash(x,y)) { // Got top left
                int xDist = xo-x;
                int yDist = yo-y;
                if( isHash(x-yDist, y+xDist)
                 && isHash(x - yDist + xDist, y + xDist + yDist) ) {
                    ret++;
                }
            }
        }
    }

    return ret;
}

int main(void)
{
    init();

    int squares = 0;
    int rotatedSquares = 0;
    for (int x=0;x<COLS;x++) {
        for (int y=0;y<ROWS;y++) {
            if (map[y][x] == '#') {
                rotatedSquares += isRotatedSquare(x,y);
                squares += isSquare(x,y);
            }
        }
    }

    printf("%d\n", squares);
    printf("%d\n", rotatedSquares);
    printf("%d\n", squares+rotatedSquares);
}
```
