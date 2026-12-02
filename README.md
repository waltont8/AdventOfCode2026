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
