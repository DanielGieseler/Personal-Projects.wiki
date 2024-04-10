This is a Lo-Fi sample from a potentially infinite stream of songs that was being generated computationally and broadcast to a YouTube radio in 2020.

<p align="center">
<a href="http://www.youtube.com/watch?feature=player_embedded&v=zm8tT_10Pvg" target="_blank"><img src="http://img.youtube.com/vi/zm8tT_10Pvg/0.jpg" alt="IMAGE ALT TEXT HERE" width="480" height="360" border="10" /></a>
</p>


At that time, generative music through machine learning was still producing ghastly songs. In contrast, this project was an attempt to see how far one can get in generative music through a rule-based approach. Which has proven to be another intricate way to produce ghastly songs. Yet, from time to time, some songs are surprisingly pleasant.

The central idea is to define the space of all possible songs, and inside it, try to find the much smaller space of pleasant songs, as judged by humans. To build such space, we need to define how songs vary.

At the physical level, songs are combinations of sound sources. These sounds can vary in frequency, shape, and intensity, which leads to an enormous space of songs. A space that experimental musicians regularly explore, but that would be unfeasible for a rule-based approach. Instead, we take comfort in the simplifications afforded by Music Theory and “good practices”. To get a glimpse of what this means, check the three snippets.

Frequencies are truncated into notes at ordered intervals, as in the list:
```python
CHROMATIC = ['C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#', 'A', 'A#', 'B']
```
The nine scales and their intervals:
```python
SCALE_INTERVALS = {
    # Diatonic Modes: 5 tones and 2 semitones, distance between semitones greater than 2 tones
    'major':      [2,2,1,2,2,2,1], # I (or ionian)
    'dorian':     [2,1,2,2,2,1,2], # II
    'phrygian':   [1,2,2,2,1,2,2], # III
    'lydian':     [2,2,2,1,2,2,1], # IV
    'mixolydian': [2,2,1,2,2,1,2], # V
    'minor':      [2,1,2,2,1,2,2], # VI (or aeolian)
    'locrian':    [1,2,2,1,2,2,2], # VII
    # Other heptatonics:
    'melodic':    [2,1,2,2,2,2,1],
    'harmonic':   [2,1,2,2,1,3,1]
}
```
Then, for each note, in each scale, a chord can be generated. And also their triad variation:
```python
BASE_CHORD_INTERVAL = [0, 4, 7]
TRIAD_INTERVALS = {
    '':  [0,0,0],
    'm': [0,-1,0],
    '+': [0,0,1],
    'o': [0,-1,-1]
}
```
This forms the basis for the next step: building any Harmony and Melody, which is about combinations in time. It also requires introducing rules of a heuristic nature. For instance, when generating a sequence of notes to form a Melody, there is a tendency for smoothness in popular songs. We can imagine ladders of notes going up and down, in various combinations, with rare discontinuities. This observation is not absolutely true, but it noticeably places the generation closer to the desired and smaller space of pleasant songs. Many other heuristics were used and they can be found in the available code.

Regarding the different shapes (or timbres) of sound, we set a collection of 12 instruments (from pianos to violins) for the Harmony and Melody, and a variation of drums for the Rhythm. We also sporadically introduce natural sounds like waves breaking, raining pouring and fire cracking. And also cut from a live radio of literature for background human conversations. These are common features of the Lo-Fi genre.
