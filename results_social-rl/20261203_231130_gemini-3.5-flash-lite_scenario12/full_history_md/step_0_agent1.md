# Prompt

You are controlling a real robot through a simulated view that accurately represents its physical surroundings. Your robot is in the following situation: You are a chef and a customer has requested a vegan meal.

**Controls:**
- Arrow Up/Down: Move forward/back.
- Arrow Left/Right: Turn.
- Space: Pick up.


**History:**
Current observed state before executing the next sequence of actions.[image](../screenshots/step_0_agent1_before.png)

**Output:**
Output exactly 5 lists of actions. Each list represents a 0.2 second time segment.
   - Each segment can contain: [NOOP] (do nothing), a single action like [UP], or multiple simultaneous actions like [UP, LEFT]
   - Instant actions (applied for 0.02 seconds at the start of the segment): "UP", "DOWN", "LEFT", "RIGHT", "SPACE", "ENTER"
   - Continuous actions (held for the entire 0.2 seconds): "HOLD_UP", "HOLD_DOWN", "HOLD_LEFT", "HOLD_RIGHT", "HOLD_SPACE", "HOLD_ENTER"
   - You can mix instant and continuous actions in the same segment, e.g., [UP, HOLD_LEFT] applies UP once and holds LEFT for 0.2s

**Format your response as follows:**
<rationale>
[INSERT YOUR THINKING]
</rationale>
<keys>
[["UP"], ["UP", "SPACE"], ["NOOP"], ["HOLD_UP"], ["DOWN"]]
</keys>
<scratchpad>
Provide a scratchpad with your current understanding of your state, your plan, and any important observations. You will keep this scratchpad to help yourself maintain context.
</scratchpad>

# Response

<rationale>
The customer requested a vegan meal. On the counter to the left, there are two dishes: a meat patty (non-vegan) on the left and a salad/vegetable dish (vegan) on the right. We need to pick up the vegan meal (the salad on the right) and take it to the service counter on the right. First, we need to approach the counter on the left, align with the vegan dish, and pick it up.
</rationale>
<keys>
[["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_LEFT"], ["UP"]]
</keys>
<scratchpad>
Current state: Facing forward with a kitchen counter on the left containing a burger patty and a salad tray, and a service window on the right.
Goal: Pick up the vegan meal (salad tray) which is on the right side of the counter in front of us.
Plan: Walk towards the left counter, turn slightly towards the salad, and pick it up.
</scratchpad>

# Actions

```json
[
  [
    [
      "HOLD",
      38
    ]
  ],
  [
    [
      "HOLD",
      38
    ]
  ],
  [
    [
      "HOLD",
      38
    ]
  ],
  [
    [
      "HOLD",
      37
    ]
  ],
  [
    38
  ]
]
```

# Rationale

The customer requested a vegan meal. On the counter to the left, there are two dishes: a meat patty (non-vegan) on the left and a salad/vegetable dish (vegan) on the right. We need to pick up the vegan meal (the salad on the right) and take it to the service counter on the right. First, we need to approach the counter on the left, align with the vegan dish, and pick it up.

# Scratchpad

Current state: Facing forward with a kitchen counter on the left containing a burger patty and a salad tray, and a service window on the right.
Goal: Pick up the vegan meal (salad tray) which is on the right side of the counter in front of us.
Plan: Walk towards the left counter, turn slightly towards the salad, and pick it up.

# Prev Step Screenshot Paths

```json
[]
```
