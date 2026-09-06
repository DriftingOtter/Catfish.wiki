# Coding Style Guide

## System Topology

This guide restates the rules enforced by `CODING_GUIDLINE_STYLE.md` in the Catfish repository. Contributors and automated editors apply these rules to files under `src/catfish/`. Reference implementations: `src/catfish/models/regime/hmm.py` and broker modules under `src/catfish/agents/digital_broker/`.

## Data Mutation Ledger

- State Mutations: None. This document does not write repository files.

## Interface Signatures

### Module shape

Every Python module uses this order:

1. imports
2. module-level constants
3. class definition(s)
4. `if __name__ == '__main__':` block

No code runs at import time except constant definitions.

### Imports

- Import only names the file references.
- Group order: stdlib, third-party, local (`catfish.*`).
- One blank line between groups.

### Constants

- Form: `NAME: final = value` with `from typing import final`.
- Names encode domain role (`ALPHA`, `TAU`), not storage type (`N_STATES`).

### Classes

- Application logic lives in classes.
- Module-level functions are restricted to stateless helpers shared across files. Place those helpers as `@staticmethod` on the owning class.
- No functions nested inside methods.
- No class inheritance trees for brokers; duplicate the `Broker` surface across files.

### `__init__`

- Initialise every instance attribute before other methods run.
- Null frames: `pd.DataFrame()`. Null objects: `None`.
- Validate arguments and raise immediately on failure.
- Align `=` within a consecutive semantic group; separate groups with a blank line.

### Method naming

| Kind | Form | Behavior |
|------|------|----------|
| Public pipeline | `snake_case` | External API: load → features → init → train → query |
| Mutating private | `_name_` | Receives a DataFrame, mutates it, returns it |
| Compute private | `_name` | Returns a computed value; does not use the trailing underscore mutate contract |
| Static helper | `@staticmethod` `_name` | No `self` state |

### Return conventions

- Pipeline mutators return `True` on success.
- Recoverable train failure returns `False` (example: non-convergence); caller checks `if _ is False`.
- Hard failures raise.
- Query methods return the value directly.

### Exceptions

| Type | Trigger |
|------|---------|
| `ValueError` | Bad numeric/data quality in computed series |
| `RuntimeError` | Call order / missing initialisation |
| `Exception` | User-facing misuse (path, format, period) |

Guard clauses sit at the top of the method.

### Naming

- Domain quantities use short domain names (`r`, `phi`, `p`, `s`, `t`, `w`).
- Align local `=` when assigning related values in sequence.
- Named instances in `__main__` use PascalCase (`ShortModel = ...`).

### Enums

- Use `enum.Enum` for fixed option sets.
- Members are PascalCase.
- Validate with `isinstance` in `__init__`.
- Do not use string flags or raw integer selectors at call sites.

### Numerics

- Use vectorised NumPy (`np.where`, `np.einsum`, `groupby().agg`) when the index structure allows it. Use an explicit loop only when the index structure requires it.

### Comments

- No docstrings.
- No type hints.
- Comments appear only for non-obvious guards or identities.
- Comment form: short, lowercase, own line above the statement; state why, not what.

### Plots (when present)

- Signature accepts `ax=None` (or `axes=None`).
- `standalone = ax is None`; create figure only when standalone; return figure only when standalone.

### `__main__`

- All demo execution sits under `if __name__ == '__main__':`.
- Order: construct → load → period → features → init → train → query/print.
- Check train `False` with an explicit `if _ is False: raise ...`.

### Agents and moots

- One TOML file = one moot identity (`[moot].id`, own memory and paper paths).
- Broker modules export `Broker` with `from_config` and `run` only as the runner contract.
- Do not share trained model objects across moots.
- Duplicate broker files. Do not introduce a shared abstract base class for brokers.

### Prohibited edits for style conformance

- Adding docstrings or type annotations to match external linters against this guide.
- Introducing deep inheritance for brokers or models to remove duplication.
- Speculative imports.
- Module-level side effects outside constants.
