**Stage** is a chainable, single-stage envelope generator with shape control.

- **Envelope Generator.**
When triggered,
Stage generates a CV signal that changes over time.

- **Single-Stage.**
The envelope progresses
from Stage's input voltage
to the target voltage,
then holds the target voltage.

- **Chainable.**
Stage modules can be combined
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
  Stage defers to its input
  by emitting the voltage at the *IN* port,
  regardless of other settings.

### Output Ports

- **OUT (voltage):**
  The CV signal produced by this Stage.
- **EOC (trigger):**
  Emits a short pulse at the end of each envelope.
- **ACTIVE (gate):**
  Indicates that this Stage is either
  generating an unfinished envelope
  or deferring to its input.

## States and Events

At any time, Stage can be one of four states:

- **HOLDING:** Emitting a fixed voltage, called the *hold* voltage.
- **GENERATING:** Emitting an envelope in progress.
- **LEVELING:** Emitting the voltage of the *LEVEL* knob.
- **DEFERRING:** Emitting the voltage of the *IN* port.

On starting, Stage sets the *hold* voltage to 0.0 volts and enters the *HOLDING* state.

### Holding

When *HOLDING:*

- Stage emits its current *hold* voltage.
- All knobs are ignored.
- The *IN* port is ignored.
- If the *TRIG* port is triggered,
  Stage begins *GENERATING,*
  starting an envelope at the current *IN* voltage.
- If the *DEFER* gate goes high,
  Stage begins *DEFERRING.*

### Generating

When *GENERATING:*

- *Stage* emits an envelope
  that approaches the voltage set by the *LEVEL* knob,
  along a shape set by the *SHAPE* knob,
  over a duration set by the *DURATION* knob.
- Changes at the *DURATION, SHAPE,* and *LEVEL* knobs
  affect the envelope as it progresses.
- If the *TRIG* port is triggered,
  Stage restarts the envelope at the current *IN* voltage
  and continues *GENERATING.*
- If the envelope reaches its end,
  Stage emits a pulse at its *EOC* (End of Cycle) port
  and begins *LEVELING.*
- If the *DEFER* gate goes high,
  Stage terminates the envelope
  and begins *DEFERRING.*
  No *EOC* pulse is emitted.

### Leveling

When *LEVELING:*

- Stage emits the value of the *LEVEL* knob.
- If the *TRIG* port is triggered,
  Stage begins *GENERATING,*
  starting an envelope at the current *IN* voltage.
- If the *DEFER* gate goes high,
  Stage begins *DEFERRING.*

### Deferring

When *DEFERRING:*

- Stage emits the voltage at its *IN* port.
- Triggers at the *TRIG* port are ignored.
- The values of all knobs are ignored.

- In *Holding* state:
  - 
  It remains in this state
  until either *TRIG* is triggered
  or *DEFER* goes high.
- When *DEFER* transitions from low to high:
  - Any envelope in progress is immediately stopped.
- When *DEFER* is high:
  - The voltage on the *IN* port
    is sent to the *OUT* port,
    regardless of other settings or inputs.
  - Incoming triggers have no effect.
- When *DEFER* is low, an incoming *TRIG* pulse:
  - Interrupts any envelop in progress.
  - Begins generating a new envelope,
    starting with the voltage at the *IN* port.
- When *DEFER* transitions from high to low:
  - Stage captures the *IN* voltage
    and outputs it.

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