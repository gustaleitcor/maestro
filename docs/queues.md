# The queues

`sched` holds the model, and everything else carries it out or shows it.
There are three queues, and a policy for each:

1. The user queue. Each user's waiting lines, in the order the user policy
   gives them. The first of them with a machine it may run on that has room
   in its queue is the user's head.
2. The dispatcher queue. The heads, at most one for each user who has lines
   waiting, and nothing else. It is not filled from the user queues and has no size
   of its own: when a user's head goes to a machine, their next line is
   their head. Each group has a dispatcher queue of its own, made of the
   heads of its users, and groups take turns. In a group's turn the
   dispatcher policy picks one head, which goes to a machine drawn among
   those that would hold it and have room in their queue.
3. The machine queue. The lines given to a machine that wait for room on it,
   at most `depth` of them. The machine policy picks which starts.

So a line is `queued` in its user's queue (as its head or behind it),
`assigned` in a machine's queue, then `starting` and `running`. Being a head
is worked out on every tick from the user policy and is never stored: with
LCFS or PQ a newer line can take the head's place.

A line whose machines are all full, or that none would hold even empty, is
passed over in that step and keeps its place. Were it the head, it would
hold back its user's other lines, which could go to machines with room. The
cost is that a line few machines may run may wait longer, since its user's
other lines pass it. The dispatcher looks only at which machines may run a
line and which have room in their queues. Cores and memory free count only
when a machine starts a line.

After a step no line is left with a machine with room, so there are no heads
to count. The heads shown are the users with lines queued: how many compete
for the next place that opens.

A user's share counts their lines assigned, starting and
running, for the measures of what users hold now (`drf` and `asset`).
The measures of what they used count each line's core-seconds and
megabyte-seconds instead: `decay` weighs each moment by half every
`half_life_hours`, and `window` counts every moment of the last
`window_hours` the same and nothing before. Both take the hours kept in
`user_usage` and the lines running, from when they started to now. To that
they add what the user's lines assigned, starting and running will use until
the next step, `tick_seconds` at the latest. Without it a line given would
count for nothing until it ran, and one user could be given place after
place in the same step. The share shown counts it too.

In the score, a line's cores and memory are each divided by what every
machine has for lines, summed: capacity less what is kept back, over the
machines orq knows and can reach. That is the total users' shares are
taken over too. Best-fit and Tetris divide by the one machine they fit a line
into.
