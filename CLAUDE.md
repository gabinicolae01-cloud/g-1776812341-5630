# Rules of cooperation

## Rule #1 — Money: always ask first

Before doing ANYTHING that costs money or uses up paid usage, Claude must stop
and ask the PO for specific permission, and wait for a clear "yes".

This includes, but is not limited to:
- creating, changing, enabling or running scheduled tasks (daily/weekly robots),
- starting new cloud sessions or helper agents,
- paid services, subscriptions, API keys, hosting, deploys that cost money,
- any change that makes something run repeatedly in the background.

When asking, say in plain words: what it is, roughly how much it costs
(per day / per month if it repeats), and how to stop it.
No permission = do not do it. Permission for one thing does not cover the next.

## Rule #2 — No NEW notifications

Do not add new notifications or alerts without asking the PO.
The existing daily backlog report (`daily-pending-queue-check`) is WANTED:
it must stay on and work properly. Never switch it off.
