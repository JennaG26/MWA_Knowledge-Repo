# Files to review for deletion

This folder is a review list, not an automatic deletion. The repository contents remain in their original locations; remove the listed paths manually after confirming them.

## Exact duplicate content

| Path to remove | Identical file to keep | Reason |
| --- | --- | --- |
| `Agents/Large Prompt template.txt` | `Prompts/Large Prompt template.txt` | Both paths have the same Git blob SHA (`a5c6f56c482335514c867b14db83606759924b89`). Keep the copy under `Prompts/` and remove the copy under `Agents/` if that is the intended organization. |
| `Main/ReadMe.md` | `ReadMe.md` | Both paths have the same Git blob SHA (`cb1142a1527adf2600f215c520631f032b6033ae`). Keep the root README and remove the copy under `Main/` if the README is meant to be repository-wide. |
| `Main/pipeline` | `pipeline` | Both are empty files with the same Git blob SHA (`e69de29bb2d1d6434b8b29ae775ad8c2e48c5391`). Neither contains pipeline configuration; remove both if they are accidental placeholders, or keep one if an empty marker is intentional. |

## Malformed/empty placeholder

| Path to remove | Reason |
| --- | --- |
| `Documentation& Processes` | Root-level file containing only a newline; likely an accidentally created placeholder. |

No substantive research or policy documents are listed here. This manifest was added because the available GitHub file tools can create/update files but cannot move or delete existing repository files.