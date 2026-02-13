Evaluates the library's backward compatibility discipline and respect for users' time through API stability practices.

PURPOSE:
Focuses on Backward Compatibility Discipline dimension. Assesses whether the library's API is predictable and whether migrations will be manageable.

INPUT SCHEMA:
{
  "type": "object",
  "properties": {
    "items": {
      "type": "array",
      "description": "Single-element array containing one library to evaluate",
      "minItems": 1,
      "maxItems": 1,
      "items": {
        "anyOf": [
          {"type": "string", "description": "Library description including versioning, breaking changes, migration practices"},
          {"type": "image", "description": "Visual representation of version history or changelog"},
          {"type": "audio", "description": "Audio description of library"},
          {"type": "video", "description": "Video presentation of library"},
          {"type": "array", "description": "Composite item with multiple parts", "items": {"anyOf": [{"type": "string"}, {"type": "image"}, {"type": "audio"}, {"type": "video"}]}}
        ]
      }
    },
    "context": {
      "type": "string",
      "description": "Project context describing adoption scenario"
    }
  },
  "required": ["items", "context"]
}

FUNCTION TYPE: vector.function

KEY EVALUATION CRITERIA:
1. SEMANTIC VERSIONING ADHERENCE
   - Semver compliance: major for breaking, minor for additive, patch for fixes
   - Predictability and trustworthiness of versioning
   - Version frequency and patterns

2. DEPRECATION & MIGRATION PRACTICES
   - Formal deprecation policies with documented timelines
   - Migration guides and automated tools (codemods)
   - Runtime deprecation warnings
   - Advance communication of breaking changes

3. BREAKING CHANGE FREQUENCY & COMMUNICATION
   - How often are major versions released
   - Are breaking changes announced in advance
   - Quality of release notes and migration instructions
   - Pattern: stable multi-year API vs. constant churn

SIGNALS OF HIGH COMPATIBILITY DISCIPLINE:
- Strict semver adherence (breaking changes only in major versions)
- Formal deprecation policies with timelines
- Migration guides and/or automated migration tools
- Breaking changes are rare (multi-year API stability)
- Clear advance communication of breaking changes
- Deprecation warnings in code
- Evidence of careful API design

SIGNALS OF LOW COMPATIBILITY DISCIPLINE:
- Breaking changes in minor or patch releases
- APIs removed without deprecation period
- Frequent major version bumps (every few months)
- No migration guides when breaking changes occur
- Silent breaking changes with no communication
- Patterns of API churn and instability

OUTPUT:
Return a probability distribution (array of floats summing to ~1.0) representing the library's API stability and backward compatibility discipline, where higher values indicate better health.