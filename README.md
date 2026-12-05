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

## --- Day 4: Perilous Pier ---
```lean
import Std

def valid (cs : Array Char) (k : Nat) : Bool := Id.run do
  let mut seen := Array.replicate k '?'
  for i in [:cs.size] do
    let c := cs[i]!
    let j := i % k
    if c != '?' then
      if seen[j]! != '?' && seen[j]! != c then
        return false
      seen := seen.set! j c
  return true

def solve (s : String) : Nat := Id.run do
  let cs := s.toList.toArray
  for k in [1:cs.size + 1] do
    if valid cs k then return k
  return cs.size

def part1 (input : String) : Nat :=
  (input.splitOn "\n")
    |>.map solve
    |>.foldl (· + ·) 0

def part2 (input : String) : Nat :=
  solve (String.join ((input.splitOn "\n")))

def main (args : List String) : IO Unit := do
  let path := args.headD "input.txt"
  let input <- IO.FS.readFile path

  IO.println s!"Part 1, {part1 input}!"
  IO.println s!"Part 2, {part2 input}!"
```

## --- Day 5: Rhythmic Factory ---
```lean
import Std.Data.HashSet

def toOctal (n : Nat) : String :=
  if n < 8 then toString n
  else toOctal (n / 8) ++ toString (n % 8)

def applyNum : Nat → Nat → Nat
  -- [*9]
  | s, 0 => s * 9
  -- [0->3]
  | s, 1 => (toString s).replace "0" "3" |>.toNat!
  -- [/3]
  | s, 2 => s/3
  -- [*5]
  | s, 3 => s*5
  -- [5]
  | s, 4 => s*10+5
  -- [oct]
  | s, 5 => (toOctal s) |>.toNat!
  -- [1->9]
  | s, 6 => (toString s).replace "1" "9" |>.toNat!
  -- [9]
  | s, 7 => s*10+9
  -- [bksp]
  | s, 8 => s/10
  | _, _ => panic! s!"unexpected value"

def anyOne : Nat := Id.run do
  let mut s : Std.HashSet Nat := ∅
  s := s.insert 0

  for r1 in [0:9] do
    let v1 := applyNum 0 r1
    s := s.insert v1

    for r2 in [0:9] do
      let v2 := applyNum v1 r2
      s := s.insert v2

      for r3 in [0:9] do
        let v3 := applyNum v2 r3
        s := s.insert v3

  return s.toList.sum

def applySafe (n b : Nat) : Nat :=
  let p := applyNum n b
  if p > 9999 then n else p

partial def treeWalk (s : Std.HashSet Nat) (c : Nat) : Std.HashSet Nat := Id.run do
  let mut s1 := s

  if (s.contains c) then
    return s
  else
    s1 := s1.insert c
    for r1 in [0:9] do
      let c1 := applySafe c r1
      s1 := s1.union (treeWalk s1 c1)
  return s1

def main : IO Unit := do
    let part1 := anyOne
    let s : Std.HashSet Nat := ∅
    let part2 := treeWalk s 0
    IO.println s!"Part 1, {part1}"
    IO.println s!"Part 2, {part2.toList.sum}"
```
