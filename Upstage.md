![Stage and Upstage GUI Panel](images/upstage-chain.png)

## Upstage User Interface

### Knobs and Buttons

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
  sends 10 volts
  to the *TRIG ⇒* (trigger out) port.

### Input Ports

- **WAIT (gate):**
  While the *WAIT* gate is high,
  Upstage is waiting
  and does not send triggers.
- **⇒ TRIG (trigger in):**
  An incoming trigger signal.
  Unless Upstage is waiting,
  it forwards this signal to the *TRIG ⇒*
  (trigger out) port.

### Output Ports

- **TRIG ⇒ (trigger out):**
  If Upstage is waiting,
  this port emits 10 volts.
  Otherwise, this port emits
  either the signal at the *⇒ TRIG* (trigger in) port
  or the trigger signal produced by the *TRIG* button,
  whichever is greater,
  to a maximum of 10 volts.
- **OUT (voltage):**
  The voltage level set by the *LEVEL* knob.

## Using Upstage

**Envelope Starting Voltage.**
Use Upstage's *LEVEL* knob and *OUT* port
to generate the starting voltage for a Stage.

**Manually Triggering an Envelope.**
Use the *TRIG* button to
to trigger a Stage.

**Self-Sustaining Loop.**

- Connect Upstage's *TRIG ⇒* (trigger out) port to a Stage's *TRIG* input port.
- Optionally connect more Stages to form a chain.
- Connect the final Stage's *EOC* (end of cycle) output port
  to Upstage's *⇒ TRIG* (trigger in) port.
- Now you can press Upstage's *TRIG* button to kickstart the chain.
  When the final stage completes its segment,
  Upstage will forward its *EOC* output to the first stage's *TRIG* port,
  starting the next cycle.

You can stop the loop by pressing the *WAIT* button
and holding it until after the cycle completes.

**Preventing Interruption.**
To allow envelopes in progress to complete without interruption from incoming triggers:

- Connect Upstage's *⇒ TRIG* (trigger in) port
  to a source of triggers.
- Connect Upstage's *TRIG ⇒* (trigger out) port to a Stage's *TRIG* input port.
- Optionally connect more Stages to form a chain.
- Connect the final Stage's *ACTIVE* output port
  to Upstage's *WAIT* port.
- Now, whenever an envelope is in progress,
  the final Stage's *ACTIVE* port
  causes Upstage to ignore incoming triggers.
- When the envelope ends,
  the final stage will lower its *ACTIVE* gate,
  allowing Upstage to forward the next trigger
  to the first stage.


