# Strategy: Definite Transparent Divide & Conquer

## Initial investigation


## Criteria of step boundary
- can test independent of steps after
  - logical step is never spread between 2 steps.
- ship, derisk/bring out all risk
- is in the direction of goal (minimal throwaway work)
  - step n builds on step n-1
- is worth a step (should not be too less)

## Advantages
- transparent: can report progress (like a progress bar)
- definite: each step is heading towards the eventual goal with minimal throwaway work
- divide n conquer: breaking down the complexity - in step n, worry about step n only!
- customers see each step => feedback on production => unlike any faulty assumption/implementations stay hidden for long
- each step is a good thing to do, independent of next step
- can pause after each step indefinitely and have someone else resume
- can change direction after each step

### Caveat
- does not reduce the importance of clean engineering

## Success criteria
- Plan will change along the way as new info comes to light but the overall structure of the plan if done right, will hold through out.

# Example of this in action

DPR was made available offline mid 2020. Here is how it was planned and executed roughly. Plan did change along the way but overall strategy remained the same.
The commits were named appropriately so that they can be traced down to the stages.

## steps
### 0 - re-org the codebase (moving file)

### 1 - offline shell
  - workbox cli integration with build
  - shell w/ update notification

### 2 - delete app.cache BUT parity with what we have now
  - my component
  - en component
  - everythign else on demand

### 3 - componentize san

### 4 - componentize th

### 5 - enable UI for install/uninstall
  - th is not downloaded dont show in ui
  - sa is not downloaded dont show in ui

### 6 - offline first experience for translations