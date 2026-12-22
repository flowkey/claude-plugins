---
name: swift-style
description: flowkey's Swift style. Use whenever writing, editing or reviewing Swift code, or C headers that Swift imports.
paths: "**/*.swift, **/include/**/*.h, **/module.modulemap"
---

# Swift style

Code reads like paragraphs of prose. These rules hold in every flowkey Swift repository; a repository's own style
document adds to them and wins where the two disagree.

## Formatter

Layout and the mechanical rules below are enforced by flowkey's fork of swift-format,
https://github.com/flowkey/swift-format, branch `flowkey`. A repository that uses it has a `.swift-format` at its
root. Build it once (`swift build -c release --product swift-format` in a clone of that branch), then from the
repository root, after editing:

    swift-format format -i --configuration .swift-format <changed files>
    swift-format lint --configuration .swift-format <changed files>

Fix every lint finding before committing. The formatter owns line breaks, argument and condition layout, blank lines
after multi-line statements and line length; don't lay those out by hand against it. Lint covers positive guards, no
default arguments, file length, key paths in Embedded code, US spelling, abbreviations, doc comment summaries and
prose, labelled trailing closures and throwaway intermediate collections. The rest of this document still applies
where no tool can judge: names, comments, paragraphs by meaning, enums for fixed sets and traps.

When the code calls C APIs through pointers (`withUnsafePointer`, `withUnsafeBytes`, `UnsafeMutablePointer`, structs
whose fields point at other structs or arrays), read [c-interop.md](c-interop.md) before writing or reviewing it.

## Paragraphs

Blank lines come from two rules only. Lines that fit neither run together with no blank line between them.

- **Paragraphs of related thoughts.** Statements and declarations are grouped into paragraphs, each about one thing,
  with a blank line between paragraphs. In a function, a paragraph is one step. In a type, it is a group of related
  members, at most five, so a longer run is split where the members' meaning changes. Five or fewer members with no
  obvious grouping are one tight block. A value that is created and then set up over several lines (a C struct and its
  field assignments, a builder and its calls) is one paragraph, so each such value stands on its own:

      var rasterization = VkPipelineRasterizationStateCreateInfo()
      rasterization.sType = VK_STRUCTURE_TYPE_PIPELINE_RASTERIZATION_STATE_CREATE_INFO
      rasterization.polygonMode = VK_POLYGON_MODE_FILL
      rasterization.lineWidth = 1

      var multisample = VkPipelineMultisampleStateCreateInfo()
      multisample.sType = VK_STRUCTURE_TYPE_PIPELINE_MULTISAMPLE_STATE_CREATE_INFO
      multisample.rasterizationSamples = VK_SAMPLE_COUNT_1_BIT

      // Premultiplied colors over what is there.
      var blend = VkPipelineColorBlendAttachmentState()
      blend.blendEnable = VkBool32(VK_TRUE)
      blend.srcColorBlendFactor = VK_BLEND_FACTOR_ONE
      blend.dstColorBlendFactor = VK_BLEND_FACTOR_ONE_MINUS_SRC_ALPHA

      let blendAttachments = [blend]

- **A blank line after every multi-line expression.** Anything spanning several lines is followed by a blank line:
  a call or initializer with its arguments on several lines, a closure, an `if`/`guard`/`for` block, a multi-line
  ternary, a function, a nested type. This holds even when the next line uses its result, such as the `guard`
  checking a call's return value. The lines before it run straight into it only when they belong to the same
  paragraph.

      let device = VulkanDevice {
          configure($0)
      }

      let queueIndex = 0
      let isValidated = true

- A one-line `///` comment belongs to the line under it and doesn't break a paragraph.
- A computed property or accessor whose body is boilerplate stays on one line and counts as a one-line declaration,
  with no blank lines around it:

      public var errorCount: Int { state.withLock { $0.errorCount } }
      public var warningCount: Int { state.withLock { $0.warningCount } }

  When its body matters for understanding the type, write it out over several lines instead. It then follows the
  multi-line rule, with a blank line after it. Never write one-liners with blank lines between them.
- The cases of a `switch` follow the same rule. One-line cases (`case .a: return 1`) run together. A case that spans
  several lines, even a label with its body on the next line, has a blank line before it and after it. There is never
  a blank line before the switch's closing brace:

      switch input {
      case .first: return 1
      case .second: return 2

      case .third(let size):
          if size == .big {
              return 99
          } else {
              return 4
          }

      case .fourth(let count):
          return count
      }
- A value is declared right before the step that uses it, in the same paragraph, not in a block of declarations at the
  top. Each paragraph gathers everything one step needs, so things that belong together sit together.
- Arguments are validated first, before any work.

## Conditions

- `guard` means "if not", so its condition must be positive. Never `guard x != y else { return }` or
  `guard !x.isEmpty else { … }`: write `if x == y` / `if x.isEmpty`. `guard let` and `guard case`
  stay where they read better.
- No `?? true` or `?? false` to turn an optional into a condition: the reader has to work out what nil means.
  Unwrap and state each case, or compare when the condition is one fact:

      guard let secret else {                          // not: if secret?.isEmpty ?? true {
          return .unavailable
      }

      if account.subscription?.isRenewal == true {     // not: account.subscription?.isRenewal ?? false

  A value whose empty form means "missing" (an empty secret, header or setting) is read as nil where it enters, so
  later code never checks both nil and `isEmpty`.
- A `guard`'s `else` body always goes on its own lines, even a bare `return`:

      guard result == VK_SUCCESS, let device else {
          throw .deviceFailed(result)
      }

- So does an `if` whose body exits early (`return`, `throw`, `continue`, `break`):

      if listing.isInvisible && !query.includesInvisibleSongs {
          return false
      }
- A condition list that doesn't fit on one line puts the keyword on its own line, each clause on its own indented line,
  and the opening brace on its own line under the keyword. A call inside a clause that doesn't fit goes one argument
  per line:

      if
          oldProgress != arguments.progress,
          let lesson = try await completedLesson(
              id: arguments.lessonID?.rawValue,
              containing: slide
          )
      {

  The same layout applies to `guard` (with `else {` on its own line) and `while`, and to a single clause that doesn't
  fit on one line.
- A Boolean made of several conditions names each condition and joins the names with `&&` or `||`. Never an `if`
  expression that falls back to `false`:

      let documentContainsVariable = planner.document.containsVariable(inArguments: mergedField.arguments)
      let readsArgumentsPerRequest = wasPlanningRootFields && documentContainsVariable

  Every operand is then evaluated, which is fine. Where skipping the second operand matters for performance, it goes
  in a separate function that returns early instead.

## Files

- A file is at most 200 lines, unless the repository's own style document sets another limit. When a file grows past
  it, split it by topic into `Type+Topic.swift` files. Never compress the code to stay under the limit.

## Closures

- A closure that holds another closure, or is long, goes over several lines. A short closure holding no other closure
  stays on one line: `ordered.map { $0.song }`.
- Labelled closures are written with their label, never as trailing closures.
- Chain as many transforms as reads well, but never one that builds a throwaway collection. An eager `map`, `filter`,
  `compactMap`, `flatMap` or `sorted` makes a new array; when the next step only reads it (`.count`, `.first`,
  `.reduce`, another transform), use `.lazy` or a single pass instead:

      let invalidCount = songs.count { !$0.isValid }           // not songs.filter { !$0.isValid }.count
      let firstTitle = songs.lazy.map { $0.title }.first { !$0.isEmpty }
- In code that builds for Embedded Swift, no key path literals (`\.song`): Embedded Swift cannot compile them. Write
  `{ $0.song }`.

## Calls

- Arguments that don't fit on one line go one per line, with the closing parenthesis on its own line.
- A function type names its parameters (`(_ password: String, _ cost: Int) -> String`). One that doesn't fit on one
  line goes one parameter per line, like a function's:

      let verifyPassword: @Sendable (
          _ password: String,
          _ storedHash: String?,
          _ dummyCost: Int,
          _ targetCost: Int
      ) async throws(PasswordHashingFailure) -> PasswordVerification
- Lines stay within 120 characters.
- A declaration doesn't wrap after its `=`. When a value's expression doesn't fit on one line, split it into named
  steps, each on one line, instead of continuing it on the next line:

      let progressValue = try slideDocument.first(named: Keys.progress, in: bytes)
      let storedProgress = try progressValue?.numberIfNumber(in: bytes) ?? 0

  A string built with `+` across lines (a GraphQL document, expected JSON, a message) counts as a string literal and
  stays as it is. A declaration that does wrap is a multi-line expression and is followed by a blank line.
- **No default argument values**, unless the default is essential to the API's clarity (a value no caller should ever
  reconsider). A parameter whose right value depends on the caller (a cost, a limit, a timeout, a secret, an
  environment, a security setting, a preference) is always passed explicitly. A default silently decides for every
  caller that forgets it, and it is the value nobody re-checks when the situation changes. Tests pass the value too; a
  test helper may have defaults only for values its tests do not exercise.
- A parameter that production code never sets, which exists only so tests can pass another value, keeps its default.
  Its doc comment says so: "The app always … so `x` has a default. Only tests pass other values."

## Loops

- Iterate with `for element in sequence`, never `sequence.forEach { … }`: the loop optimises as well in debug builds,
  supports `break`, `continue` and `try`/`await`, and reads as a statement.

## Traps

- Nothing traps: no `fatalError`, `precondition`, force unwraps or `try!`. No input may crash the process. Make the
  impossible state unrepresentable, or throw a typed error, or return nil.
- The quiet traps count too: an integer conversion (`UInt32(width)`), arithmetic that can overflow (`count + 1`) and
  a subscript (`swizzle[3]`) on a value from an argument, a file, the network or a driver. Use `exactly:`, the
  `&+` / `addingReportingOverflow` family or a clamp, and check bounds first.
- The one exception is a literal in a fixed table in the sources (an id, a URL) that a failable initializer parses.
  Every such table has a unit test that reads it, so a malformed literal fails that test, never a user.
- Tests never force unwrap: a trap crashes the whole test run. Use `try #require(…)`.

## Comments

Comments are written in plain sentences a reader understands on first reading. They explain why: the reason, the
constraint or the history the code can't show. A comment that only restates what the next line does is deleted.

- The first line is a short summary of what the thing is or does. Details follow after a blank `///` line, in full
  sentences, one idea per sentence.
- No label-colon-clauses form (`/// The pick as its view: a song group as …; a course …`), no chains of semicolons or
  parentheticals, and no "which … which …" pile-ups. Several parallel items go in a list (`/// - item`).
- Keep the facts: numbers, variable names, symbols in backticks, and references to documents or tickets.
- A short field comment that already reads as a sentence fragment is fine.
- Comments describe the code as it stands, for a reader who has no idea an edit ever happened. Never "now done
  directly", "no longer needed", "removed X", or what a future change will do.

## Names

- Names and comments use US spelling: `color`, `behavior`, `center`, `normalize`, never `colour`, `behaviour`.
- Names say what the value is, in full words: `buffer`, `byteCount`, `frameIndex`, never `buf`, `n`, `idx`, `tmp`,
  `ctx`, `cfg`.
- `song` holds a Song; its id is `songID`; a position in an array is `songIndex`. The entity's name goes to the value
  that is the entity: `let slideIndex: SlideIndex` with `var slide: Slide { slides[slideIndex] }`, never
  `slide: SlideIndex`.
- No vague names such as `stored`, `held`, `entry`, `record` or `data` for an entity.
- A value is named for what it is, never for how it came to be. `instance`, not `madeInstance`, `createdInstance` or
  `newInstance`; `device`, not `openedDevice`; `format`, not `chosenFormat`. The same goes for types: `Instance`, not
  `MadeInstance`. When the plain name clashes with a stored property, the property takes `self.`
  (`self.instance = instance.handle`).
- An argument label is left off when the argument already says what it is: `InstanceCleanup(instance)`,
  `evaluate(instance, surfaces: options.surfaces)`, never `InstanceCleanup(madeInstance: instance)`.
- A noun is one word in a name: `cleanup`, `setup`, `login`, not `cleanUp`, `setUp`, `logIn`. The verb keeps its
  capital: `func cleanUp()`.
- Exceptions: single letters that are the domain term (`x`, `y` for coordinates, `t` for time); one loop index may be
  `i`, but the moment there are two in scope both are named. Closure parameters use `$0`, `$1`, or a full name.

## Types

- A value from a fixed set is an enum, decoded once at the boundary where it enters (a file, a network message, a C
  API's integer constants). Swift code compares enums with `==` or `switch`, never strings or raw integers.
- Strings that are really text compare with plain `String ==`, not `.utf8.elementsEqual`.
- Names that leave the process (tracking events, keys in a store, environment variables) come from one central enum,
  never from string literals at the call site. Names an API defines (a Vulkan extension, a C symbol) are constants of
  that API and may stay literals.
- No protocol for a dependency with one implementation. A struct of closures is the seam for tests.
- New or changed declarations get the narrowest access that compiles: `package` over `public` within a package,
  `private(set)` when only the type writes a property.

## Values over mutation

- No mutable accumulation (`var items = []` followed by appends) where it can reasonably be avoided. Build values with
  literals, `map`/`filter`/`flatMap`, `let` with `if`/`switch` expressions, and small functions returning the finished
  value. Byte writers, scanners and numeric kernels keep in-place state, and so does a loop whose partial results must
  be released when a later step fails.
- Avoid allocations wherever that is trivial. Pick one element in a single pass (`max(by:)`, `first(where:)`) instead of
  filtering and sorting, and use `lazy` for chains iterated once (see Closures: no throwaway collections).

## Tests

- New test suites use Swift Testing rather than XCTest.
- Test quality comes before speed: keep the cases that prove correctness (published vectors, values produced by the
  reference implementation, production-sized inputs) even when they cost time. When a suite is slow, move its heavy
  computation into a module that can be optimised separately rather than dropping cases; put the expensive ones behind
  an environment variable.

## Reviewing

When reviewing Swift, check the diff against every section above and against [c-interop.md](c-interop.md) where it
touches C. Name the rule each finding breaks, and give the rewritten code.
