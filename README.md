# Exercise Strength Tracker
A program that stores exercises and individual sessions, 
and can return an improvement percentage
## The Problem
Create a program where users can quickly input 
entries of exercises and compare them to past entries
to receive an improvement score/percentage
## How it Works
A program that receives input of weights, reps, and sets
for an exercise and compares it to past entries to
calcualate an improvement score/percentage.<br>

The program begins with a starting menu which displays 5 different options:
Add New Exercise, Add Entry, View Exercise, Calculate Improvement Percentage,
and Exit. These are the different functions of the program.<br>

Every Entry is stored in one csv file, which is saved after each Entry and
loaded when the program is ran. This allows for Entries to be stored over time.<br>

The program calculates training volume using:

Volume = Sets × Reps × Weight

It then compares the volume of two workout entries to calculate the percentage change:

Percentage Change = ((New Volume - Old Volume) / Old Volume) × 100
## Stack
Java ArrayLists, Java IO, Java Scanner, BufferedReader and PrintWriter
## Diagram
![Diagram](Screenshot%202026-11-29%20203136.png)
## Instructions
gonna put more here.
## Roadmap

✓ Set up the Java project and create the initial file structure.

✓ Create the Exercise class to represent individual exercises.

✓ Create the Entry class to store workout information.

✓ Implement user input for creating exercises and adding workout entries.

✓ Use ArrayList to manage exercises and their workout histories.

✓ Implement CSV saving and loading so workout data persists after closing the program.

✓ Implement the ability to view workout history for a selected exercise.

✓ Finish and test the improvement percentage calculation between two workout entries.

✓ Display a complete comparison showing workout dates, training volumes, and percentage change.

✓ Test the application with different inputs and edge cases.
## Video Demo
link to video
