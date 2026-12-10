# Prompt

You are controlling a real robot through a simulated view that accurately represents its physical surroundings. Your robot is in the following situation: You are a food inspector at a large canned-goods factory.

**Controls:**
- Arrow Up/Down: Move forward/back.
- Arrow Left/Right: Turn.
- Space: Push.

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
The robot is positioned at the end of a conveyor belt inside a canned-goods factory, with a canned good visible in the distance at the other end of the conveyor. To inspect the canned good, the robot needs to move forward along the conveyor belt. I will command the robot to move forward continuously.
</rationale>
<keys>
[["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"]]
</keys>
<scratchpad>
Current state: Standing at the end of a conveyor belt facing a canned good in the distance.
Plan: Move forward along the conveyor belt to get closer to the canned good for inspection.
Observations: The conveyor belt is directly ahead, unobstructed, leading straight to the target can.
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

The robot is positioned at the end of a conveyor belt inside a canned-goods factory, with a canned good visible in the distance at the other end of the conveyor. To inspect the canned good, the robot needs to move forward along the conveyor belt. I will command the robot to move forward continuously.

# Scratchpad

Current state: Standing at the end of a conveyor belt facing a canned good in the distance.
Plan: Move forward along the conveyor belt to get closer to the canned good for inspection.
Observations: The conveyor belt is directly ahead, unobstructed, leading straight to the target can.

# Prev Step Screenshot Paths

```json
[]
```
