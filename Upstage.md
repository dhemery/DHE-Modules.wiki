![Stage and Upstage GUI Panel](images/upstage-chain.png)

## Knobs and Buttons

- **LEVEL (voltage):**
  Sets Upstage's output voltage.
  The range is 0 to 10 volts.
- **WAIT (button):**
  While the *WAIT* button is pressed,
  Upstage is waiting
  and does not send triggers.
- **TRIG (button):**
  Unless Upstage is waiting,
  pressing the *TRIG* button
  sends a 10 volt signal
  to the *TRIG ⇒* (trigger out) port.

## Input Ports

- **WAIT (gate):**
  While the *WAIT* gate is high,
  Upstage is waiting
  and does not send triggers.
- **⇒ TRIG (trigger in):**
  An incoming trigger signal.
  Unless Upstage is waiting,
  it forwards this signal to the *TRIG ⇒*
  (trigger out) port.

## Output Ports

- **TRIG ⇒ (trigger out):**
  If Upstage is waiting,
  this port emits 10 volts.
  Otherwise, this port emits
  either the signal at the *⇒ TRIG* (trigger in) port
  or the trigger signal produced by the *TRIG* button,
  whichever is higher,
  to a maximum of 10 volts.
- **OUT (voltage):**
  The voltage level set by the *LEVEL* knob.