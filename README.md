# 3E Metronome

A metronome for better practice. I spend a lot of time practicing, and over the years I found myself missing a metronome that really supports the way I work.

Coded in Mozaic by Bram Bos. The metronome itself does not generate sound. It sends MIDI notes to an external instrument or drum sound.

---

# Features

### Timer

The timer can stop the metronome after a defined interval.  

This helps divide practice into focused intervals — for example practicing scales, chord changes, or difficult passages for two minutes at a time. It creates a natural alternation between concentration and short breaks. Each cycle can focus on a small improvement or a different aspect of the material.
Often I use the metronome purely as a timer and turn off both beat and bar clicks.

Practicing in time blocks has proven extremely effective for me.

### Tempo Sprints

The metronome can increase the tempo automatically over time. You define a starting tempo and the size of the tempo steps.

For example: every minute or every 4 bars

### Tempo Steps

Tempo changes follow the stepped scaling of traditional mechanical metronomes, using increments of 2, 4, or 8 BPM.
I find this more intuitive than continuous tempo changes because each tempo develops its own physical feel and identity.
It also provides a clear structure when increasing or decreasing speed during practice.
When using the host tempo, there is no stepped scaling.

### Tap Tempo

Tap the desired tempo directly.

### Adjustable Click Sounds

Separate MIDI notes can be assigned for:

- beats
- bar accents
- timer end signals

This allows the metronome to drive anything from simple clicks to hi-hats, percussion sounds, or pitched notes.

### Time-Based or Beat-Based Timing

The timer can operate in:

- seconds/minutes
- beats/bars

Both approaches are useful depending on the practice situation.

### Clear Read-Outs

You can always see the current tempo and the time left for a cycle.


# Parameters

## Pads

- **Run** — Starts or stops the metronome
- **Tap Tempo** — Sets the tempo by tapping
- **Tempo−** — Decreases the tempo by one step
- **Tempo+** — Increases the tempo by one step

## Knobs

(from top left to bottom right)

- **Tempo**: 30–240 BPM in stepped scaling. For continuous setting press the Shift button while cranking the knob.
- **Timer Modes**
	- **Infinite** — Runs continuously until stopped
	- **One Time** — Stops after one timer cycle
	- **Accel 1–4** — Increases the tempo by 1–4 steps after each timer cycle
- **Timer Duration**: Length of the timer cycle
- **Counting Mode**: if the Timer Duration is displayed in seconds/minutes or beats/bar
- **BPB** (Beats per Bar): Defines after how many beats the bar accent is played. This is inactive when the metronome is synchronized to the host tempo, since BPB is set in the clock options of the host.
- **Beat / Bar / Stop**: MIDI notes used for the three click signals. When the **Shift** is pressed while cranking the knob the notes will be audible and are displayed in a finer resolution.
- **Chan**: MIDI channel used for transmitting the click notes
- **Sync**:
	- **Internal** — Uses the metronome’s internal tempo
	- **Host** — Synchronizes automatically to the host tempo. In Host mode, tempo sprints temporarily change the host tempo and restore the original tempo afterward.

## XY Pad

- **Y Axis**: Controls click volume via MIDI velocity.
- **X Axis**: Controls the accent strength of bar clicks relative to normal beats.


# Setup in AUM

#### Click Sounds

To produce sound, the metronome must be connected to an instrument — preferably one that generates short percussive sounds, such as a drum machine.

The transmitted MIDI notes and channel can be configured directly in the metronome.

#### Host Sync

To allow the metronome to control the host tempo, create the following mappings in:

**AUM → MIDI CTRL → Transport**

- **CC 103** (Channel 16) — Tap Tempo
- **CC 127** (Channel 16) — Tempo Changes

Also make sure the Mozaic instance is routed to the target **MIDI Control** destination in AUM.
