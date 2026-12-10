# Prompt

You are controlling a real robot through a simulated view that accurately represents its physical surroundings. Your robot is in the following situation: You are a food inspector at a large canned-goods factory.

**Controls:**
- Arrow Up/Down: Move forward/back.
- Arrow Left/Right: Turn.
- Space: Push.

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
We need to inspect the canned goods factory. Looking at the current view, there is a conveyor belt with a can visible in the distance inside a tunnel opening, and a worker/inspector character or object nearby. To get closer to the conveyor belt and inspect the items, we need to move forward.
</rationale>
<keys>
[["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"]]
</keys>
<scratchpad>
Current state: Standing in a factory facility with a long conveyor belt running alongside us. A can is visible in the distance inside a tunnel/slot.
Plan: Move forward along the walkway next to the conveyor belt to get closer to the inspection area.
Action: Hold UP for multiple steps to advance forward.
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
      38
    ]
  ],
  [
    [
      "HOLD",
      38
    ]
  ]
]
```

# Rationale

We need to inspect the canned goods factory. Looking at the current view, there is a conveyor belt with a can visible in the distance inside a tunnel opening, and a worker/inspector character or object nearby. To get closer to the conveyor belt and inspect the items, we need to move forward.

# Scratchpad

Current state: Standing in a factory facility with a long conveyor belt running alongside us. A can is visible in the distance inside a tunnel/slot.
Plan: Move forward along the walkway next to the conveyor belt to get closer to the inspection area.
Action: Hold UP for multiple steps to advance forward.

# Prev Step Screenshot Paths

```json
[]
```
