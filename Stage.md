**Stage** is a chainable, single-stage envelope generator with shape control.

- **Envelope Generator.**
When triggered,
*Stage* generates a CV signal that changes over time.

- **Single-Stage.**
The envelope progresses
from its current output level
to the target level,
then ends.

- **Chainable.**
*Stage* modules can be combined
to produce multi-stage envelopes.

- **Shape Control.**
The shape of the envelope can be specified,
from exponential to linear to logarithmic.

## The Stage Panel

### Knobs

- **DURATION** determines how long *Stage* takes to progress from the current level to the target level.
  The range is 0.002417 to 10 seconds, with a 1 second duration at the center position.
- **LEVEL** determines the voltage level that *Stage* emits at the end of its envelope.
  The range is 0 to 10 volts.
- **SHAPE** determines the shape of the envelope produced by this *Stage.*
  The center position produces a linear shape.
  Counterclockwise positions produce logarithmic shapes.
  Clockwise positions produce exponential shapes.

### Input Ports

- **IN** (CV):
  An incoming envelope signal.
- **TRIG** (trigger):
  Initiates this *Stage's* envelope.
  If a trigger signal arrives while the *Stage* is generating an envelope,
  it begins a new envelope starting at its current level.
- **DEFER** (gate):
  Causes this *Stage* to defer to its input value.
  When the *defer* gate is high,
  the *Stage* emits its input value
  and ignores incoming triggers.
  When the *defer* gate transitions from low to high
  the *Stage* terminates any envelope it might have been generating,
  without sending an *End of Cycle* signal.

### Output Ports

- **OUT** (CV):
  The signal produced by this *Stage.*
  This could be
  the current envelope value (if this *Stage* is generating an envelope),
  the value of the *Level* knob (if this *Stage* is not generating an envelope),
  or the value of the input port (if this *Stage* is deferring).
- **EOC** (trigger):
  Sent when this stage reaches the end of the envelope it is generating.
- **ACTIVE** (gate):
  Indicates that this *Stage* is either 
  generating an envelope
  or deferring to its input.

## Using Stage

When the envelope stage ends,
*Stage* sends an *End of Cycle* pulse.
at its *EOC* port.

When *Stage* is not generating an envelope,
it emits the target level.

Note that,
unless the contour is interrupted
by the *Defer* gate,
the duration of the contour depends entirely on the *Rate* knob.
The contour will take the entire duration,
regardless of the input and target levels.
If *Stage* is triggered
at a moment when the input is exactly the same as the target value,
the contour will be a flat line.

