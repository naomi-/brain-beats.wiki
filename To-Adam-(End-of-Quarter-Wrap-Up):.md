**1) TEAM MEMBERS ALONG WITH THE CONTRIBUTION OF EACH TEAM MEMBER AND THE AMOUNT OF TIME SPENT BY EACH MEMBER.**

* Matt Campbell - Genetic algorithm code.  Bulk of CSV parsing code
* Stanley - All code for interacting with the Muse.  Code to tie together muse logs with genetic algorithm and music playback
* Naomi - bulk of binary to MIDI conversion code.  Set up the wiki and github
* Ben - MIDI playback, helped with format for converting binary data to musical information, modified binary->MIDI code to allow for different keys, minor help with CSV parsing
* Wyatt 
* Charlie - Developed the GUI using Swing and AWT before realizing that we didn't actually need any UI, learned about action/event listeners & file output in Java, contributed greatly to the Object Oriented Programming Concepts in Java wiki page, researched genetic algorithms and interfaces, absorbed new information and experiences, asked a lot of questions, took a lot of notes, and provided moral support to anyone needing it.

**2) WHAT WAS THE PROJECT?**

A genetic algorithm that makes music! 

How it works (basically):
* Randomly generates a first generation.
* Listen to the generation, record data from headset.
* Parses data into 32 separate things for each of the individual songs.
* Gets a fitness value for each of the individual songs.
* Send the fitness values to the genetic algorithm.
* Genetic algorithm uses fitness values to create a new generation (higher fitness gives higher chance of being selected).
* Do it again and again and again.
* We will do this process once for beta waves (associated with focus) and once for delta waves (associated with sleep and meditation), and compare the results.

**3) HOW FAR DID YOU GET ON THE PROJECT?**

Completed:
* Music playback
* Gathering brainwave information from the 'Muse' package
* Parsing generated information and generating fitness values from it
* Genetic algorithm / creating new generations based on given fitness values

Not completed:
* Running through several generations to observe how the music evolves
* Save/load generation information so you don't have to restart from random data each time you execute the program

**4) WHAT SHOULD I LOOK AT TO UNDERSTAND YOUR WORK AND/OR HOW DO I RUN YOUR PROGRAM?**

As of now the program as a whole will not function without the Muse headset and software package installed on your machine.  We'll have to do a demo in person to show it off.  Though the code base should be relatively easy to understand and follow.

**5) HOW WAS THE EXPERIENCE?**

This project gave us great insight into both creating a program that interacts with an especially unique hardware i/o and how it feels to work on a software-making team. We learned a lot from each other along with valuable social tools that we can use one day in our software engineering careers. We became very familiar (if we weren't already) with using GitHub to push and pull changes to our software along with using the wiki pages on GitHub to communicate and organize information. We also used IRC to communicate information about when we were working on certain files.