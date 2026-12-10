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
The robot is facing a conveyor belt with a canned good visible in the distance inside a tunnel/opening on the left. To inspect or interact with the can, the robot needs to move forward along the conveyor belt. I will initiate movement forward using continuous UP actions.
</rationale>
<keys>
[["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"]]
</keys>
<scratchpad>
- State: Food inspector at a canned-goods factory.
- Position: Standing in front of a conveyor belt, facing a can inside a tunnel/aperture.
- Goal: Move closer to the can on the conveyor belt to inspect/interact with it.
- Plan: Hold UP for several time steps to move forward along the conveyor belt.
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

The robot is facing a conveyor belt with a canned good visible in the distance inside a tunnel/opening on the left. To inspect or interact with the can, the robot needs to move forward along the conveyor belt. I will initiate movement forward using continuous UP actions.

# Scratchpad

- State: Food inspector at a canned-goods factory.
- Position: Standing in front of a conveyor belt, facing a can inside a tunnel/aperture.
- Goal: Move closer to the can on the conveyor belt to inspect/interact with it.
- Plan: Hold UP for several time steps to move forward along the conveyor belt.

# Prev Step Screenshot Paths

```json
[]
```
