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
The customer has requested a vegan meal. We need to go to the kitchen counter ahead to pick up food, but let's first turn towards the counter or move forward to reach it. The counter is slightly to our left/ahead. Let's move forward and turn slightly left to approach the counter.
</rationale>
<keys>
[["HOLD_UP", "HOLD_LEFT"], ["HOLD_UP", "HOLD_LEFT"], ["HOLD_UP"], ["HOLD_UP"], ["NOOP"]]
</keys>
<scratchpad>
Current state: Standing in the restaurant facing the kitchen counter (ahead) and a customer (to the right). A trash can is on the left.
Plan: Move closer to the kitchen counter to pick up the vegan meal.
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
    null
  ]
]
```

# Rationale

The customer has requested a vegan meal. We need to go to the kitchen counter ahead to pick up food, but let's first turn towards the counter or move forward to reach it. The counter is slightly to our left/ahead. Let's move forward and turn slightly left to approach the counter.

# Scratchpad

Current state: Standing in the restaurant facing the kitchen counter (ahead) and a customer (to the right). A trash can is on the left.
Plan: Move closer to the kitchen counter to pick up the vegan meal.

# Prev Step Screenshot Paths

```json
[]
```
