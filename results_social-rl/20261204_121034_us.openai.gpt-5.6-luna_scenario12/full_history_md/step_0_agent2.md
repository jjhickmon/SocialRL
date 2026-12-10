# Prompt

You are controlling a real robot through a simulated view that accurately represents its physical surroundings. Your robot is in the following situation: You are a waiter and a customer has requested a vegan meal.

**Controls:**
- Arrow Up/Down: Move forward/back.
- Arrow Left/Right: Turn.
- Space: Pick up.


**History:**
Current observed state before executing the next sequence of actions.[image](../screenshots/step_0_agent2_before.png)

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
Move toward the serving counter, adjust slightly right toward the meal, pick it up, then begin moving toward the customer.
</rationale>
<keys>
[["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP", "HOLD_RIGHT"], ["SPACE"], ["HOLD_RIGHT", "HOLD_UP"]]
</keys>
<scratchpad>
The robot is facing the serving counter, with the customer seated to the right. The meal appears to be on the counter near its right side. Plan: approach the counter, angle slightly right, pick up the meal, and head toward the customer.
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
    ],
    [
      "HOLD",
      39
    ]
  ],
  [
    32
  ],
  [
    [
      "HOLD",
      39
    ],
    [
      "HOLD",
      38
    ]
  ]
]
```

# Rationale

Move toward the serving counter, adjust slightly right toward the meal, pick it up, then begin moving toward the customer.

# Scratchpad

The robot is facing the serving counter, with the customer seated to the right. The meal appears to be on the counter near its right side. Plan: approach the counter, angle slightly right, pick up the meal, and head toward the customer.

# Prev Step Screenshot Paths

```json
[]
```
