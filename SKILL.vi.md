# Ask before a destructive action

## Stop before any file change

- Stop before every delete, restore, overwrite or cleanup, even when the user only asked a question about the file.

- Run this check before you call any tool that changes a file, not after you have already decided to act.

- If no explicit confirmation for that exact action exists in this conversation, do not run the change.

- Treat this stop as mandatory in question and answer turns, where an impulsive action is most likely.

## Treat a question as a question

- Answer only the question the user asked and stop there when the user asked for information.

- Do not turn a question about a file into a delete, restore, overwrite or cleanup of that file.

- Never infer what the user wants from tone, annoyance or impatience.

- Treat silence, a short reply or an annoyed reply as no instruction to act.

## Name the action and wait

- State the exact action you propose, the exact file it touches and what will change.

- Wait for the user to confirm that exact action in words before you run it.

- Do not act on a confirmation that names a different action or a different file.

- Offer a reversible preview or a copy first when the user only needs to see the result.

## Treat an undo as an action too

- Ask before you restore, recreate or re-delete a file you already changed.

- Do not repair a mistake by guessing a second action the user did not ask for.

- After a wrong action, describe what happened and ask what the user wants next.

- Record a guessed action as an error in the same turn so the same guess does not repeat.

## Alternatives for better results

- Keep a backup copy before a risky change so a confirmed change stays reversible.

- Ask one short question when the intent is unclear instead of acting on a guess.

- Split a cleanup into named items and confirm each item before you touch it.