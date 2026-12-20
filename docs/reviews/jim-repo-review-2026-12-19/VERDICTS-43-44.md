# Verdicts 43-44: Jim's bricks.html pass (Dec 19, 2026)

## Context
Jim's bricks.html pass (assigned Dec 19, 2026) found the file ABSENT at repo head 75eb63a8: HTTP 404 at both the repo root and docs/, and zero live references to bricks.html anywhere in the repo. He audited the historical copy instead: commit 05d32eee (60,352 bytes, 771 lines), added 2026-12-17 and deleted about 4.5 minutes later in commit 89072fe0, where it was replaced by bricks.md.

Privacy scan of the historical copy: CLEAN. No emails, no WGU references, no names, no filesystem paths, no phone numbers.

Counts reconcile: 78 + 25 + 132 + 72 + 148 = 455 bricks, plus 27 attachable components.

Both findings below concern the deleted historical file. Bungo checked whether the same faults live on in bricks.md, the file that replaced it, and in both cases they do. The fixes therefore transfer to bricks.md and are held for the next sync.

## Finding 43 (stale): 455-brick catalog claim with no EA4 banner
The historical file claims: "Every brick in the in-game catalog is listed here: 455 bricks, plus the 27 attachable components." It carries no EA4 or CL18263 banner or caveat, so the EA3 catalog is framed as the current complete catalog.

Bungo verdict: CONFIRMED. The substance is LIVE in bricks.md: staging bricks.md line 684 carries the identical claim ("Every brick in the in-game catalog is listed here: 455 bricks, plus the 27 attachable components. Happy building."), and the file contains no EA4 or CL18263 mention anywhere (zero grep hits).

Fix, held for the next sync: the beginner guide's catalog framing needs the EA4 treatment: present the 455 as the EA3 catalog and note the EA4 (CL18263) additions, consistent with the finding 19 header draft already in SYNC-DRAFTS.md.

## Finding 44 (minor): index.html named as plain text, not a link
The historical file refers to "the main documentation page (index.html)" as plain text rather than a clickable link.

Bungo verdict: CONFIRMED, also live: staging bricks.md line 3 has the same plain-text reference ("that lives in the main documentation page (index.html)").

Fix, held for the next sync: make it a real link to index.html.
