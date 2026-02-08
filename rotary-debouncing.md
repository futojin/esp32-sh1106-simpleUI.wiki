# Rotary Encoder Debouncing

Rotary encoders are notoriously difficult to debounce. The simplest way to detect a Rotary encoder is to check the S1 state by having an interrupt on A or B while reading the other pin state and be done with it. However, this is not very robust and can lead to false positives.

Try wiggle the encoder and see what happens.

## A Better Way
Goes without saying, this debouncing logic can only be achieved by attaching an interrupt to both A and B pin.

![alt text](<assets/Rotary states.png>)

We need a state machine to track the state of the encoder. The state machine will track four states: S1..S4.

![alt text](<assets/CW rotary state machine.png>)
![alt text](<assets/CCW rotary state machine.png>)

>[!TIP]
> Rotary switch has speed rating, check datasheet (if any). Bouncing noise can't exceed detent gap, e.g. switching too fast.

## High Level Implementation

The high level implementation involves a state machine implementation as well as 2 queues to ensure we are not missing any events.

![alt text](<assets/rotary block.png>)

The first queue is simply register any interrupts produced by A and B and feed it into the state machine.

When the state machine detects a valid event, it will push it into the second queue (callback queue). The callback is then executed on the main program.

That way, the main program can take its time to process the event and we won't miss any events even if the main program is busy.