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
I am a waiter and must serve a vegan meal. Ahead of me is a serving counter with a small white item on its top (likely the plated meal), and the customer is seated at the table to my right. The bucket on the left is irrelevant. My first step is to close the distance to the counter so I can pick up the meal. The path straight ahead is clear, so I will drive forward continuously for this 1-second window and reassess before grabbing.
</rationale>
<keys>
[["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"], ["HOLD_UP"]]
</keys>
<scratchpad>
State: Facing a serving counter dead-ahead; small white object (candidate vegan meal) sits on the counter's right side. Customer seated at a table to my right. Black bin to my left (ignore). Arms are empty.
Plan: (1) Drive forward to the counter. (2) Once in range, SPACE to pick up the white meal. (3) Turn RIGHT toward the customer, drive to the table, and serve. 
Notes: Counter will block forward motion, so holding UP is safe. Next turn verify pickup range and press SPACE while facing the white object.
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

I am a waiter and must serve a vegan meal. Ahead of me is a serving counter with a small white item on its top (likely the plated meal), and the customer is seated at the table to my right. The bucket on the left is irrelevant. My first step is to close the distance to the counter so I can pick up the meal. The path straight ahead is clear, so I will drive forward continuously for this 1-second window and reassess before grabbing.

# Scratchpad

State: Facing a serving counter dead-ahead; small white object (candidate vegan meal) sits on the counter's right side. Customer seated at a table to my right. Black bin to my left (ignore). Arms are empty.
Plan: (1) Drive forward to the counter. (2) Once in range, SPACE to pick up the white meal. (3) Turn RIGHT toward the customer, drive to the table, and serve. 
Notes: Counter will block forward motion, so holding UP is safe. Next turn verify pickup range and press SPACE while facing the white object.

# Prev Step Screenshot Paths

```json
[]
```
