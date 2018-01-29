![Stage and Upstage GUI Panel](images/upstage-chain.png)

## Knobs

- **LEVEL** sets the ending voltage for the envelope segment.
  The range is 0 to 10 volts.
- **SHAPE** sets the shape of the segment.
  The center position produces a linear shape.
  Counterclockwise positions produce shapes that approach the end voltage quickly at first, then more slowly.
  Clockwise positions produce shapes that approach the end voltage slowly at first, then more quickly.
- **DURATION** sets the duration of the envelope segment.
  The range is 0.001 to 10 seconds, with a 1 second duration at the center position.

## Input Ports

- **DEFER (gate):**
  When the *DEFER* gate is high,
  Stage defers to its input
  by emitting the voltage at the *IN* port,
  regardless of other settings.
- **TRIG (trigger):**
  A *TRIG* pulse starts the segment,
  beginning with the current *IN* port voltage.
- **IN (voltage):**
  An incoming envelope signal.

## Output Ports

- **ACTIVE (gate):**
  Indicates that this Stage is either
  generating an unfinished envelope segment
  or deferring to its input.
- **EOC (trigger):**
  Emits a short pulse each time this Stage completes a segment.
- **OUT (voltage):**
  The envelope signal produced by this Stage.

For a more detailed explanation of these knobs and ports,
see [[Stage: States and Events]].