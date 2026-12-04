# conform CLI: quick setup guide

`conform` runs one MCP tool live against Tin (the test environment) as a test user, and tells you pass or fail. Use it to answer "Read worked in Tin?" in the data map.

Run everything from `C:\Paylocity\ai-labs-bets`. No real employee data goes in docs, Jira or the repo.

## Setup (one time)

1. **Have the `apip-krakend-provisioning` repo on the `provisioning` branch.** Clone it to `C:\Paylocity\apip-krakend-provisioning`, then run `git checkout provisioning`. The default `main` branch has only scripts. The API spec files are on `provisioning`. Without them the build fails with "OAS file not found for app code 'AnalyticsApi'". Never edit this repo.
2. **Have the `Mcp:Idp:*` user-secrets** (token URL, client id, secret, scope). The live run needs them. If it complains, ask Scott or Isaac.

## Run it

**1. Build the registry** (once, and after any change):
```
dotnet run --project Api/AiLabsBetsApi.McpPoc.Cli
```

**2. Dry run** (plan only, calls nothing):
```
dotnet run --project Api/AiLabsBetsApi.McpPoc.Cli -- conform --domain learning --tool learning-get_training_assignments --case employee --dry-run
```
Check it lists your case and the identity `default`.

**3. Live run** (reads only, so never add `--include-writes`):
```
dotnet run --project Api/AiLabsBetsApi.McpPoc.Cli -- conform --domain learning --tool learning-get_training_assignments --case employee
```

**4. Read the result:** open `Api/AiLabsBetsApi/Features/McpPoc/Registry/.artifacts/conformance/learning/results.json`. Check `summary` first, then `failures[]`.

**5. Record it** in the data map: Yes or No, the date, and what you saw.

## Options

| Option | Meaning |
|---|---|
| `--domain` | Required. The tool group, for example `learning`. |
| `--tool` | Use the **full name with the prefix**, like `learning-get_training_assignments`. The bare name matched nothing. |
| `--case` | Part of a case file name, for example `employee`. |
| `--dry-run` | Plan only. |

## Reading results

| You see | Meaning |
|---|---|
| `pass` | The read worked. Write "Yes". |
| 401 or 403 | A rights finding. Write "No" and the rights needed. |
| `result-empty` | The call worked, but the test user has no data. |
| Warning "100 total record(s)" | More than one page. Paging is needed. |

A pass saves no response body, because `bodies/` is only written for failing or yellow cases. To see the real rows, ask Scott or Isaac.

## Common problems

| Problem | Fix |
|---|---|
| `OAS file not found for app code ...` | Clone `apip-krakend-provisioning` and `git checkout provisioning`. |
| `No cases matched --tool/--case filters` | Use the full tool name, and check the case text. |
| Credentials or token error | Ask Scott or Isaac for the `Mcp:Idp:*` secrets. |
| The `default` user has no useful data | Service Bureau for Tin: search companies with `LMSFull` and impersonate an admin. Or ask in `#ask-lms`. |

## Existing vs local (always note this)

| Item | Status |
|---|---|
| `coreHr-find_people` (views supervisors, hierarchy, search, roster) | Existing curated tool |
| `learning-get_training_assignments`, `performanceManagement-get_journals` | Existing curated tools |
| Ratings, ratingScales, upcomingReviews, journal templates and filters | No curated tool. Called through a temporary local tool, not committed |
| `GET /coreHR/v3/.../assignments/{assignmentId}` (one assignment by id) | In the registry, no curated tool, not yet called |
| Edits to test case `input` blocks (`domains/<domain>/*.json`) | Local only, do not commit |
| `plainManager` identity (`aaaadvsup`) in `identities.json` | Local only, do not commit |
| `ConformCommand.cs` changes | Local, uncommitted |

## Rules

- Reads only, on test companies only.
- The `.artifacts` folder is gitignored, so keep real data there.
- Don't commit edits to test cases or identities.
