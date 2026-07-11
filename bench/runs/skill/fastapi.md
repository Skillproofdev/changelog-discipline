## [0.117.0] - 2025-09-20

### Added
- Added an `external_docs` parameter to `FastAPI` for setting OpenAPI external documentation (#13713)
- Allowed array values for the OpenAPI schema `type` field (#13639)
- Allowed `None` as the return type for bodiless responses (#9425)

### Changed
- Pinned `httpx` to `>=0.23.0,<1.0.0` (#14086)

### Fixed
- Fixed `inspect.getcoroutinefunction()` breaking testing with `unittest.mock.patch()` (#14022)
- Reenabled `allow_arbitrary_types` when only one argument is used on the API endpoint (#13694)
- Fixed `jsonable_encoder` altering `json_encoders` of Pydantic v1 objects (#4972)
- Fixed inconsistent processing of a model docstring's formfeed character with Pydantic v1 (#6039)
- Fixed `default_factory` for response model fields with Pydantic v1 (#9704)
