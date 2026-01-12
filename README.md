# Lesson 66 - C# Version 11.0 AI-Powered Learning Prompts

## Role Definition for This Lesson

Your AI assistant acts as a Language Hardener.

It helps you reason about illegal states, expressible intent, and compile-time guarantees rather than surface syntax.
________________________________________

### Practice Prompt 1: Correctness by Default (The Big Idea)

Ask your AI assistant:

“What does ‘correctness by construction’ mean in the context of C# 11?

How is this different from relying on conventions, documentation, or runtime checks?”

Focus on:

•	Compile-time enforcement vs developer discipline

•	Illegal states vs valid states

•	Why large systems benefit disproportionately

Outcome:

You should be able to explain why C# 11 reduces classes of bugs, not just individual bugs.
________________________________________

### Practice Prompt 2: The Generic Math Barrier

Ask your AI assistant:

“Why was generic math fundamentally impossible in earlier versions of C#?

What specific language limitations prevented it?”

Follow-up prompt:

“Explain how static abstract members in interfaces change what generic algorithms can express.”

Focus on:

•	Operators not being part of type constraints

•	Why where T : struct was never enough

•	Why this is a language + runtime milestone

Outcome:

You should understand why generic math is foundational capability, not convenience syntax.
________________________________________

### Practice Prompt 3: Thinking in Algorithms, Not Types

Ask your AI assistant:

“Conceptually, what kinds of numeric algorithms become possible with C# 11 that were awkward or impossible before?”

Focus on:

•	Algorithms expressed once, reused everywhere

•	Static type safety without boxing

•	Numeric libraries and performance-critical code

Outcome:

You should start thinking in algorithms over constraints, not concrete numeric types.
________________________________________

### Practice Prompt 4: Required Members and Honest Objects

Ask your AI assistant:

“Before C# 11, why was object construction fundamentally dishonest?

How do required members change the lifecycle of an object?”

Focus on:

•	Partial initialization

•	Invalid but constructible objects

•	How the compiler now enforces invariants

Outcome:

You should be able to explain how object validity becomes explicit and verifiable.
________________________________________

### Practice Prompt 5: Struct Safety and Default Values

Ask your AI assistant:

“Why are default values dangerous for structs?

How do auto-default structs reduce semantic risk?”

Focus on:

•	default(T) and invariant violations

•	Why structs were historically fragile

•	How C# 11 aligns value types with safety expectations

Outcome:

You should understand why safer defaults matter even when code “compiles fine.”
________________________________________

### Practice Prompt 6: List Patterns as Data Validation

Ask your AI assistant:

“How do list patterns change the way we reason about collections?

Why is this about data shape, not control flow?”

Focus on:

•	Matching structure instead of looping

•	Declarative validation

•	Reducing index and boundary bugs

Outcome:

You should see pattern matching as data reasoning, not syntax sugar.
________________________________________

### Practice Prompt 7: Strings That Look Like Strings

Ask your AI assistant:

“Compare raw string literals with traditional string literals.

Why is this a real-world improvement, not just nicer syntax?”

Follow-up prompt:

“When would UTF-8 string literals matter in real systems?”

Focus on:

•	Escaping vs readability

•	Templates, JSON, SQL, and protocols

•	Allocation and transcoding costs

Outcome:

You should understand why strings become clearer and faster in C# 11.
________________________________________

### Practice Prompt 8: Encapsulation at Scale

Ask your AI assistant:

“Why do large codebases and source generators suffer from type leakage?

How do file-local types improve architectural hygiene?”

Focus on:

•	Namespace pollution

•	Internal helpers vs public surface area

•	Tooling and generator correctness

Outcome:

You should be able to articulate why this matters most at scale—not in demos.
________________________________________

### Practice Prompt 9: Span-Friendly Safety

Ask your AI assistant:

“Why is pattern matching over Span<char> against constants significant?

What problems does it solve without sacrificing safety?”

Focus on:

•	Zero allocations

•	Safer parsing

•	Compiler-assisted correctness

Outcome:

You should see how performance and safety are no longer opposing goals.
________________________________________

### Practice Prompt 10: Low-Level Power, Explicitly Scoped

Ask your AI assistant:

“Explain ref fields and scoped ref conceptually.

Why is explicit lifetime control critical for low-level correctness?”

Focus on:

•	Reference escape bugs

•	Span-based programming

•	Why power must be constrained

Outcome:

You should understand how C# offers power without weakening guarantees.
________________________________________

### Practice Prompt 11: Evolution Framework Evaluation

Ask your AI assistant:

“Evaluate C# 11 using the evolution framework.

Which changes are semantic, and which reinforce long-term maintainability?”

Focus on:

•	What problems were solved

•	Compile-time vs runtime guarantees

•	Why this version matters long-term

Outcome:

You should be able to defend C# 11 as a structural hardening release.
________________________________________

### Final Reflection Prompt

Ask your AI assistant:

“If C# 10 improved defaults, how does C# 11 redefine what ‘correct code’ means?”

Outcome:

You should clearly articulate why C# 11 makes the compiler a guardian of intent, not just a translator.
________________________________________

## Key Takeaways Reinforced by Practice

•	Correctness is encoded, not assumed

•	Generic math expands what C# can express safely

•	Object and value validity become compile-time facts

•	Data shape matters more than control flow

•	Strings and spans are optimized for real systems

•	Encapsulation improves as systems scale

•	Power remains explicit—and contained
