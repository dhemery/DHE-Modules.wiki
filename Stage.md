**Stage** is a chainable, single-stage envelope generator with shape control.

- **Envelope Generator.**
When triggered,
Stage generates a CV signal that changes over time.

- **Single-Stage.**
The envelope progresses
from Stage's input voltage
to the target voltage,
then ends.

- **Chainable.**
Stage modules can be combined
to produce multi-stage envelopes.

- **Shape Control.**
The shape of the envelope can be specified,
from exponential to linear to logarithmic.

For details, see:

- [[Stage Panel: Knobs and Ports]]
- [[Stage: States and Events]]
- [[Stage: Usage]]

## The Stage Panel

### Knobs

- **DURATION** sets the duration of the envelope.
  The range is 0.002417 to 10 seconds, with a 1 second duration at the center position.
- **LEVEL** sets the envelope's ending voltage.
  The range is 0 to 10 volts.
- **SHAPE** sets the shape of the envelope.
  The center position produces a linear shape.
  Counterclockwise positions produce logarithmic shapes.
  Clockwise positions produce exponential shapes.

### Input Ports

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

### Output Ports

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

## States and Events

At any time,
Stage can be one of four states,
each defined by what it emits at the *OUT* port:

- **HOLDING:**
  Emits a fixed voltage, called the *hold* voltage.
- **GENERATING:**
  Generates and emits an envelope
  according by the *DURATION, LEVEL,* and *CURVE* knobs.
- **LEVELING:**
  Emits the voltage of the *LEVEL* knob.
- **DEFERRING:**
  Emits the voltage of the *IN* port.
  That is, Stage *defers* to its input.

When Stage starts, it sets its *hold* voltage to 0.0 volts and begins *HOLDING.*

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
- If the envelope reaches its end,
  Stage emits a pulse at its *EOC* (End of Cycle) port
  and begins *LEVELING.*
- If the *TRIG* port is triggered,
  Stage restarts the envelope at the current *IN* voltage
  and continues *GENERATING.*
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
- The *TRIG* port is ignored.
- All knobs are ignored.
- If the *DEFER* gate goes low,
  Stage sets its *hold* voltage to the current *IN* port voltage
  and begins *HOLDING.*