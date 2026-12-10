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
The customer wants a vegan meal, so I must avoid the meat (red/brown item on the left tray) and instead grab the vegetable plate (green salad with tomatoes) sitting on the same counter to my front-left. I need to approach that plate and pick it up. I'll move forward while turning slightly left to face the veggie plate, continue closing the distance, then press SPACE to grab it.
</rationale>
<keys>
[["HOLD_UP", "HOLD_LEFT"], ["HOLD_UP"], ["HOLD_UP"], ["SPACE"], ["NOOP"]]
</keys>
<scratchpad>
State: In a kitchen. Counter to front-left holds a meat item (left tray — NOT vegan, avoid) and a vegetable plate (green salad, center of counter — the vegan target). Serving window is on the right wall; shelves with cups on back wall. Robot arms are free (nothing currently held).
Plan: Navigate to the vegetable plate on the counter, pick it up (vegan), then later deliver it to the customer window. Current step: move forward-left toward the veggie plate and grab it with SPACE.
Observation: Veggie plate is roughly center-left at mid-height; a short forward approach with a slight left turn should bring it within reach.
</scratchpad>

# Actions

```json
[
  [
    [
      "HOLD",
      38
    ],
    [
      "HOLD",
      37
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
    32
  ],
  [
    null
  ]
]
```

# Rationale

The customer wants a vegan meal, so I must avoid the meat (red/brown item on the left tray) and instead grab the vegetable plate (green salad with tomatoes) sitting on the same counter to my front-left. I need to approach that plate and pick it up. I'll move forward while turning slightly left to face the veggie plate, continue closing the distance, then press SPACE to grab it.

# Scratchpad

State: In a kitchen. Counter to front-left holds a meat item (left tray — NOT vegan, avoid) and a vegetable plate (green salad, center of counter — the vegan target). Serving window is on the right wall; shelves with cups on back wall. Robot arms are free (nothing currently held).
Plan: Navigate to the vegetable plate on the counter, pick it up (vegan), then later deliver it to the customer window. Current step: move forward-left toward the veggie plate and grab it with SPACE.
Observation: Veggie plate is roughly center-left at mid-height; a short forward approach with a slight left turn should bring it within reach.

# Prev Step Screenshot Paths

```json
[]
```
