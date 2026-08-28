# Tetris in C++

A fully functional Tetris clone built in C++ using the Raylib 
graphics library. Every mechanic works exactly like classic Tetris.

## What it does
All 7 standard Tetris pieces spawn randomly and fall down the grid. 
Pieces rotate, move left and right, and lock in place when they land. 
Complete rows clear automatically and the score updates accordingly. 
When the stack reaches the top, game over. Press any key to restart.

## Features
- All 7 Tetris blocks with full rotation support
- Score system — 100 points for 1 row, 300 for 2, 500 for 3
- Next block preview
- Game over and restart
- Smooth 60 FPS gameplay

## Tech Stack
- C++
- Raylib for graphics and input
- OOP — classes, inheritance, encapsulation throughout

## Project Structure
- Grid — manages the 20x10 game board
- Block — base class for all pieces with movement and rotation
- Blocks — all 7 piece types inheriting from Block
- Game — main game loop, input handling and scoring
- Position — row and column coordinate system

## Course
Object Oriented Programming, 2nd Semester, FAST-NUCES
