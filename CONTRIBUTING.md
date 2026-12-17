# Contributing

Thanks for wanting to help. Issues, fixes, docs improvements and new features are all welcome.

## Ways to contribute

* **Report a problem**: open an issue with the *Bug report* template. Include what you did, what you expected and what happened (App Logs output helps).
* **Suggest a feature**: pick something from the [roadmap](ROADMAP.md) or propose your own with the *Feature request* template.
* **Improve the docs**: if a step didn't match what you saw in your tenant or in Workato, a pull request with the fix is very helpful.

## Making a change

1. Fork the repo and create a branch: `feature/copy-forward-cycle`.
2. Build and test the change in **your own** Extend environment (a Developer Program personal tenant works).
3. Update the docs that describe the behaviour you changed.
4. Open a pull request using the template and describe how you tested it.

## Ground rules

* **Never commit tenant names, client IDs, secrets, MCP URLs or worker IDs.** Use placeholders like `<your app id>`.
* Keep sample data fictional and mark sample documents as SAMPLE.
* Write tool descriptions for an LLM reader: what the tool does, what it returns, allowed values, and the confirm-first rule for writes.
* Be kind. See the [Code of Conduct](CODE_OF_CONDUCT.md).
