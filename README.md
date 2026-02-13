# api-stability-compatibility

Evaluates a library's backward compatibility discipline and API stability through a comprehensive assessment of semantic versioning practices, deprecation support, and breaking change frequency.

## Overview

This ObjectiveAI Function is designed to assess how seriously a library takes its users' time and investment by evaluating its commitment to API stability. Rather than looking at code quality or feature completeness, this function specifically measures the library's **discipline** in managing change and respecting backward compatibility.

The function returns a probability distribution (0.0 to 1.0) where:
- **0.0** = Poor stability discipline; frequent disruptive changes with minimal user support
- **0.5** = Mixed discipline; some practices in place but inconsistent
- **1.0** = Exemplary stability discipline; strong commitment to backward compatibility

## How It Works

The function evaluates libraries across three independent dimensions, each using a vector.completion task with LLM-based assessment:

### Task 1: Semantic Versioning Adherence
Assesses whether version numbers are reliable promises about backward compatibility. Evaluates:
- Adherence to semantic versioning principles (breaking changes only in major versions)
- Consistency of versioning practices
- Pattern of major version frequency
- Alignment between versioning discipline and production adoption status

**Confidence Levels:** LOW (0.0) → MODERATE-LOW (0.33) → MODERATE-HIGH (0.66) → HIGH (1.0)

### Task 2: Deprecation & Migration Support
Evaluates the quality and depth of support provided when breaking changes occur. Considers:
- Existence of formal, documented deprecation policies with clear timelines
- Quality of runtime deprecation warnings
- Comprehensiveness of migration guides (absent, vague, detailed, automated)
- Availability of codemods or automated migration tools
- Advance notice through RFCs and beta releases

**Confidence Levels:** LOW (0.0) → LOW-MODERATE (0.25) → MODERATE (0.5) → MODERATE-HIGH (0.75) → HIGH (1.0)

### Task 3: Breaking Change Frequency & Communication Philosophy
Assesses the overall disruption pattern and the library's philosophy toward stability. Evaluates:
- Frequency of major version releases (healthy: every 2-5 years)
- Quality of release notes (vague vs. detailed, categorical vs. mixed)
- Communication strategy (surprise vs. advance notice)
- Support for previous major versions
- Whether the library treats stability as a core value

**Confidence Levels:** LOW (0.0) → MODERATE (0.5) → HIGH (1.0)

## Input Format

The function accepts:

```json
{
  "items": [
    "Library description or information about versioning history, breaking changes, and deprecation policies"
  ],
  "context": "Project adoption context (e.g., Enterprise, Systems, Web, API, etc.)"
}
```

The `items` field accepts either:
1. A single string with library information
2. An array of strings providing multiple perspectives (e.g., version history, deprecation practices, philosophy)

## Output

A single probability value between 0.0 and 1.0 representing the library's API stability discipline:
- Values near **0.0**: Poor stability practices; frequent breaking changes with minimal support
- Values near **0.5**: Mixed practices; some discipline but notable inconsistencies
- Values near **1.0**: Strong stability commitment; rare breaking changes with comprehensive support

## Philosophy

This function embodies the belief that **backward compatibility discipline is a form of professional respect**. Libraries that respect their users' time and investment establish:

1. **Predictable versioning** - Users can upgrade safely knowing what will break
2. **Clear deprecation policies** - APIs are retired gradually with clear timelines
3. **Migration support** - The library does the work to help users through changes
4. **Rare major versions** - Breaking changes only occur when truly necessary
5. **Open communication** - Users learn about changes before, not after release

## Example Scenarios

### Strong Stability (High Score)
- Library follows strict semantic versioning with flawless adherence
- Formal deprecation policy with 12+ month notice period
- Comprehensive migration guides with automated codemods
- Major versions every 3-5 years
- Previous versions supported with security patches

### Moderate Stability (Medium Score)
- Generally follows semantic versioning with occasional lapses
- Deprecation policy exists but inconsistently followed
- Basic migration guides with code examples
- Major versions every 1-2 years
- Some support for previous versions

### Poor Stability (Low Score)
- Frequent breaking changes in minor/patch releases
- No formal deprecation policy
- Minimal or missing migration documentation
- Major versions every few months
- Previous versions abandoned immediately

## Files

- `SPEC.md` - Detailed specification of function behavior
- `ESSAY.md` - Philosophy and rationale behind backward compatibility discipline
- `ESSAY_TASKS.md` - Description of the three evaluation tasks
