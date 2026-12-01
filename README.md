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
