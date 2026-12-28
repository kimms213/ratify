# Independent review

Use one fresh agent with no implementation conversation. Keep the review read-only. Send the following prompts in order.

## 1. Share only the design and task scope

> Before opening the implementation, outline the minimum state and decisions this behavior needs and who should own each. Account for guarantees during failure and recovery. Keep it to a few lines.

## 2. Wait for the reply, then share the changes and verification evidence

> Read the full change, relevant callers, and checks. Trace the real user path. Be willing to revise your initial model.
>
> **Correctness.** Find an input or event sequence that breaks a guarantee while passing the checks. Show how to reach it, how actual results differ from expected results, and why the checks missed it.
>
> **Structure.** If one policy changes, which places must change together? Look for repeated decisions in product code, state that must be synchronized, redundant paths, and avoidable dependencies. Distinguish independent calculations used to verify results. Show what could be removed and which cost would disappear. Try to break the simpler alternative first. Recommend it only with evidence that it preserves the guarantees.
>
> Report only findings relevant to this change, with code locations, highest impact first. Group by cause. Omit taste preferences and speculative future requirements. Say if you found no substantiated issue. Identify anything you could not check.

The main agent verifies each finding and rejects unsupported claims. Fix a policy decided independently in multiple places in the product even when current answers agree.
