# Talebound Puzzle Solver — Guide

An unofficial fan guide for **Talebound Puzzle Solver**:
https://taleboundpuzzlesolver.com

## What it is

A free browser tool for the six Talebound puzzle types in
World of Warcraft: Midnight, patch 12.1.7. Enter your own board,
calculate a solution, then reveal one move at a time.

Talebound boards are randomised, so a fixed walkthrough rarely
matches the board you are looking at. This solver works from
the board you enter instead.

## The six solvers

### 1. Talebound Tetris (Tetrendreth)

For the red crate pieces in Darkhaven. Pick the 4 x 8 rectangle
or the cut-corner cross, then enter how many of each tetromino
you have. The solver searches for a complete tiling and reveals
one placement at a time. Pieces may rotate but are not reflected,
so an L piece and its opposite are counted separately. Check the
outline and total area first.

### 2. Leaky Pipes

For the metal pipe network in Greywake's Expedition. Copy every
straight segment, elbow, junction and empty square, then choose
the bottom water inlet and the top lamp column. The solver
searches for a connected wet route and shows the clockwise turns
on the board.

### 3. Mushroom Roots

For the pink caps in Greenthistle Wood. This is a neighbour-toggle
puzzle: choose the square, ring, H, figure-eight, oval or custom
shape, mark the caps that currently have roots, then set the
target and whether pressing a cap also changes that cap itself.
The solver calculates the press sequence. Follow the highlighted
coordinates in order and compare the roots after each press.

### 4. Crystal Alignment

For the crystal room in the Grove of the Night Court. Enter both
layers: the floating gems and the fixed floor targets. Supported
boards are 2 x 4 and 3 x 3. Match gem shapes as well as colours.
A move cycles a full row or column; it does not swap only two
gems. The solver returns a sequence and replays the changing
upper layer against the unchanged floor.

### 5. Flower Numberlink

For the flower pairs in Greenthistle Wood. Select a 6 x 6 or
11 x 11 grid and place the two endpoints for each colour.
Connections follow cell edges, never cross, and must leave no
empty squares in this model. The solver reveals a complete
connection at each step, with its flower colour and coordinates.

### 6. Mirror Beam

For the mirror room in Darkhaven. Copy the 9 x 9 layout, walls,
source and target before calculating, and set the outside passage
rule to match your room. The answer specifies the final mirror
orientations rather than a universal number of clicks: your
starting face determines how many turns are needed. Replay the
beam and compare the first reflection before moving on.

## How to use it

1. Open https://taleboundpuzzlesolver.com and pick the puzzle
   that matches your room.
2. Copy your board into the solver — tiles, caps, piece counts,
   endpoints or colours, depending on the puzzle.
3. Choose Calculate solution, then step through one move at a time
   and compare each move with the game before advancing. If a move
   looks wrong, stop at the first difference and re-check the board
   you entered.

## Notes

- Free to use, no account, no installation.
- Calculations run in your browser; your board is not uploaded.
- This is an independent, unofficial fan guide and tool. It is
  not affiliated with Blizzard, and it is not the official
  Talebound game. The game itself is in World of Warcraft:
  Midnight.
