# Implementation report: issue 37

`pyproject.toml` line 8 changed from `license = {text = "PolyForm-Noncommercial-1.0.0"}` to `license = "PolyForm-Noncommercial-1.0.0"`, and one line was added: `license-files = ["LICENSE"]`. 1 file, 1 line replaced by 2.

`poetry check` before: "Warning: Defining [project.license] as a table is deprecated." After: "All set!"
