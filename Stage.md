**Stage** is a chainable, single-stage envelope generator with shape control.

- **Envelope Generator.**
When triggered,
*Stage* generates a CV signal that changes over time.

- **Single-Stage.**
The envelope progresses
from *Stage's* input voltage
to the target voltage,
then holds the target voltage.

- **Chainable.**
*Stage* modules can be combined
to produce multi-stage envelopes.

- **Shape Control.**
The shape of the envelope can be specified,
from exponential to linear to logarithmic.

## The Stage Panel

### Knobs

- **DURATION** determines the duration of the envelope.
  The range is 0.002417 to 10 seconds, with a 1 second duration at the center position.
- **LEVEL** determines the envelope's ending voltage.
  The range is 0 to 10 volts.
- **SHAPE** determines the shape of the envelope.
  The center position produces a linear shape.
  Counterclockwise positions produce logarithmic shapes.
  Clockwise positions produce exponential shapes.

### Input Ports

- **IN (voltage):**
  An incoming voltage signal.
- **TRIG (trigger):**
  A *TRIG* pulse initiates the envelope,
  beginning with the voltage currently at the *IN* port.
- **DEFER (gate):**
  When the *DEFER* gate is high,
  *Stage* defers to its input
  by emitting the voltage at the *IN* port,
  regardless of other settings.

### Output Ports

- **OUT (voltage):**
  The signal produced by this *Stage.*
- **EOC (trigger):**
  The *EOC* port
  emits a short pulse at the end of each envelope.
- **ACTIVE (gate):**
  Indicates that this *Stage* is either
  generating an envelope
  or deferring to its input.

## States and Timing

- On starting, *Stage* sets its *holding* value to 0 volts and enters *holding* state.
- In *Holding* state:
  - 
  It remains in this state
  until either *TRIG* is triggered
  or *DEFER* goes high.
- When *DEFER* transitions from low to high:
  - Any envelope in progress is immediately stopped.
- While *DEFER* is high:
  - The voltage on the *IN* port
    is sent to the *OUT* port,
    regardless of other settings or inputs.
  - Incoming triggers have no effect.
- While *DEFER* is low, an incoming *TRIG* pulse:
  - Interrupts any envelop in progress.
  - Initiates a new envelope,
    starting with the voltage at the *IN* port.
- When *DEFER* transitions from high to low:
  - The the envelope remains inactive until retriggered.
  - *Stage* outputs and *Stage* will output
  whatever value was on the *IN* port
  at the time *DEFER* went low.

## Usage Notes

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
