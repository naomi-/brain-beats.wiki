Welcome to the csf-2016 wiki!

# The Project

## Our ideas for the project (and which people are wanting to work on what):
* genetic algorithm that makes music (Ben, Matt, Stanley, Naomi, Charlie)
* game (Topher, Davidson, Kai)
* other/undecided/both (Chris, Wyatt) 
* website at the end, to show off =) (Kai, Naomi, Topher)

## Genetic Algorithm that makes music
**We've divided the work up into 4 different sections:**
* the genetic algorithm
* converting bit strings from the genetic algorithm into music (using midi)
* getting info from the muse device and converting it into a fitness value for the genetic algorithm
* the user interface for the whole thing (if we have time?) (we could have something that prints out the data (song, fitness value)) and maybe something to visualize it? (or something that would allow for adjustments (to the goals/fitness values, key, parameters for genetic algorithms)

**Important:**
* population size = 32
* individual = 389 bits (16 sixteenth notes * 6 bits per note * 4 measures) + 5 (header to set the scale)

**What happens:**
* randomly generates a first generation
* listen to the generation, record data from headset 
* parses data into 32 separate things for each of the individual songs
* gets a fitness value for each of the individual songs 
* send the fitness values to the genetic algorithm
* genetic algorithm uses fitness values to create a new generation (higher fitness gives higher chance of being selected)
* do it again and again and again
* We will do this process once for beta waves (associated with focus) and once for delta waves (associated with sleep and meditation), and compare the results.


**Further notes on what we're doing:**
* how to select fitness (measure brain waves (muse), convert to a fitness value)
* genetic algorithm outputs binary strings (fixed size)
* an interface that translates from our representation of a note and a length to midi format
* midi(note, length) can be used to do different instruments
* sixteenth notes and then can have either note, rest, or sustain (16 * 4 measures) (64)
* one scale (pick a scale)
* new note, rest, sustain (first two bits) note info is following four bits, rest and sustain just ignore it
* (old idea) // 22 notes + rest, multiple sustains (2^5=32, 22 notes, 9 sustains, 1 rest)

## Other stuff we talked about in class:
* game of life
* neural networks
* robowar
* testing
* [http://opencog.org/](http://opencog.org/)
* making an instrument, Arduino, Photon
* Google cardboard, android games
* theremins

