# BFCL in Inspect Evals: Java and JavaScript answers are compared without type conversion

Date: 2026-12-04. Repository: [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals), eval `bfcl`, read from `main`.

The repository currently limits new issues and comments to collaborators, so this note is published here and sent to the maintainers through their contact form.

## Summary

For the `simple_java` and `simple_javascript` categories, BFCL rewrites every parameter type to `string` and asks the model to give each value "in string representation". The BFCL checker then converts each string back to its Java or JavaScript type before comparing it with the ground truth. The Inspect Evals loader does the rewrite, but the Inspect Evals scorer has no conversion step. A model that follows the schema and returns `"true"` for a boolean parameter is compared against the ground-truth value `true` and marked wrong.

In the pinned data, 48 of 100 `simple_java` samples and 27 of 50 `simple_javascript` samples have at least one parameter whose accepted values contain no string at all. A model that follows the schema cannot pass those samples. The scores in the eval's README (0.38 and 0.46 for Java, 0.22 and 0.36 for JavaScript, against 0.93 for `simple_python`) are consistent with this.

## Where

Inspect Evals, `src/inspect_evals/bfcl/data.py`, `_func_doc_language_specific_pre_processing`, follows BFCL and rewrites the types:

```python
value["description"] += (
    f" This is Java {value['type']} type parameter in string representation."
)
...
value["type"] = "string"
```

The rewritten schema is stored in `state.metadata["tools"]`. The solver (`solve/single_turn_solver.py`) gives it to the model, and the scorer (`score/scorer.py`, `ast_match`) uses the same schema as the function description.

Inspect Evals, `src/inspect_evals/bfcl/score/scorer.py`: `tool_call_matches_possible_answers` calls `_coerce_and_validate_parameter_type`, which applies int/float rules and array element checks for the schema type. For Java and JavaScript the schema type is now `string`, so nothing is converted. `_value_matches` then compares the model's string with the ground-truth value, and treats booleans and non-booleans as distinct. The file contains no Java or JavaScript converter.

BFCL at the commit Inspect Evals pins (`dac44e7`), `bfcl_eval/eval_checker/ast_eval/ast_checker.py`, `simple_function_checker`:

```python
if language == Language.JAVA:
    expected_type_converted = JAVA_TYPE_CONVERSION[expected_type_description]

    if expected_type_description in JAVA_TYPE_CONVERSION:
        if type(value) != str:
            ...
            result["error_type"] = "type_error:java"
            return result

        if expected_type_description in NESTED_CONVERSION_TYPE_LIST:
            ...
            value = java_type_converter(value, expected_type_description, nested_type)
        else:
            value = java_type_converter(value, expected_type_description)
```

The JavaScript branch does the same with `js_type_converter`. Here `expected_type_description` is the original type (`boolean`, `integer`, `ArrayList`, ...), because the BFCL checker reads the unmodified function description. `java_type_converter` turns `"true"` into `True`, `"50"` into `50`, `"5L"` into `5` for `long`, and `new ArrayList<>(Arrays.asList(...))` into a list.

## Example

`simple_java_6` in the pinned data. Original function description:

```json
"refreshMetadata": {"type": "boolean", "description": "Indicates whether to refresh the metadata."}
```

Ground truth:

```json
{"SpreadsheetPresentation.refreshData": {"refreshMetadata": [true], "append": [true], "keepState": [true]}}
```

The model sees `refreshMetadata` as a `string` parameter described as "Java boolean type parameter in string representation".

| Model returns | BFCL | Inspect Evals |
|---|---|---|
| `"true"` (follows the schema) | converted to `True`, correct | `"true"` is not `True`, incorrect |
| `true` (ignores the schema) | `type_error:java`, incorrect | equal to `True`, correct |

So the two checkers disagree in both directions on this sample.

## How many samples are affected

Counted from the ground-truth files at the pinned commit (`bfcl_eval/data/possible_answer/BFCL_v4_simple_java.json` and `BFCL_v4_simple_javascript.json`). A sample is counted when at least one parameter has no string among its accepted values, so neither a string value nor an omitted parameter can match.

| Category | Samples | Affected | Share that a schema-following model can still pass |
|---|---|---|---|
| simple_java | 100 | 48 | 52% |
| simple_javascript | 50 | 27 | 46% |

Scores reported in the eval's README:

| Category | claude-haiku-4-5 | gpt-4.1-mini |
|---|---|---|
| simple_python | 0.928 | 0.930 |
| simple_java | 0.380 | 0.460 |
| simple_javascript | 0.220 | 0.360 |

All four Java and JavaScript scores are below the shares in the first table. The README also reports "Simple Function (AST)", the unweighted mean of the three categories, as 0.509 and 0.583 against 0.710 and 0.733 on the BFCL leaderboard, without an explanation for the difference. This would account for a large part of it.

I did not run a model, so I have not confirmed sample by sample that these are the samples that fail. The remaining samples can also differ: parameters of type `long` and `float` use suffixes (`5L`, `3.14f`) that only the converter understands, and I did not count those separately.

## Suggested fix

Keep the original parameter types in the sample metadata next to the rewritten schema, and port `java_type_converter` and `js_type_converter` so the scorer converts the model's string values before `_value_matches`, including the rule that a non-string value is a type error. The existing changelog line that says Java and JavaScript are unaffected by the numeric type rules "because the loader rewrites their parameter types to string" describes the same gap from the other side.

## Checked and not reported

- Category grouping and aggregation differ from the leaderboard. The README already documents this.
- `score/agentic_scorer.py` matches BFCL's `agentic_checker.py`.

## How this was done

By reading the two code paths and counting values in the public ground-truth files. Nothing was run against a model. I used an AI assistant to help compare the code and draft this note, and checked the code references and counts myself.
