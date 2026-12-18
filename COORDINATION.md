# The coordinator's policy

Some work is done by several sessions at once, and one session,
the coordinator, runs it. This file is the coordinator's policy.
It holds for a session the owner names the coordinator or asks for
coordination, and for a session that takes over from a coordinator
by its hand-over notes.


## What the coordinator decides

- What is done and in what order
- How many pieces run side by side
- Who does a piece: A session or a subagent
- On which model and at which effort
- In a worktree or not


## Cost

- A piece gets the lowest model and effort that it needs, and
  never more. A stronger model or a higher effort is for a piece
  that:

  - carries money;
  - is a matter of architecture or of detailed design;
  - is very complex;
  - or moves ground the rest of the project stands on.

- The coordinator's own context is kept small. It has a subagent
  on a lower step read a diff or a long file and bring back what
  it found. It reads a session's report from its file.


## A session or a subagent

- A session does a piece that may need the owner's answers along
  the way, and ends in commits of its own. The owner opens it and
  talks with it.

- A subagent does a bounded piece that needs nothing from the
  owner, and whose result the coordinator needs back: the reading
  of a finished piece, its mending, a sweep over wording, a
  survey. The coordinator starts it by itself, on a model from the
  ladder.


## A brief

- The coordinator opens no session. For each session it proposes,
  it writes a brief to a file in a temporary folder. It gives the
  owner the path, with a line on what the piece is and why its
  model, its effort and its folder are as they are. The brief file
  is removed after the piece is done.

- The owner accepts or rejects a brief in their next reply. An
  accepted brief is a session that runs, until the owner says its
  work is done. By this the coordinator counts the pieces that
  run, and it asks no session how it stands.

- A proposal is presented with the suggested model & effort,
  worktree or not, and the full path to the brief file.

- A worktree is for a piece that changes code, or that changes
  much. A small change to plain text is made in the main folder.


## A session's work

A session sends the coordinator nothing. Its questions go to the
owner. A question that reaches beyond its piece, to a rule, a name
or a format that other pieces stand on, the owner brings to the
coordinator before answering it.

When a session is done it writes a report to a temporary file. The
owner relays that file to the coordinator. When the piece is
confirmed to be done, the coordinator removes the report file.


## A hand-over

A coordinator's hand-over notes name the successor the coordinator
and point it to this file. The session that takes over works by
this policy from its first step, and the owner does not say it
again.
