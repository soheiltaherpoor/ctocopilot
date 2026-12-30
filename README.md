# CTO Copilot

Prepare evidence-based technical decisions, team capacity plans and executive technology reports. English and Persian agent skill.

## Quick start

Place the repository in a directory named `ctocopilot` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/ctocopilot.git .agents/skills/ctocopilot
```

Select the skill in your host or use its explicit invocation syntax.

```text
$ctocopilot Prepare a quarterly technology plan for a small team balancing incidents and product delivery.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Mandate | Decision question or executive reporting brief |
| 2 | Evidence | Evidence ledger with period and confidence |
| 3 | Capacity | Capacity ranges and critical capability gaps |
| 4 | Options | Options table with recommended path and counterarguments |
| 5 | Decision | Leadership memo and measurable follow-up plan |

### Example decision

A four-person team with 20 working days per person has 80 gross days. Reserving 20 for support and 8 for leave leaves 52 before role bottlenecks.

**Acceptance check** — A 60-day roadmap requires at least eight days of deferral, reduced scope or added capacity under those assumptions.

Do not invent business impact, employee performance or financial outcomes from activity counts.

## Offline utility

Calculate net days and delivery gap separately per role. Avoid counting leave twice when gross figures are already adjusted.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "roles": [
    {
      "id": "engineering",
      "gross_days": 80,
      "leave": 8,
      "support": 20,
      "planned": 60
    }
  ]
}
```

Expected result

```json
{
  "engineering": {
    "available": 52,
    "gap": 8
  }
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$costguard`](https://github.com/soheiltaherpoor/costguard) · [`$roadmapper`](https://github.com/soheiltaherpoor/roadmapper) · [`$repomind`](https://github.com/soheiltaherpoor/repomind). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
