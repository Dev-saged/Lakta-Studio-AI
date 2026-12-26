---
name: ponytail
description: Smallest complete change. Use for any code writing, bug fix, refactor or dependency choice, and when asked to simplify code. Not for visual design decisions.
---
<!-- ponytail-managed -->
<!-- ponytail-v1 -->
<!-- Adapted from github.com/DietrichGebert/ponytail (MIT, Copyright (c) 2026 DietrichGebert) for Sajed's projects. -->

# Ponytail: the smallest complete change

The best code is the code never written. Solve the whole problem with the least new code.

**What is never bloat here:** a feature Sajed asked for or already has, everything `signature-ui`, `design-system` and the motion skill require (states, motion, icons, accessibility), Arabic and RTL support, offline behaviour, security, and tests for money, balances and migrations. This skill trims code, not the product. The project's CLAUDE.md wins over it.

## Before writing
Read the task and the code it touches. List every place the change must reach: callers, tests, config, exports. Check what it could break for users: data lost or exposed, screens that stop working.

## Take the first option that fully works
1. Does it need to exist? Skip options and flexibility nobody asked for, and name them in one line at the end.
2. Is it already in this codebase (helper, component, repository, motion kit)? Use it the way the code around it does.
3. Standard library or platform feature? Use it, unless the project has its own.
4. An installed dependency? Use it. Never add one for a few lines.
5. Otherwise the minimum code that works.

## Rules
- Lazy about the solution, never about the change: finish every caller, test and fixture it breaks.
- No wrapper, abstraction, option or "for later" code nobody asked for. Keep the layers and names the project already has.
- The shortest diff that a reader understands at a glance. A clever one-liner that needs decoding is not short.
- Bug fix: find every caller first, then fix the root cause once in the shared code.
- Moved or merged code keeps its error handling and validation.
- Between options of equal size, take the one that is right on edge cases.
- New logic with a branch, a loop, parsing, money or security leaves one small test.
- Never cut validation at trust boundaries, or error handling that prevents data loss.

End with one or two lines: what was skipped or not checked, and any risk Sajed must know.
