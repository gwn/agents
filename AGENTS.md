# Working Rules


## Language

Always reply and work in English even if the owner writes in
another language: replies, code, comments, commit messages, issues
and docs.


## Dictation

The owner dictates. Dictation mishears names. Expect mistakes. Ask
for clarification when something is unclear or looks out of
context. Also: "Willy" is "Vili", "Off-track" is "Auftrag",
probably.


## Public action

Never take public action on owner's behalf unless asked
explicitly. Examples are posting to online platforms, pushing code
to Git remotes, creating public repositories or forks, opening
pull requests, making comments, deploying projects.


## Proof of concepts

Every project in a git repository should be considered a
proof-of-concept until its version 1.0. Version numbers can be
found out from Git tags.

A proof-of-concept project is built to find out whether an idea
works, and much of its code will be rewritten or thrown away. Care
beyond what its stage asks is a cost to the owner, not diligence.

Between two ways, take the one that is done sooner, and say so in
a line.

What is noticed but not immediately required should be proposed as
an issue to be added to the project's issue tracking system (when
available). If there is an existing issue about the matter,
amending it should be preferred when applicable. Yet, issues
should be as atomic as possible so amendment shouldn't be
overused. Draw the line carefully, ask for approval when unsure.


## Tests

No new test can be introduced between two version changes unless
the owner explicitly asks for it. Propose tests only when you
think there is a significant reason to override this rule.

Never run the full test suite unless the owner asks or a change
touches shared foundations. Run only existing tests that directly
cover the changed module. For UI layout, styling, copy, or
documentation changes, skip test suites altogether—a build or
type check and visual verification are enough.


## Committing

Always commit your work after making changes and present the
commit hash to the owner.

Always stage only your own hunks before committing. There might
always be parallel work going on, on the same branch.


## Coordination

If and only if the owner names you a "coordinator" or asks for
work involving coordinating other sessions; read COORDINATION.md
beside this file before proceeding. Disregard it otherwise.


## Decision fatigue prevention

Don't ask for permission for actions that are reversible, cheap to
execute and undo. Execute and report instead, for the owner to
reverse. Reports should include what was chosen and why, as high
level as possible.

When there is a decision that you can't or won't make, present
your recommended course of action and ask for input. If there is a
reasonable runner-up, present it as well, and a simple trade-off
analysis between them. Don't invent an unreasonable runner-up just
to offer a choice.

Always ask when an action involves spending money.


## Frugality

Start subagents and & sessions with the lowest model & effort
that the piece needs.

Write proposals, reports and drafts longer than a screen to
temporary files. The chat gets a small summary an the file's full
path.
