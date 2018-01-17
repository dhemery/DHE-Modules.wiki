Stage modules can be chained to create multi-stage envelopes.

![A four-stage envelope chain](images/stage-chained.png)

## Wiring a Multi-Stage Output

- Connect a trigger input to the first stage's *TRIG* port.
- Connect each stage's *OUT* port
  to the following stage's *IN* port.
- Connect each stage's *EOC* port
  to the following stage's *TRIG* port.
- Connect each stage's *ACTIVE* port
  to the following stage's *DEFER* port.
- Connect the final stage's *OUT* port
  to the destination for the envelope.
  In this image, the final stage is connected to the Scope.
- Optionally connect the final stage's *OUT* port
  to the first stage's *IN* port.

## In the Beginning…

At the start, before the first stage is triggered,
each module sends 0 volts to its output.
At this point, the only one that matters
is the final stage.
Its output is 0 volts.

## The Cascade of Events…

When stage 1 receives a trigger,
that starts a cascade of events:

- Stage 1 begins an envelope stage.
  Because its *IN* port is receiving 0 volts from the final stage,
  the envelope starts at 0 volts.
- Because stage 1 is now active
  (generating an envelope)
  it raises its *ACTIVE* gate.
- This causes Stage 2's *DEFER* gate to goes high.
  So stage 2 begins *deferring.*
  That is,
  it begins forwarding its *IN* port voltage
  directly to its *OUT* port.
- Because stage 2 is now active
  (deferring to its input)
  it raises its *ACTIVE* gate.
- This *ACTIVE/DEFER* signal propagates downstream,
  and stages 3 and 4 begin deferring
  to their immediate upstream neighbors.
  In this way,
  the signal that originates at stage 1
  flows all the way through the chain
  to stage 4's *OUT* port.
- The chain continues to emit the signal from stage 1
  until stage 1's envelope stage ends.
- When stage 1's envelope stage ends,
  lowers its *ACTIVE* gate.
- *At the same time*
  (before any other module has an opportunity to respond)
  stage 1 emits an *end of cycle* pulse at its
  *EOC* port.
- At stage 2,
  the *DEFER* port goes low.
  *At the same time*
  (before it has time to lower its own *ACTIVE* gate)
  it receives a trigger at its *TRIG* port.
- Stage 2 immediately initiates an envelope stage
  starting with the value at its *IN* port.
  That is, the value at which stage 1 ended.
- Stage 2 remains *ACTIVE,*
  and the downstream stages now defer to it.
  Until stage 2 completes,
  its envelope stage flows to the end end of the chain.
- And so on until stage 4 completes.
- After stage 4 completes,
  it continues to emit the value of its *LEVEL* knob
  until receives the next *DEFER* or *TRIG* signal
  from its upstream neighbor.
- When the next *TRIG* arrives at stage 1,
  it begins an envelope stage
  starting with the value at its *IN* port.
- And the cycle repeats…

**The Feedback Loop.**
Note that because we connected stage 4's *OUT* port
to stage 1's *IN* port,
each cycle after the first will start
at whatever voltage stage 4 is emitting at that time.

If we had left stage 1's *IN* port unconnected,
each cycle would start at 0 volts.

If we had connected stage 1's *IN* port
to some other source (e.g. an LFO),
each four-stage envelope would
start at *whatever voltage was on the IN port*
at the moment when the trigger arrived.