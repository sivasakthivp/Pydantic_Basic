# Pydantic Details

This README is focused on Pydantic-specific concepts and usage patterns for Pydantic v2.x.

## Core Concepts

- `BaseModel` is the foundation of Pydantic models.
- Type hints define the data schema and validation rules.
- Pydantic performs parsing and type conversion automatically.
- Validation errors are raised as `ValidationError` and contain structured error details.

## Model Definition

- Pydantic models declare fields with Python type annotations.
- Built-in field types such as `EmailStr` provide specialized validation.
- Fields can have default values and optional settings.

## Validation and Parsing

- Pydantic accepts raw dictionaries and JSON-like structures for model input.
- It converts compatible values to the annotated target types.
- Validation errors indicate which fields failed and why.

## Validators

- `@field_validator` is used for field-level validation and transformation.
- `@model_validator` is used when validation depends on multiple fields.
- Validators can enforce custom rules and normalize data before assignment.

## Serialization and Export

- `model_dump()` serializes model data to a Python dictionary.
- `model_dump_json()` serializes model data directly to JSON.
- Serialization supports aliasing, excluding fields, and custom field serializers.

## Computed Fields

- `ComputedField` exposes derived values without storing them directly in the model.
- Computed fields are calculated dynamically from other field values.

## Model Copying

- `model_copy()` creates a new model instance with optional updates.
- This preserves immutability patterns while allowing controlled changes.

## Error Handling

- `ValidationError` provides structured error details and field locations.
- Inspecting errors helps identify and fix invalid input data.

## Recommended Usage

- Prefer `BaseModel` for structured, validated data.
- Use built-in constrained types and standard typing hints.
- Keep validation logic in field or model validators.
- Use serialization methods for exporting clean model data.
