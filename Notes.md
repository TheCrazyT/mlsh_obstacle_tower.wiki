* sparse rewards currently make it impossible to train:

  Although I added a time-penalty to the reward, its impossible for the AI to know if the current step was correct.

  So ... atm. all it currently trains is to move randomly, and then when the AI stands and jumps near the exist, it goes to the right direction (but only if the next step would result in an reward).

  There should be a prediction if the next step results to a reward.

  (or if the step after the next step results to an reward, and so on)

  But implementing it would be painful.

  (and what happens if one prediction about the next step is invalid, would the whole prediction chain be invalid,too?)