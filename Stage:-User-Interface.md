![Stage GUI Panel](https://raw.githubusercontent.com/wiki/dhemery/DHE-Modules/images/stage-blank.png)

## Knobs

- **DURATION** sets the duration of the envelope.
  The range is 0.002417 to 10 seconds, with a 1 second duration at the center position.
- **LEVEL** sets the envelope's ending voltage.
  The range is 0 to 10 volts.
- **SHAPE** sets the shape of the envelope.
  The center position produces a linear shape.
  Counterclockwise positions produce logarithmic shapes.
  Clockwise positions produce exponential shapes.

## Input Ports

- **IN (voltage):**
  An incoming CV signal.
- **TRIG (trigger):**
  A *TRIG* pulse starts the envelope,
  beginning with the current *IN* port voltage.
- **DEFER (gate):**
  When the *DEFER* gate is high,
  Stage defers to its input
  by emitting the voltage at the *IN* port,
  regardless of other settings.

## Output Ports

- **OUT (voltage):**
  The CV signal produced by this Stage.
- **EOC (trigger):**
  Emits a short pulse at the end of each envelope.
- **ACTIVE (gate):**
  Indicates that this Stage is either
  generating an unfinished envelope
  or deferring to its input.

For a more detailed explanation of these knobs and ports,
see [[Stage: States and Events]].