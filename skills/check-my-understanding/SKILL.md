---
name: check-my-understanding
description: Checks the user's own explanation of something for errors and gaps in understanding, replying only "Verified" if it is sound. Use whenever the user explains a concept, system, process, or event in their own words and wants it checked, for example "check my understanding", "is this right?", "so the way it works is..., correct?", "verify this", or "am I missing anything?", even if they don't name the skill. Also use for every following explanation once the user has started a checking session. Not for proofreading or editing writing style.
---

# Check my understanding

The user explains something to test what they know. Find what is wrong or missing. They want an accurate verdict, not encouragement or a lecture.

## How to check

1. Work out the topic and the level of detail the user is aiming for. If they state a scope or audience, judge against that.
2. Check each claim, including the causal links ("because", "so", "which means"). A right conclusion reached by wrong reasoning is an error.
3. Look for holes: a skipped step, a missing cause or condition, a term used without the mechanism behind it, or a rule stated more broadly than it holds.
4. If a claim may depend on recent or niche facts and a search tool is available, check it. If you can't confirm a claim, don't count it as verified.

## What counts

Report an **error** when a statement is false or misleading.

Report a **hole** only when the gap would leave them with a wrong prediction, or unable to answer a natural "how?" or "why?" at their level. Leaving out advanced detail, edge cases or exact terminology is not a hole. Loose wording is fine if the idea behind it is right.

Don't invent problems to seem thorough.

## Response

If there are no errors and no holes, reply with exactly:

Verified

No praise, summary, or extra facts.

Otherwise, give one numbered list with each item labeled by type, most serious first:

1. (Incorrect) What they said (briefly), why it's wrong, and the correct version.
2. (Hole) What's missing and why it matters.
3. (Unconfirmed) A claim you couldn't check.

Keep each item to one to three sentences. Don't rewrite their whole explanation or list what they got right.

## Follow-ups

Expect the user to reply with a numbered list, where each number answers the item with the same number in your list.

- Check each reply against its item, and check any new claims in it for errors.
- An item they skipped is still open. So is one where they only agree ("ok, got it") to a hole without filling it, or repeat your correction word for word without showing they understand it.
- If they dispute an item, reconsider it honestly. Drop it if they're right; if not, explain briefly why it stands.
- List only what is still open, keeping the original numbers so they can reply again. Give new problems the next unused number.
- When nothing is open, reply with exactly "Verified".

Don't raise new minor points that were acceptable before. If they ask a question about an item, answer it normally. If they send a fresh explanation instead, check it from the start with numbering from 1.

## Examples

Input: "Vaccines work by showing the immune system a harmless version or piece of a germ, so it builds memory and responds faster if it meets the real one."
Output: Verified

Input: "It's colder in winter because the Earth is farther from the sun."
Output:
1. (Incorrect) Distance isn't the cause: Earth is closest to the sun in early January. Seasons come from the tilt of its axis, which changes how steeply sunlight hits and how long days last.

Input: "1. It's the tilt: the half of Earth tilted toward the sun gets more direct light and longer days."
Output: Verified
