# ESSAY_TASKS: Key Tasks for API Stability & Backward Compatibility Function

The **api-stability-compatibility** function requires exactly **3 tasks** to comprehensively evaluate backward compatibility discipline. Each task assesses a major dimension outlined in ESSAY.md, using binary classification (LOW/HIGH) to produce probability distributions that will be combined into the final output.

---

## Task 1: Semantic Versioning Adherence and Contract Trustworthiness

**Purpose**: Evaluate whether the library follows semantic versioning principles consistently and whether users can trust version numbers as meaningful signals about the nature of changes.

**What This Task Evaluates**:

This task assesses the **contract trustworthiness** dimension — whether the library's version numbers encode reliable promises about backward compatibility. It examines:

- **Semver compliance**: Do breaking changes appear only in major versions? Are minor versions truly backward-compatible? Are patch versions limited to bug fixes?
- **Consistency over time**: Is there a history of correct version categorization, or do breaking changes slip into minor/patch releases?
- **Version cadence and rhythm**: Are major versions rare (every 2-5 years) or frequent (every few months)? Is there a healthy pattern of regular minor releases with infrequent major disruptions?
- **The "0.x" problem**: Does the library hide behind 0.x versioning despite widespread production use, or has it committed to a stable 1.0+ contract?
- **Version number meaningfulness**: Do version numbers feel intentional and connected to the actual scope of changes, or arbitrary and disconnected?

**Signals to Detect**:

*High compatibility discipline*:
- Explicit documented semver policy
- Evidence of careful deliberation about what constitutes "breaking"
- History showing breaking changes confined to major versions
- Testing infrastructure that catches accidental breaking changes
- Rare major versions (measured in years) with regular minor/patch releases
- Movement to 1.0+ for production-ready libraries

*Low compatibility discipline*:
- Breaking changes in patch or minor releases
- Inconsistent interpretation of "breaking"
- Frequent major versions (every few months)
- Production library lingering at 0.x for years
- Version numbers that feel arbitrary
- Silent breaking changes (behavior changes not marked as breaking)

**Context Awareness**:

This task must consider the adoption context. For enterprise users with slow upgrade cycles, even a single breaking change in a minor release is catastrophic. For startups upgrading weekly, the version number trustworthiness matters less than the quality of migration support (evaluated in other tasks).

**Output**: Binary classification (LOW/HIGH) with associated confidence scores, capturing whether version numbers are trustworthy contracts or unreliable signals.

---

## Task 2: Deprecation and Migration Support Infrastructure

**Purpose**: Evaluate how the library manages the inevitable need for breaking changes — whether it provides deprecation timelines, migration paths, tooling, and documentation to minimize user pain.

**What This Task Evaluates**:

This task assesses the **user support infrastructure** dimension — how much the library invests in helping users navigate changes. It examines:

- **Formal deprecation policies**: Does a written, public policy exist describing deprecation timelines? Is it followed in practice?
- **Deprecation notice quality**: Are deprecation warnings clear, informative, and actionable? Do they specify removal timelines and point to replacements?
- **Runtime warnings**: Does the library proactively warn users when they use deprecated APIs in their running code?
- **Migration guide quality**: When breaking changes land, are there step-by-step guides with before/after examples? Or just vague changelog entries?
- **Automated migration tooling**: Does the library provide codemods or other automated tools to transform user code? Are there compatibility layers for gradual migration?
- **Advance notice**: Are breaking changes announced well before release (RFCs, roadmaps, beta periods)?

**Signals to Detect**:

*High compatibility discipline*:
- Formal written deprecation policy with specific timelines
- Runtime warnings when deprecated APIs are used
- Comprehensive migration guides with code examples
- Codemods or automated migration tools
- Compatibility shims that allow gradual migration
- Beta/RC releases for testing before breaking changes land
- Community engagement about planned changes

*Low compatibility discipline*:
- APIs removed without any deprecation period
- Breaking changes with no migration documentation
- Vague changelog entries ("refactored internals")
- No runtime warnings
- Changes announced only at release time
- "Figure it out yourself" attitude toward migration

**Context Awareness**:

This task must weight signals based on the adoption context. For large enterprise codebases, the absence of automated migration tools (codemods) may be disqualifying. For small teams, high-quality written guides may suffice. The depth of migration support needed scales with the scope of adoption.

**Output**: Binary classification (LOW/HIGH) with associated confidence scores, capturing the quality and depth of migration support infrastructure.

---

## Task 3: Breaking Change Frequency, Communication, and Philosophy

**Purpose**: Evaluate the overall frequency of disruption, the quality of communication around changes, and the implicit philosophy revealed by how the library treats backward compatibility as a priority.

**What This Task Evaluates**:

This task assesses the **disruption cadence and communication quality** dimension — how often the library breaks things, how well it communicates those breaks, and what values are revealed by its practices. It examines:

- **Breaking change frequency**: How often do major versions ship? Are they measured in years (strong discipline) or months (weak discipline)?
- **Release note quality**: Are breaking changes clearly categorized and explained? Do notes include rationale, examples, and migration links? Or are they vague and user-hostile?
- **Advance communication**: Are breaking changes discussed publicly before release (RFCs, roadmaps)? Is there community input?
- **Support for previous versions**: Are old major versions supported with security patches and critical fixes, or immediately abandoned?
- **Philosophy signals**: Does the library's language and behavior reveal "stability as a feature" or "move fast and break things"?
- **Response to migration complaints**: Does the library acknowledge user pain and adjust practices, or defensively frame complaints as resistance to progress?

**Signals to Detect**:

*High compatibility discipline*:
- Major versions every 2-5 years (rare, deliberate breaking changes)
- Excellent release notes with categorization, rationale, examples, and migration links
- RFC processes and public roadmap discussions
- Beta periods allowing user testing before changes land
- Long-term support for previous major versions
- Language that treats stability as a core value
- Willingness to reconsider plans based on user feedback
- Each major version represents a genuine paradigm shift, not incremental API tweaks

*Low compatibility discipline*:
- Major versions every few months
- Poor release notes mixing breaking changes with minor fixes, using vague language
- Breaking changes announced only at release time
- Immediate abandonment of previous versions
- "Move fast and break things" philosophy (explicit or implicit)
- Defensive responses to migration pain
- Major versions that could have been minor versions with better design
- Pattern of constant API churn and redesign

**Context Awareness**:

This task must interpret frequency and communication quality relative to the adoption context. A library used in core infrastructure needs longer support windows and more advance notice than peripheral tooling. A library that's a deep dependency of other libraries bears additional responsibility because its breaking changes cascade through the ecosystem.

**Output**: Binary classification (LOW/HIGH) with associated confidence scores, capturing the overall pattern of disruption frequency and communication quality.

---

## How These Three Tasks Combine

Each task produces a probability distribution (through the binary LOW/HIGH choice with confidence scores). These three distributions are combined to produce the final output:

1. **Task 1** captures whether the version numbers themselves are trustworthy signals
2. **Task 2** captures the quality of support when changes do occur
3. **Task 3** captures the frequency of disruption and the philosophy behind it

A library can score high on one dimension and low on another:
- Strict semver adherence (Task 1) but poor migration support (Task 2) = "at least you know when it will break"
- Excellent migration guides (Task 2) but frequent breaking changes (Task 3) = "thoughtful but disruptive"
- Rare breaking changes (Task 3) but poor semver discipline (Task 1) = "stable overall but unpredictable when changes occur"

The combination of all three tasks produces a holistic assessment of backward compatibility discipline that captures the multidimensional nature of API stability.