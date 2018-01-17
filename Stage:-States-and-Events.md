At any time,
Stage can be one of four states,
each defined by what it emits at its *OUT* port.

- **[HOLDING](#holding):**
  Emits a fixed voltage, called the *hold* voltage.
- **[GENERATING](#generating):**
  Generates and emits an envelope
  according by the *DURATION, LEVEL,* and *CURVE* knobs.
- **[LEVELING](#leveling):**
  Emits the voltage of the *LEVEL* knob.
- **[DEFERRING](#deferring):**
  Emits the voltage of the *IN* port.
  That is, Stage *defers* to its input.

When Stage starts, it sets its *hold* voltage to 0.0 volts and begins *HOLDING.*

## Holding

When *HOLDING:*

- Stage emits its current *hold* voltage.
- All knobs are ignored.
- The *IN* port is ignored.
- If the *TRIG* port is triggered,
  Stage begins *GENERATING,*
  starting an envelope at the current *IN* voltage.
- If the *DEFER* gate goes high,
  Stage begins *DEFERRING.*

## Generating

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

## Leveling

When *LEVELING:*

- Stage emits the value of the *LEVEL* knob.
- If the *TRIG* port is triggered,
  Stage begins *GENERATING,*
  starting an envelope at the current *IN* voltage.
- If the *DEFER* gate goes high,
  Stage begins *DEFERRING.*

## Deferring

When *DEFERRING:*

- Stage emits the voltage at its *IN* port.
- The *TRIG* port is ignored.
- All knobs are ignored.
- If the *DEFER* gate goes low,
  Stage sets its *hold* voltage to the current *IN* port voltage
  and begins *HOLDING.*