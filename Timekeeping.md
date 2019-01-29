The timekeeping part of galactic events has two main components, the timekeeper and the timepiece.

## Timekeeper
The timekeeper maintains the ticking of the clock, updating the years based on the `deltaTime` on every frame update. A list of actions can be supplied to execute on every update, as a hook for other components.

The time is accurate to the rotation of the galaxy, which occurs once every 225,000,000 years (just under 80 seconds). It is also multiplied by the speed multiplier set on the galactic controller.

An additional feature of the timekeeper is the ability to switch between modes. The different modes allow different rates of time to pass, so that the time scale is relevant to the situation - such as on the galactic scale or to the scale of the solar system. There is also a mode to stop the clock entirely, which is used when the clock is first started so that time does not pass until we're ready.

## Timepiece
The timepiece is the clock that is displayed in the tool panel, showing the years elapsed relative to the big bang. It is updated as the main clock is updated.