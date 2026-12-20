A spotlight darkens the screen except for one thing, with an explanation beside it.

```gdscript
await Spotlight.start([
	{ "target": apple, "text": "Drag the apple to the customer.", "drag_to": $Customer, "until": $Customer.served },
	{ "target": money, "text": "This is what you have earned." },
], { "id": "first_day" }).finished
```

Targets are page elements, Controls or nodes in the world, and the hole follows them. A step waits for a signal or a function, or has a Next button. With an `id` it is shown once for each player. It can be skipped, and works with keyboard, gamepad and screen readers.
