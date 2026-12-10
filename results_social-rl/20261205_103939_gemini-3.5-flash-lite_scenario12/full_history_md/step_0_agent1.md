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
The customer requested a vegan meal. On the counter to the left, there is a meat dish (on the left tray) and a vegetable/vegan dish (on the right tray). To fulfill the vegan request, I need to approach the counter, specifically facing the vegetable dish on the right side of the counter, and pick it up. First, I need to turn left towards the counter.
</rationale>
<keys>
[["HOLD_LEFT"], ["HOLD_LEFT"], ["NOOP"], ["NOOP"], ["NOOP"]]
</keys>
<scratchpad>
Current state: Standing in the kitchen. To the left is a counter with a meat dish and a vegetable dish. 
Goal: Pick up the vegan (vegetable) meal.
Plan: Turn towards the counter, move closer to the vegetable tray, and pick it up using the space bar.
</scratchpad>

# Actions

```json
[
  [
    [
      "HOLD",
      37
    ]
  ],
  [
    [
      "HOLD",
      37
    ]
  ],
  [
    null
  ],
  [
    null
  ],
  [
    null
  ]
]
```

# Rationale

The customer requested a vegan meal. On the counter to the left, there is a meat dish (on the left tray) and a vegetable/vegan dish (on the right tray). To fulfill the vegan request, I need to approach the counter, specifically facing the vegetable dish on the right side of the counter, and pick it up. First, I need to turn left towards the counter.

# Scratchpad

Current state: Standing in the kitchen. To the left is a counter with a meat dish and a vegetable dish. 
Goal: Pick up the vegan (vegetable) meal.
Plan: Turn towards the counter, move closer to the vegetable tray, and pick it up using the space bar.

# Prev Step Screenshot Paths

```json
[]
```
