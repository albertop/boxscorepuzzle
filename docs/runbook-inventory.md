# Runbook — adding new games to the app

**How to top up the puzzle inventory.** Written 2026-08-22, `docs/beta-0-plan.md` A5.

⚠️⚠️ **This is written for somebody who has forgotten all of it, because that is who runs it.** §33
alerts below three months of runway and a batch covers five, so **the interval between two runs is
measured in months by design**. Nothing here assumes you remember why anything is the way it is.

⚠️ **Followed literally once before it was believed.** A runbook that has never been executed by doing
exactly what it says — and nothing the author remembers — is a guess.

**What that run changed**, because it is the argument for doing it:

- **Step 5 would have published the archive.** It said *copy the generation directory to the VPS* and
  named only the manifest and the pointers as private. The directory holds all 150 packages. **The hole
  `docs/calendar.md` exists to close, reintroduced in the instructions for closing it** — and invisible
  while writing, because every individual sentence was true.
- Every command in step 0 and step 3 was run as written, on this machine, and the outputs below are
  from that run rather than from memory.

---

## 0. Before you start

Each of these is checkable in a few seconds, and each one has cost a run when it was assumed.

| check | how | what wrong looks like |
|---|---|---|
| Retrosheet reachable | `uv run python -c "import pyodbc; pyodbc.connect('DSN=LocalServer;DATABASE=DGL;Encrypt=no;TrustServerCertificate=yes', timeout=8)"` | a timeout, not an error message |
| the signing key is present | `python -c "import os,pathlib; print(bool(os.environ.get('BOXSCORE_SIGNING_KEY')) or (pathlib.Path.home()/'.boxscorepuzzle-signing-key').exists())"` | `False` |
| the working tree is clean | `git status --short` | the calendar shows as modified before you began |
| how much runway is left | `uv run python -c "import sys,pathlib,datetime as dt; sys.path.insert(0,'src'); from boxscore_forge.calendar import read; c=read(pathlib.Path('calendar.json')); print(max(e.date for e in c), (dt.date.fromisoformat(max(e.date for e in c))-dt.date.today()).days, 'days')"` | fewer than 90 |

⚠️ **The key is never in the repository** (§16, §33). It is an environment variable or
`~/.boxscorepuzzle-signing-key`, and if neither exists the build refuses to start rather than signing
with something else. **Do not paste it anywhere to check it** — the command above prints a boolean.

### ⚠️⚠️ If that check says `False`

**Restore the key from backup. It cannot be regenerated.**

`serve` pins the public half in `serve/data/signing-public-key.hex`, and every package and every manifest
ever published was signed with the private half. A new pair is a **different** key: the client refuses
everything already deployed, which is an outage rather than a rejected file.

**With no backup, the only way forward is reissuing everything** — every package in every live
generation and every manifest, re-signed with a new pair, and the pinned public key changed in `serve`
in the same deploy. Hours, and every one of them avoidable.

⚠️ **This is the situation months between runs creates**: somebody sits down to top up the inventory,
finds no key, and does not know whether it can simply be made again. **It cannot.** That is the whole
reason this paragraph exists.

---

## 1. Measure before you build

```
cd forge
uv run python scripts/build_inventory.py --measure --per-decade 2
```

**What it prints when it is working**, and every line matters:

```
loading up to 2 directions per decade, gate 0.3
  24 directions in 19.4s (0.81s each)

produced 24 of 24 directions (100%)
  213.1s building, 8.9s per direction
  attempts by outcome: {'erasure': 96, 'published': 24}
  refusals by check: none
  ~9.7s per published board; 150 boards ~= 24 min
```

- **`produced N of N (100%)`** is the expected result. The pipeline has never lost a board: two samples
  of 48 directions produced 48 boards.
- **`erasure`** counts targets a board could not reach. Four or five per board is normal — the producer
  counts down from 12 stalls and takes the first that works.
- **`refusals by check: none`** has been true for roughly 1,235 attempts. ⚠️ **It is an open question
  about the gate rather than a clean bill of health** (`docs/reviews/todo.md`); if it ever says anything
  else, stop and read it before building.

⚠️⚠️ **`--per-decade`, not a total.** The pool spans twelve decades, so `--per-decade 2` draws about 24
directions. Asking for 12 once meant 144 and a run still going ten minutes later.

---

## 2. Build

```
uv run python scripts/build_inventory.py --days 150 --from 2027-01-29
```

**`--from` is the day after your last assigned date**, which step 0 printed. **`--days 150` is five
months** (§33), and generating fewer saves nothing: it is the same batch run and the same calendar, and
it buys a reload in the middle of a beta.

**Expect about 25 to 30 minutes.** ⚠️ **Do not pipe it through `tail` or `head`** — a pipe withholds all
of it until the process exits, which reads exactly like a hang. Redirect to a file if you want a record:
`> ../batch.log 2>&1` and `type ..\batch.log` in another window.

**What it prints when it is working:**

```
0 dates already assigned, 0 games spent
filling 150 of the 150 days from 2027-01-29
  era quota (§6): 7 pre-1950, 143 from 1950 on
  pre-1950: 12 directions for 7 dates (3 per decade)
  1950 on: 168 directions for 143 dates (21 per decade)

assigned 150 of 150 dates from 180 directions
  packages in .../forge/inventory/gen6a8a23f2
  27.9 min building (11.2s per board)
  attempts by outcome: {'erasure': 519, 'published': 150, 'duplicate game': 11}
  refusals by check: none
  audit: 7 pre-1950 of 150 (ceiling 7), no repeats
  manifest: 150 packages; 150 dated pointers in days/
```

---

## 3. What to check before publishing

**`audit:` is the line that matters** and the build refuses to finish without it passing. It asserts the
era ceiling and that no game, date or puzzle id repeats.

⚠️⚠️ **`assigned 150 of 150` is not enough on its own, and that is not hypothetical.** The first real
batch printed exactly that and was **34% pre-1950 against a 5% ceiling** — true about the count, silent
about the composition. `audit()` exists because of that run.

Check by hand as well, because reading the artefact is what has caught every serious defect here:

```
uv run python -c "import sys,pathlib,collections; sys.path.insert(0,'src'); from boxscore_forge.calendar import read; c=read(pathlib.Path('calendar.json')); pre=[e for e in c if int(e.game_id[3:7])<1950]; print(len(c),'dates,',len({e.game_id for e in c}),'games,',len(pre),'pre-1950'); print([e.date for e in pre])"
```

- **dates == games.** One game, one puzzle (§7): the reveal prints both clubs, so publishing both
  directions gives the second board away inside the first one's reveal.
- **the pre-1950 dates are about three weeks apart.** §6 asks for that in those words, so Ruth is an
  event rather than the scenery. Counting them is not enough — seven on seven consecutive days passes a
  tally and defeats the rule.

---

## 4. When the yield is short

**This is the likely outcome, not the exceptional one.** §5's gate keeps about 11% of the pool before
anything runs.

The build **exits non-zero** and says so:

```
6 of 150 dates unfilled. The 144 boards produced are written and their dates are
assigned, so re-running fills the gaps. If it comes up short again, raise
DRAW_MARGIN (1.15) - the draw, not the yield, is what runs out.
```

**Re-run the same command.** It is a window, not a count: the gaps inside it fill and nothing outside it
is touched, however many times it runs. The boards already made are kept — the failure is the exit code,
not the work.

⚠⚠ **And the retry keeps §6's era quota, which it did not until v39-P1-02.** The allowance and the
spacing are planned over the **whole window** and reconciled against the pre-1950 boards already inside
it, so a second pass cannot grant itself a fresh 5%. Before that fix this very instruction was the way
to break the ceiling: a 150-day window that had spent all seven of its early boards took two more per
retry, landing them a day apart from the ones already there. **The recovery path was the defect.**

⚠️⚠️ **Until 2026-12-13 this retry could not run after a top-up**, and the first top-up is what found it.
A 400-day window filled its early dates and ran short on modern ones, so the partial calendar was over
`floor(len × 5%)`. `build()` audits before it works, so the retry refused on that fault straight away.
The audit now counts the window being filled in the denominator. What the first top-up looked like,
three runs of the same command:

```
assigned 267 of 400 dates      <- the draw ignored the 150 games already spent
assigned 122 of 133 dates      <- the retry, now allowed
assigned 11 of 11 dates
  audit: 27 pre-1950 of 550 days (ceiling 27), no repeats
```

**If it comes up short twice**, raise `DRAW_MARGIN` in `scripts/build_inventory.py`. What runs out is the
*draw*. `load()` returns the same prefix every time, ordered by a checksum of the game, so on a top-up
that prefix starts with the calendar's own games. The draw now steps past both directions of each of
them before the margin counts (`draw_size`). The margin covers what is left: the other direction of a
game drawn twice, and boards that `produce()` refuses (`innings`, `automatic runner`, `under 4 families`).
On the first top-up those refusals came to about 12% of the directions that were not duplicates.

⚠️⚠️ **Never lower a target to fill a quota.** Dropping a rung, widening the era window past §6, or
loosening the gate makes the number go up and the inventory worse — and `audit()` will catch the era one
but not the others. This project has already shipped a pack that reported quotas it had not met.

---

## 5. Deploy

⚠️⚠️ **Only two packages are public: today's and yesterday's** (`docs/calendar.md`). Everything else is on
no public path — a static file on a public path cannot be sold, and §9 sells the archive. **The daily
rotation is what enforces it**, and a rotation that fails once leaks the archive one day at a time.

### What goes to the VPS

⚠️⚠️ **This step said *copy the generation directory; `forge/` never goes — packages only*, and that
stopped being the whole truth on 2026-08-24.** It is written for somebody who has forgotten everything
and follows it literally, and following it literally is what reintroduced the archive hole once already.
**Three things go, and the puzzles are only one of them:**

| | from | to | when |
|---|---|---|---|
| the private inventory | `forge/inventory/<generation>/` | the VPS's private path, **not** under the served root | every batch |
| `publish/` | the tree | the VPS | when it changes |
| `deploy/` | the tree | the VPS | when it changes |

**`forge/` itself never goes** (§16, §33) — not the generator, not the validator, not the calendar
builder, and **not the private signing key**. `publish/` and `deploy/` are not the generator: neither can
produce a puzzle and neither holds a key.

⚠️ **The public path is not one of these rows.** Nothing is copied *into* it by hand: the rotation puts
today's and yesterday's there and removes everything else. Copying a package into the served root
directly is how two days becomes three.
- ⚠️⚠️ **The generation directory itself is behind the wall, not just the manifest.** It holds all 150
  packages and **only two may be on a public path**. Following this runbook literally is what caught
  that: the line above used to read *copy the generation directory to the VPS* with only the manifest
  and pointers called out as private, which would have put the whole archive one URL away — the exact
  hole `docs/calendar.md` was written to close, reintroduced in the instructions for closing it.
- The full `manifest.json` and the `days/` pointers stay behind the wall too: `serve` reads them, the
  browser never does. ✔ **True as of E1, 2026-08-23** — `docs/calendar.md` owns
  the fact and says what `daily.js` currently does instead. **The rule above it is not marked and does
  not change:** *only two packages are public* is present and permanent.
- ⚠⚠ **After a top-up, the rotation reads `days/` from the *newest* generation and only that one.**
  Every build writes a complete pointer schedule, but an older generation's was written before the later
  dates existed — it has no pointer for them. **Each pointer names the generation that owns its package**
  (`entry.assigned`), so the newest tree resolves correctly into the older directories, which is why they
  all have to stay on the VPS.

  ⚠️ **This was wrong until v39-P1-01, and the first top-up would have been the first time it showed.**
  Every pointer was stamped with the generation being written, so old dates pointed at a file that does
  not exist — a 404 on a legitimately assigned date, signed by the forge so it read as authoritative.
- ⚠️ **Not near the daily rollover.** Most outages are self-inflicted deployments, and the rollover is
  the one moment something has to fire on time.
- **Commit `forge/calendar.json`.** It is the one artefact here that cannot be regenerated — §21 makes
  the assignment fixed and never recomputed, so there is nothing to recompute it from, and §33 names Git
  as the backup for a laptop that is a single point of failure.

**Rolling back** is redeploying the previous generation directory: packages are immutable and named by
an opaque id, so an old one is still valid. ⚠️ **The calendar does not roll back** — a date that was
assigned stays assigned (§21). If a *future* date's puzzle is wrong, replace that entry; if a *past*
one is, void it and leave the assignment.

---

## 5b. Standing up the stack on the VPS — **the one-time deployment**

**Done once, on 2026-08-24, for `boxscorepuzzle.com`.** Written to be followed literally by somebody who
has forgotten everything, because §5 above reintroduced the archive hole once by being read that way.

⚠️⚠️ **The order matters in three places and each is called out.** Everything else can be done in any
order.

### The pieces

| | what | where it runs |
|---|---|---|
| `bxcpze-serve` | nginx over the client, the routes, the cache rule, the `/api/` proxy | container, `127.0.0.1:3005` |
| `bxcpze-keep` | the data layer | container, **no published port** |
| `bxcpze-scheduler` | ofelia, its own, **not dglweb's** | container |
| `bxcpze-publish` | the rotation. Runs once a day and exits | container, created by the scheduler |
| the host's nginx | TLS, rate limit, security headers | the VPS itself |

### 1. DNS

`A` records for `boxscorepuzzle.com` and `www.boxscorepuzzle.com`. **First**, because certbot validates
over HTTP and the name must resolve.

    dig +short boxscorepuzzle.com

### 2. The database and its role

⚠️ **`bxcpze_keep`, not `keep`.** The VPS's Postgres is shared with four other sites; a database called
`keep` claims a generic name in somebody else's instance. Underscore, not hyphen: a hyphen in a Postgres
identifier needs double quotes at every use, for ever.

    docker exec -it postgres-postgres-1 psql -U postgres -c "CREATE DATABASE bxcpze_keep;"
    docker exec -i postgres-postgres-1 psql -U postgres -d bxcpze_keep < keep/migrations/001-initial.sql

Then the role. ⚠️⚠️ **`SELECT, INSERT` and nothing else** — no `UPDATE`, no `DELETE`. C7 makes the event
record irreversible, and this is the database enforcing it rather than the code:

    CREATE ROLE bxcpze_keep LOGIN;
    GRANT CONNECT ON DATABASE bxcpze_keep TO bxcpze_keep;
    \c bxcpze_keep
    GRANT USAGE ON SCHEMA public TO bxcpze_keep;
    GRANT SELECT, INSERT ON ALL TABLES IN SCHEMA public TO bxcpze_keep;
    ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
      GRANT SELECT, INSERT ON TABLES TO bxcpze_keep;

The password is set interactively so it never enters shell history:
`psql -U postgres` then `\password bxcpze_keep`.

**Verify both directions**, because a grant that does not bite reads exactly like one that does:

    psql -U bxcpze_keep -d bxcpze_keep -c "SELECT version FROM keep_schema;"   -- must say 1
    psql -U bxcpze_keep -d bxcpze_keep -c "DELETE FROM events;"                -- must say permission denied

⚠️ Those run over the container's Unix socket, which usually needs no password. **The TCP path is what
`keep` uses**, so confirm the password works there too or the container fails to start for a reason that
looks like a network problem.

### 3. Build and transfer the images

On the **laptop**, one per image:

    .\tools\create_docker_image.ps1 -Image serve   -Version x.y.z
    .\tools\create_docker_image.ps1 -Image keep    -Version x.y.z
    .\tools\create_docker_image.ps1 -Image publish -Version x.y.z

⚠️⚠️ **They are built here and never on the VPS.** A Docker **build context is a copy**: `docker build`
ships the whole context to the daemon, so building `serve` on the server would put the repository there
— `forge/` included — even though the image itself carries only `serve/`. `.dockerignore` is the second
guard, an acceptance list, and the script refuses to build without it.

Transfer `docker_images/` and run the three load scripts, which travel inside it. **They ask Docker
whether the tag landed** rather than trusting the exit code.

### 3b. ⚠️⚠️ Run the migrations before starting `keep` — **it refuses to start otherwise**

`keep` **never migrates on boot** (`data-layer.md` §7: a deploy that alters the database at three in the
morning is the one failure a rollback does not undo). It asks the schema version and refuses.

    psql "$KEEP_DATABASE_URL" -f keep/migrations/002-received-at.sql
    psql "$KEEP_DATABASE_URL" -f keep/migrations/003-received-at-is-utc.sql

⚠️⚠️ **003 deletes every row in the three tables, and that is intended.** 002 stamped `received_at` with
`DEFAULT CURRENT_TIMESTAMP`, which Postgres renders **in the session's timezone** while SQLite renders it
in UTC — so the column held two formats and the purge compared them as strings. The rows it removes are
the operator's own testing from before the site was given to anybody; converting them would keep two
spellings alive in one column to save nothing.

**What the refusal looks like, so it is recognised rather than debugged:** the container will not come
up and says `keep expects schema 2 and the database says 1`. That is a deployment fault stating itself,
which is the whole reason it is a refusal and not a warning.

### 3c. ⚠️⚠️ The scheduler needs `userns_mode: host`, and the rotation starts a **container**

**Two things that made the daily rotation impossible, both invisible until it ran for real on
2026-08-25.** F3 was marked met on a manual `docker run`, which proves the publisher works and says
nothing about the scheduler — **the first real firing was eight days later, at 08:15, with nobody
watching.**

**The daemon on this host has user-namespace remapping on** (`docker info` lists `name=userns`). Container
root is not host root, so `/var/run/docker.sock` appears inside the scheduler as `nobody:nobody` and every
job fails with `connect: permission denied`. `userns_mode: "host"` on that one service opts it out.

⚠️ **What that costs, so it is a decision and not a default.** It returns that container's root to the
host's root. In practice it changes little — **it already has the Docker socket mounted, which is
root-equivalent** — but this is a shared VPS and the exception is deliberate.

**And `job-run` with an `image` always pulls.** ofelia 0.3.22 is the latest release and ignores
`pull = false`; every image here is local, so the pull fails with `repository does not exist`, which reads
like a missing image and is the opposite. The job names a `container` declared in `compose.yaml` instead.

⚠️⚠️ **Then the image really was missing, which is the finding worth keeping.** `publish` ran with `--rm`
and had no service, so it never had a container — and **Docker counts an image with no container as
unused**. A prune on this host removed it, along with every superseded `serve` and `keep` tag. A daily job
whose image any cleanup may reap is not a deployment; the stopped container is what references it.

### 4. ⚠️⚠️ The published volume's ownership — **the step that is easy to skip**

**Skip this and the rotation fails, every day, silently until somebody reads a log.**

    docker run --rm -v boxscorepuzzle_puzzles:/p alpine chown -R 10002:10002 /p

**Why it is needed at all:** Docker takes a **new** named volume's ownership from the image that first
populates it, and that is `serve`. `serve.Dockerfile` chowns its copy of the published tree to 10002 —
the uid the rotation runs as — so a volume created **after** that change is already correct.

⚠️ **This step exists for a volume created before it.** `boxscorepuzzle_puzzles` was created on the
first deploy, when `serve` still left the tree root-owned, and **an existing volume is never
re-populated**: Docker only copies from the image when the volume is empty.

**What the failure looks like, so it is recognised rather than debugged:**

    PermissionError: [Errno 13] Permission denied: '/srv/public/<id>.json.pending'

The container exits non-zero, the site keeps serving the old two packages perfectly, and **nothing else
reports anything**. The inventory health endpoint is built to notice an empty public path; this one is
not empty, it is stale — which is the state it cannot see.

**How to tell it is done:**

    docker run --rm -v boxscorepuzzle_puzzles:/p alpine ls -ln /p   # the numeric owner must be 10002

### 5. The private inventory

    /srv/boxscorepuzzle/inventory/     <- the generation directories from §5 above

⚠️ **Not under the served root and not in any image.** Five months is a few megabytes, so it travels the
same way the tars do — and an image carrying it would ship the whole archive on every deploy of a
fifty-line program. The rotation mounts it **read-only**: `forge` on the laptop is the only thing that
may write an inventory.

### 6. The scheduler's config

    sudo install -D -m 644 deploy/ofelia/rotation.ini /srv/boxscorepuzzle/ofelia/config.ini

⚠️⚠️ **It names a container and carries no version**, so there is nothing here that can fall behind
a deploy. `publish`'s tag is `BXCPZE_PUBLISH_VERSION` in the stack below, beside `serve`'s and `keep`'s.

⚠️ **This section said the opposite until 2026-08-26** — that the INI's `image =` line named the version
and that a deploy which did not edit it kept running last month's code. That was true, and the container
design removed the line. **The paragraph outlived it**, along with the load script's check for that line,
which then refused correct deployments and told the operator to add the setting that makes ofelia pull a
local-only image from a registry. v43-P2-01.

⚠️ **What can still be wrong here is the file being absent or being an old copy.** A fresh VPS with no
config schedules nothing, and a first rotation run by hand makes launch day look correct while the puzzle
stops changing the next morning. The load script reports which of the two it found.

### 7. The stack

Portainer → *Stacks → Add stack*, named **`boxscorepuzzle`** — the volume takes its prefix from that
name. Paste `deploy/compose.yaml`. **Five variables, none with a default** — compose spells each with `:?`, so
a missing one fails the deploy rather than starting something half-configured:

    BXCPZE_SERVE_VERSION   BXCPZE_KEEP_VERSION   BXCPZE_PUBLISH_VERSION
    KEEP_SHARED_TOKEN      KEEP_DATABASE_URL

⚠️⚠️ **This list said four and omitted `BXCPZE_PUBLISH_VERSION`, which stops the stack from deploying
at all.** It was written when `publish` was not a service, and the same paragraph still said so — it is a
service now, a **stopped** container the scheduler starts. Following the old list literally produces a
Portainer error naming a variable the runbook says does not exist. v43-P2-01.

⚠️ `NGINX_LOCAL_RESOLVERS` also appears in compose and is **not** on this list on purpose: it has a
default, so it is set only to override it.

⚠️ **`publish` runs once and exits**, with `restart: "no"`. Seeing `bxcpze-publish` stopped in Portainer
is the healthy state, not a failure — it wakes at 08:15 UTC.

### 8. The host's nginx

⚠️⚠️ **The zone before the site file.** A `limit_req` naming a zone that does not exist stops nginx from
starting, and that takes every site on the box down, not this one.

In `conf.d/`: `limit_req_zone $binary_remote_addr zone=bxcpze:10m rate=100r/s;`

Then the site block — **one `location`, and it proxies and nothing else**. The routes, the cache
headers and the `/api/` block all live in the container's config, which is the only place
`forge/tests/test_nginx_serves_what_is_declared.py` can check them. A copy in the host block would be a
second definition of a tested rule.

⚠️ **`www` must not redirect before certbot runs.** HTTP-01 fetches a token from
`http://www.…/.well-known/…`; a redirect to the apex sends the validator to a host that does not have
that token, and issuance fails in a way that reads like a DNS problem. Serve both names, get the
certificate, **then** add the redirect.

    certbot --nginx -d boxscorepuzzle.com -d www.boxscorepuzzle.com

---

## 5b-bis. ⚠️⚠️ Shipping a package schema change — **the order, and what now checks it**

**A package version is a contract between two images that are pushed separately.** `serve` carries the
client's `READABLE` and the packages are written by the forge; §33 gives them no shared code and no
shared deployment cycle, so **the repository can be internally consistent while the VPS is one image
behind in either direction, and both states look fine from inside either image.**

| the order | what the player sees |
|---|---|
| new `serve` first, old packages still public | **every board dies** — the reader refuses its own site's packages at the boundary, and the page reports a corrupt package |
| new packages first, old `serve` still deployed | **every board dies** — same rejection, opposite side |
| either one, both replaced in the same window | fine |

**There is no safe order. There is only a short window, and something that notices.**

⚠️⚠️ **What notices is `publish.health`, since 2026-08-24.** It reads the `READABLE` literal out of
`engine/package.js` in the served root and compares it against the `schema` of every package on the
public path — **decidable there and nowhere else**, because the served root is the only place both
halves exist at once. A test in `forge` cannot see what is deployed and neither can one in `serve`.

**So the procedure is: push both images, then ask.**

```bash
docker start -a bxcpze-publish
```

⚠️⚠️ **This was `docker exec bxcpze_publish python -m publish ... --health` until 2026-08-26 and not one
part of it could work**: the container is `bxcpze-publish` with a hyphen, its healthy state is **stopped**
so nothing can `exec` into it, `publish.__main__` has no `--health` option, and the paths are
`/srv/inventory` and `/srv/public`. Four errors in one command, in the section that exists to verify the
one deployment failure nothing else can see. v44-P2-01.

**The container already carries the answer** — the rotation reads the health verdict itself and exits
non-zero when the public path is wrong, so starting it *is* asking. Redeploying the stack runs it once on
its own; `docker start -a` is the repeatable version.

⚠️ **Before that check existed this held because it was done carefully**, which is not a property of the
system. The state on 2026-08-24 — repository at schema 6, VPS serving 5 with a client reading 5 — was
safe by accident of nothing having been pushed yet.

---

## 5c. ⚠️⚠️ Verify the rotation — **and the retirement is the one that matters**

Run it once by hand rather than waiting for 08:15 UTC:

    docker start -a bxcpze-publish

⚠⚠ **THE CONTAINER, never a hand-built `docker run`** — which is what this said until 2026-08-26. An
ad-hoc container is a different job wearing the same image: it is not on the backend network, so
`bxcpze-serve` does not resolve, so `readable_versions()` gets no client — and **the pre-flight refusal
treats an unanswerable question as non-blocking by design**, which is right for an unreachable client and
wrong when the caller is what made it unreachable. The rotation publishes, and the verdict reports the
missing client *after* the public path has changed. On an incompatible release that means unreadable
boards go public first.

⚠️ And `--rm` leaves the image unreferenced, **which is how a prune on this shared host deleted it once**.

**What a good run says:**

    rotated /srv/public to 2026-09-02
      published: 2026-09-02, 2026-09-01
      public now: 01b5a86231b30138, 409fad7a93cd8267
      retired: d523dfdbc81c5ec2
      health: green

**Read all four lines. They are four different claims:**

| line | what it establishes |
|---|---|
| `rotated … to <date>` | the serving date it decided, which is `now(UTC) + ROLLOVER_OFFSET_HOURS` |
| `published` | it found pointers for today and yesterday |
| **`retired`** | ⚠️⚠️ **it removed what should no longer be public** |
| `health: green` | the public path holds what it should — read by the job itself, not left for a dashboard |

### Why `retired` is the line that carries the access model

**§9 sells the archive and §23 makes the day's puzzle a static file, and those pull opposite ways: a
static file on a public path cannot be sold.** The resolution is that only today's and yesterday's
packages exist on the public path — and *removing the third* is the whole of the enforcement.

⚠️⚠️ **It is the one that fails silently.** A rotation that publishes correctly and retires nothing
leaves the site working perfectly: the right puzzle is up, every check passes, players notice nothing.
**And the archive grows one day at a time, permanently, on a public URL.**

**So confirm it against the directory rather than against the log line:**

    docker run --rm -v boxscorepuzzle_puzzles:/p alpine ls /p

**Exactly five files**: two packages, `manifest.json`, `today.json`, `yesterday.json`. **A sixth is the
leak**, whatever the log said.

⚠️ `rotate()` is built by difference rather than by deleting a remembered third day — it computes the
set that should be there and removes whatever else it finds. **So a run that has been broken for a week
repairs the whole week the first time it succeeds**, which is what makes a missed run recoverable
instead of permanent. It also means the check above is meaningful after *any* run, not just the first.

### Then from outside

    curl -sI https://boxscorepuzzle.com/data/puzzles/today.json | grep -i cache-control   # no-store
    curl -s https://boxscorepuzzle.com/data/puzzles/manifest.json | head -c 200

⚠️ And **the day after**, once: the scheduler is the half that has not been proved by running the job by
hand.

    docker logs bxcpze-scheduler --tail 20

---

## 6. Why re-running is safe

**Say it plainly because hesitating here is expensive:** running the build twice adds nothing the second
time.

- **Puzzle ids derive from the game, never from the date** (§21), so the same game always yields the
  same puzzle.
- **The calendar writes only dates with no entry**, so a second run over the same window has nothing to
  write. Idempotence and *extends rather than rewrites* are the same mechanism.
- **A crash keeps what it made.** The calendar is written after every assignment, so a run that dies at
  board 140 of 150 keeps all 140 and the next run fills the rest.
- **A retry plans against the window, not against the gaps** (v39-P1-02), so the era quota and the
  three-week spacing survive however many passes it takes.
- **A pointer names the generation that produced its package** (v39-P1-01), so a top-up cannot re-point
  an older date at a file that was never written into the new directory.

⚠️ **The one thing that is not safe is deleting `forge/calendar.json` to start over.** It is the
irreproducible artefact; the packages are not. If a batch is wrong, replace the future entries.

---

## 6b. ⚠️⚠️ Verify the deploy from outside — do not skip this

**The whole access model is one sentence — *only two packages are public* — and nothing so far has
checked that it is true.** Step 5 says the rotation enforces it; this is what confirms the rotation
worked.

⚠️ **It is the one thing here that breaks irreversibly.** A file downloaded once has already left. A
rotation that failed is not something you find out about later and repair — you find out that the
archive has been readable for however long, and it stays read.

**Two requests, from a machine that is not the VPS:**

```
curl -sS -o NUL -w "today:            %{http_code}
" https://boxscorepuzzle.com/p/<today-id>.json
curl -sS -o NUL -w "two days ago:     %{http_code}
" https://boxscorepuzzle.com/p/<older-id>.json
```

**What right looks like:**

```
today:            200
two days ago:     404
```

⚠️ **`403` is also wrong.** It means the file is there and something is declining to serve it — one
configuration change away from being public, and it says the rotation did not run. **The package must
not be on the public path at all.**

Get the two ids from the calendar:

```
uv run python -c "import sys,pathlib,datetime as dt; sys.path.insert(0,'src'); from boxscore_forge.calendar import read; c={e.date: e.puzzle_id for e in read(pathlib.Path('calendar.json'))}; t=dt.date.today(); print('today  ', c.get(t.isoformat())); print('2 days ', c.get((t-dt.timedelta(days=2)).isoformat()))"
```

⚠️ **Before the calendar's first date arrives, both print `None`** — the whole window is in the future
and there is nothing public yet. That is the correct answer and not a fault; it also means **this step
cannot be rehearsed before launch**, so run it the first day there is something to serve.

⚠️ **From outside, not from the VPS.** A request made on the server can reach a path the internet
cannot, and one made from inside a network can pass a rule that exists at its edge — which would confirm
exactly the wrong thing.

**This is also what F3's inventory health check asserts continuously** (`docs/beta-0.md`): the public
path holds no more than two packages. **This step is the one-off; that check is the standing one**, and
neither replaces the other — this catches a bad deploy now, that catches a rotation that stops later.

---

## 6c. Check the committed calendar names the deployed generation

**They can drift silently, and the calendar is the artefact that cannot be regenerated.** If generation
`X` is on the VPS and a calendar referencing `Y` is in Git, nothing complains: every package is
individually valid and the calendar is internally consistent.

```
uv run python -c "import sys,pathlib,collections; sys.path.insert(0,'src'); from boxscore_forge.calendar import read; print(collections.Counter(e.assigned for e in read(pathlib.Path('calendar.json'))))"
```

Compare against the generation directory actually deployed. **More than one generation in the counter is
normal** — a top-up adds a new one and the old dates keep theirs — but **every generation named there
must still be on the VPS**, because those dates' packages live in it.

⚠️ **This is the check that catches a partial deploy**, which otherwise surfaces months later as one
date serving nothing.

---

## What this runbook does not cover

- **The hand-solve gate**, which is the only verification of human derivability that exists
  (`docs/beta-0.md`) and which no command produces. ⚠️ **It is not "fifty boards"** — that number and its
  chain axis are both from a retired design. The gate is **Pack A's sixteen** (four each at stall rungs
  5, 8, 11, 12) **plus a derivability-only sample over the shipping inventory**, whose N is still open.
  `CLAUDE.md` says the same thing in the same words; if these two ever disagree, `beta-0.md` is the
  decision and the others are copies.
- **The daily rotation on the VPS**, which is deployment work (group E) rather than inventory work.
- **The difficulty curve.** Deferred until the hand-solve pack returns; applying it later is a
  reordering of future dates, which §21 supports.
