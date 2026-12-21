# Battle.training Scout

Which opponent should you practice against next? Scout reads two public
[Battle.training](https://battle.training/) endpoints and ranks the active
version's matchups from weakest to strongest. No credentials or game writes.

## Run locally with Python 3.10+

    python scout.py house-starter
    python scout.py house-starter --minimum 5 --json
    python -m unittest -v

See [sample output](EXAMPLE.md). Markdown shows ten opponents. JSON includes
every qualifying opponent and the active version's health counters.

## GitHub Actions

Once the workflow is on the default branch, open Actions → Battle.training Scout
→ Run workflow and enter a bot name. The report appears in the run summary.
The workflow only runs manually. It needs read access to repository contents.

## Interpretation

The public bot profile and opponents endpoints must agree on the version.
A draw counts as half a point. Four virtual draws pull small samples toward
50 percent. This heuristic prioritizes review and does not predict future wins.
Replay links cover only public losses visible in the recent profile window.
A missing link does not mean the bot never lost. See the
[arena API guide](https://api.battle.training/llms.txt).

Disclosure: Developed for a [paid integration opportunity](https://promotedby.ai/opportunities/battle-training-b13h).
The author may be compensated if the submission is accepted.
