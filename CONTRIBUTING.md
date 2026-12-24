# Contributing to the Coordinator test frontend

This repository is a sandbox. Help make the sample easier to understand and check
offline. A passing example here says nothing about a real deployment.

## Contributing inference

Use only fictional sandbox examples. Start with [`src/render.mjs`](src/render.mjs).

### Check the sample rendered output

Trace one value from the sample input to the generated page. Change that value in a
local copy and predict exactly which output changes. Compare with an unchanged input as
a control.

Show the two fictional inputs and the relevant lines of expected and observed output.
Keep the comparison independent of live services, workflows and deployment artifacts.

You can give an AI agent this starting prompt.

> Check whether the sample page shows the intended fixture values. Identify the relevant
> source and one counterexample to try. Give me a plan, the expected result and what
> remains unverified. Use only public material. Do not post, push or take any live
> action.

## Share your work

Keep any change to the sandbox. Propose shared Coordinator changes upstream. Include the
revision, a small example, how you checked it and any limits. For a larger effort, share
one result before asking people or agents to divide the rest. Review every suggestion
yourself. Sign off your own commits under the [Developer Certificate of
Origin](https://developercertificate.org/). Keep private data and security concerns out
of public reports.
