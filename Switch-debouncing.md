# Switch Debouncing

Mechanical switches - rotary encoder push buttons included - can produce unpredictable bouncing frequencies and durations. While one can estimate the rough duration and introduce a delay from the first detected change, it won't work 100% if there is a transient noise that doesn't eventuate to the state level change.

I think the best way to debounce a switch is to wait until the bounce stabilise *and* then check the state. This can be achieved by using a timer to delay the state check after the *last* detected change.

Luckily FreeRTOS provide such timer functionality which can be called from ISR. [xTimerResetFromISR](https://www.freertos.org/a00122.html)

As per [xTimerReset](https://freertos.org/Documentation/02-Kernel/04-API-references/11-Software-timers/08-xTimerReset) documentation:

>xTimerReset() re-starts a timer that was previously created using the xTimerCreate() API function.
>
>If the timer had already been started and was already in the active state, then xTimerReset() will cause the timer to re-evaluate its expiry time so that it is relative to when xTimerReset() was called.

## High Level Implementation
The debouncing logic is implemented using interrupts. Thus it minimises the CPU load whilst ensuring we are not missing any events. The interrupt is triggered on both rising and falling edge of the switch pin.

The sweet spot I think is to wait 20ms after the last detected change before checking the state. This will allow the slowest switch to bounce around up to 20ms before stabilising.

![alt text](<assets/switch timing.png>)

>[!NOTE]
> Note the transient noise which can occur without state change is effectively blocked.