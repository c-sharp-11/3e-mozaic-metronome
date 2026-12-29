# 3E Metronome

A metronome for better practice. Over the years, I found myself missing a metronome that truly supports the way I practice. 3E Metronome is the result of that experience.

Coded in Mozaic by Bram Bos. The metronome itself does not generate sound. It sends MIDI notes to an external instrument or drum sound.

---

# Features

- **Cycles**
  The metronome can stop after a defined interval.  

  This helps divide practice into focused intervals. Practice for 2 minutes, then make a short break. 
  It creates a natural alternation between concentration and recreation. Each cycle can focus on a small improvement.
  
- **Tempo Sprints**
  The metronome can increase the tempo automatically over time. You define a starting tempo and the size of the tempo steps.
  For example: increase tempo every minute or every 16 bars.

- **Tempo Steps**
  Tempo changes follow the stepped scaling of traditional mechanical metronomes, using increments of 2, 4, or 8 BPM.
  This allow to dial in tempos between 20 and 999 with the mozaic knobs.
  I find stepped tempo changes more intuitive than continuous tempo changes because each tempo develops its own physical feel and identity.
  When using Host Sync, there is no stepped scaling.

- **Tap Tempo**
  Tap the desired tempo directly.

- **Adjustable Click Sounds**
  Separate MIDI notes can be assigned for:
	- beats
	- bar accents
	- cycles end signals

	This allows the metronome to drive anything from simple clicks to hi-hats, percussion sounds, or pitched notes.

- **Time-Domain or Beat-Domain**
  Cycles can operate in:
  - **Time domain**: minutes:seconds
  - **Meter domain**: bars

	Both approaches are useful depending on the practice situation.

- **Clear Read-Outs**
  You can always see the current tempo and the time, bars and beats left for a cycle. See *Cycle Label* and *Tempo Label*.

- **Internal Tempo or Host Tempo**  
  Switch seamlessly between the metronome’s internal tempo and the host tempo. 
  Host synchronization lets you use the cycle timer and tempo sprints with the **host’s built-in click sound** without routing MIDI notes to a separate instrument. 
  Alternatively, practice with **complex rhythmic patterns**, clips or entire arrangements.


# Functions and Parameters

## Pads

- **Run** — Starts or stops the metronome
- **Tap Tempo** — Sets the tempo by tapping
- **Tempo−** — Decreases the tempo by one step
- **Tempo+** — Increases the tempo by one step


## Knobs

- **Tempo:** 20–999 BPM
  Sets the tempo, using a stepped tempo scale.
  In Host Sync mode, the tempo is synchronized in both directions. See *Sync Parameter*.
  **Note:** In Host Sync mode, tempo changes made from the metronome are limited to 500 BPM due to AUM's MIDI Control range. The metronome can still follow host tempos up to 999 BPM.
  
- **Cycle Mode**: Infinite / One Time / Loop / Accelerate
	- **Inf** — Runs continuously until stopped.
	- **One** — Stops after one timer cycle.
	- **Loop** — Runs continuously until stopped, but a stop signal marks the end of each cycle.
	- **Acc 1–4** — Accelerates the tempo by 1–4 steps after each timer cycle.
	  
- **Cycle Length**  
    Sets the duration of a cycle in minutes or bars, depending on the selected _Domain_.
    
- **Domain**: ♩ / ⧖
  Specifies if the cycle length is handled and displayed as a **time** value in minutes:seconds (⧖) or a **meter** value in bars (♩).
  
- **BPB**: Beats per Bar
  Defines after how many beats the bar accent is played. This is inactive when the metronome is synchronized to the host tempo, since BPB is then set in the clock options of the host.
  
- **Click Sound Notes**: Beat / Bar / Stop
  These three knobs set the **note numbers** used for the click signals. When the **Shift Button** is pressed while cranking a knob the notes will be audible and are displayed in a finer resolution.
  
- **Channel**: 1-16
  MIDI channel used for transmitting the click notes.
  
- **Sync**: Internal / Host
	  - **Internal**
	    Uses the metronome’s internal tempo. The metronome operates independently of the host transport.
	- **Host**
	   Uses bidirectional tempo synchronization with the host. Tempo sprints temporarily increase the host tempo and restore the original tempo when the sprint ends.
	   In this mode, starting or stopping the metronome also starts or stops the host transport, unless the host transport was already running.
		
## XY Pad

- **Y Axis**: Controls click volume via MIDI velocity.
- **X Axis**: Controls the volume relation between normal and bar clicks. In center position both have equal volume.

## Cycle Label

The label above the knobs shows the remaining length of the current cycle in bars, beats and minutes:seconds. When Cycle Mode is set to Infinite the elapsed time since the start of the metronome is displayed.

Note that the displayed length may differ from the length set by the Cycle Length Knob:

- **Meter Domain:** During tempo sprints, the number of bars increases as the tempo rises to keep the cycle duration approximately constant.
        
- **Time Domain:** Cycle duration is aligned to bar boundaries to preserve musical phrasing.


## Tempo Label

The label above the pads shows the current tempo. During tempo sprints this differs from the tempo set by the BPM knob.
    


# Setup in AUM

#### Click Sounds Mapping

To produce sound, the metronome must be connected to an instrument — preferably one that generates short percussive sounds, such as a drum machine.
The transmitted MIDI notes and channel can be configured directly in the metronome using the Click Sound knobs.

Alternatively the Host Click can be used by setting Sync to Host.


#### Transport Mapping

To facilitate communication with the host, create the following MIDI mappings in **AUM → MIDI CTRL → Transport**:

- **CC 100** (Channel 16) — Start Play
- **CC 101** (Channel 16) — Stop/Rewind
- **CC 103** (Channel 16) — Tap Tempo
- **Pitch Bend** (Channel 16) — Tempo Changes

**Note:** As of version 2.0, the MIDI mapping has changed. Tempo changes are transmitted via **Pitch Bend instead of CC 127**, providing significantly higher resolution and more accurate tempo synchronization. When upgrading from an earlier version, make sure to update all four mappings in AUM accordingly.

Also make sure the Mozaic instance is routed to the target **MIDI Control** destination in AUM.

To operate the metronome quickly, you can connect the pads and knobs to a remote controller using host mapping.



# Changelog v2.0

- Unified tempo handling across Internal and Host Sync modes.
- Bidirectional tempo synchronization with the host.
- Extended tempo range from 20 to 999 BPM.
- Revised stepped tempo scale.
- Bar-aligned cycle transitions in both Time and Meter domains.
- Improved host transport handling: Replaced CC-based tempo control with 14-bit Pitch Bend for improved host tempo accuracy. CC mappings for AUM transport were changed too.
- Improved tempo and time readouts.
- Various internal improvements and bug fixes.
