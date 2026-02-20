# Treatment and Medicine

Characters trained in Medicine can attempt to treat a poison or disease, granting the afflicted creature a bonus (or penalty) on their next saving throw. PF2e Afflictioner automates this workflow.

---

## Overview

Treating an affliction follows the PF2e **Treat Poison** and **Treat Disease** actions. The treating character makes a Medicine check, and the result modifies the afflicted creature's next stage save.

---

## Initiating Treatment

### From the Affliction Manager

1. Open the [Affliction Manager](Affliction-Manager) for the afflicted token.
2. Find the affliction to treat.
3. Click **Treat Affliction**.
4. A chat message appears with a **Medicine Check** button.
5. The treating character's player clicks the button to roll Medicine.

### From the Chat (Future Save)

If the treating character uses the Treat Poison or Treat Disease action from their action sheet, the module can pick up the check if the target is selected.

---

## Treatment Degrees and Bonuses

The Medicine check is compared to the affliction's DC:

| Degree of Success | Circumstance Bonus/Penalty |
| --- | --- |
| **Critical Success** | +4 circumstance bonus to next save |
| **Success** | +2 circumstance bonus to next save |
| **Failure** | No effect |
| **Critical Failure** | −2 circumstance penalty to next save |

The bonus or penalty is stored on the affliction entry and applied automatically to the next stage save roll.

---

## Treatment Tracking

After treatment is applied:

- The affliction is marked as `treatedThisStage = true`.
- Attempting to treat the same affliction again at the same stage has no effect — treatment can only benefit the creature once per stage.
- When the stage changes (either advancing or regressing), the treatment status resets, allowing treatment again at the new stage.

---

## Effect Application

The treatment effect is applied as a **PF2e circumstance bonus/penalty effect** on the actor. It:

- Shows up in the actor's effects list.
- Is automatically removed after the next save is processed.

If the save is not triggered before the next stage change, the treatment effect is removed during stage transition cleanup.

---

## Multiple Treaters

Only one treatment bonus applies per stage. If multiple characters attempt to treat the same affliction at the same stage, the first successful treatment is recorded. Subsequent attempts are ignored.

---

## Limitations

- Treatment requires the affliction to be at Stage 1 or higher (you cannot pre-treat an affliction in onset).
- The treating character must have proficiency in Medicine (this is not enforced by the module — it's the GM's responsibility to verify).
- Treat Poison and Treat Disease are different actions and may have different requirements — the module uses the same DC check for both.
