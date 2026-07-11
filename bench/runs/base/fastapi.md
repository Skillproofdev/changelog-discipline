# FastAPI 0.117.0

## Features

- Add an `external_docs` parameter to `FastAPI()` to set OpenAPI External Documentation info. (#13713)
- Allow array values for the OpenAPI schema `type` field (e.g. `type: [string, null]`), matching JSON Schema/OpenAPI 3.1. (#13639)
- Allow `None` as the return type annotation for endpoints that return no body (bodiless responses). (#9425)

## Fixes

- Fix `inspect.getcoroutinefunction()` usage breaking test setups that patch dependencies with `unittest.mock.patch()`. (#14022)
- Re-enable `allow_arbitrary_types` handling when only one argument is used on a path operation function. (#13694)
- Fix `jsonable_encoder` altering the `json_encoders` config of Pydantic v1 models as a side effect of encoding. (#4972)
- Fix inconsistent processing of model docstrings containing a form-feed character, under Pydantic v1. (#6039)
- Fix `default_factory` not being applied correctly for response model fields under Pydantic v1. (#9704)

## Internal / Dependencies

- Pin `httpx` to `>=0.23.0,<1.0.0`. (#14086)
- Avoid re-creating the `dependency-cache` dict in `solve_dependencies` when it isn't empty (minor internal optimization). (#13689)
- Update `mypy` to 1.14.1 and install the `pydantic.mypy` plugin for stricter internal type checking. (#12970, #14081)
- Various documentation clarifications and translation/tooling updates (release notes, docs.py, translation script, cookie-params notes, tutorial doc fixes).
