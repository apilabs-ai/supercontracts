<!-- Generated from the current backend authoring catalog. -->
# References and comparison expressions

This section covers the reference and comparison forms implemented by the current classic runner. It is not a general purpose expression language.

## Response references

Step input values can reference a previous step response as `step_name.response.status` or `step_name.response.body.path.to.value`. The step name begins with a letter or underscore; subsequent characters can be letters, digits, or underscores. Body path segments contain letters, digits, or underscores; numeric segments access array items.

```text
response-reference = step-name ".response." ("status" | "body" ["." segment {"." segment}])
step-name          = (letter | "_") {letter | digit | "_"}
segment            = letter | digit | "_" followed by zero or more of those characters
```

In input strings, wrap a reference in braces for interpolation: `"{fetch.response.body.id}"`. An exact bare reference resolves to its value. An exact brace reference is substituted into a string. Interpolation inside longer text always produces a string. References to future or unknown steps are invalid. A missing body path fails resolution.

```yaml
inputs:
  id: "fetch.response.body.id"
  title: "Record {fetch.response.body.id}"
```

Top-level declared run inputs use `{input.name}` within step inputs. An exact placeholder retains its scalar type. Missing values fail the run. A parent can pass a child result to a later child using `{lookup.response.body.id}`.

## Response comparisons

Test `verify` comparisons use a response path, one of `==`, `!=`, `>`, `>=`, `<`, `<=`, and a literal. The right side can be a quoted string, number, boolean (`true` or `false`), or `null`. Ordering comparisons are numeric. Status comparisons use integer literals and cannot compare against `null`.

```yaml
verify:
  - "fetch.response.status == 200"
  - "fetch.response.body.active == true"
  - "fetch.response.body.count >= 1"
  - "fetch.response.body.id != null"
```

Step `retry_until.verify` uses the same comparison form and must refer to that step itself. Webhook `branches[].when` and Guardrail `when` are different evaluators; do not assume all expressions are interchangeable. See `webhook` and `guardrail`. This section covers syntax the current runtime uses, not proposed expression features from older design drafts.

## Other expression contexts

Webhook branch conditions decide which branch of a webhook workflow runs. Guardrail `when` conditions evaluate action and arguments against a policy envelope. Those expressions have their own evaluators; a response comparison from `tests.verify` should not be copied into a Guardrail rule without validating it there.
