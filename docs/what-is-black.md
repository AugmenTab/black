# What is Black?

Black is a general-purpose, statically typed functional language in development. It is designed for people and coding agents working on the same software, from a small library to a running system that owns resources, calls native code and changes over time. **White** is its compiler and toolchain.

Consider a request to make an invoice processor faster. An implementation batches writes, passes the test suite and preserves the public function signature. It also returns a receipt as soon as the batch enters a queue. Before the change, a receipt meant the ledger had committed the entry.

Where was that promise written down? Which callers depended on it? Can the new worker keep a database handle after the request ends? Who gave it permission to write to that table? What happens to a batch already in flight when the new code goes live?

Black aims to give those questions precise meanings in the language. White should show the answers it can establish, the evidence behind them and the questions that remain open. The same information should be available to the person reviewing a pull request and the agent preparing the next edit.

> **Project status · December 2026**
>
> This repository currently contains design documentation. There is no compiler distribution, runnable example suite or supported toolchain here yet. This guide describes the intended language and the engineering work needed to deliver it. Examples illustrate design decisions. They have not been compiled.

## Reading this guide

- [Design priorities](#design-priorities)
- [Reading Black](#reading-black)
- [Data and types](#data-and-types)
- [Numbers and their obligations](#numbers-and-their-obligations)
- [Effects and handlers](#effects-and-handlers)
- [Ownership and concurrency](#ownership-and-concurrency)
- [Contracts and proofs](#contracts-and-proofs)
- [Authority and isolation](#authority-and-isolation)
- [Inside White](#inside-white)
- [Reviewing a change with White](#reviewing-a-change-with-white)
- [Replacing running code](#replacing-running-code)
- [Bend 2 and Rattle](#bend-2-and-rattle)
- [How to judge the project](#how-to-judge-the-project)
- [Design status and open work](#design-status-and-open-work)

## Design priorities

**Keep the program readable.** A maintainer should be able to follow a calculation, inspect a public signature and review a diff without reconstructing a compiler trace. Black draws on Haskell and PureScript for application, algebraic data, pattern matching and type classes. Strict evaluation, resource lifetimes and explicit effect requirements shape how those ideas fit together here.

**Make the compiler useful between successful builds.** A person can point at a red underline. An agent needs a reliable way to identify the failing expression, retrieve the expected type, follow a constraint to its origin and determine which later checks never ran. Both benefit when a small edit yields a small, relevant explanation.

**Let programs state stronger promises where they matter.** A function can start with an ordinary type. An index can rule out a class of invalid states. A contract can relate the output to the input. A law can constrain every instance of an abstraction. Once declared, a required promise has to be justified.

**Give authority a place in the design.** A function can be type-correct, memory-safe and faithful to its contract while having far more access than its job requires. Restricted programs should be able to specify and enforce the resources available to each part of the application.

**Make performance decisions inspectable.** An immutable update may reuse storage. A closure may disappear after specialization. A bounds check may survive. White should explain the decision for a particular build and target. Source-level reasoning should survive a different optimization decision.

These goals pull against one another. A stronger contract may add proof work to every edit. Keeping a complete history of compiler decisions can make incremental builds expensive. A live update may need to wait for a borrow to end. The design makes those costs visible so they can be measured and addressed.

## Reading Black

Here is a small calculation that an invoice service might use to decide how much of a requested credit it can apply.

```haskell
module Billing.Credit (applyCredit)

applyCredit :: Nat -> Nat -> Nat
applyCredit available requested =
  case requested <= available of
    True ->
      requested

    False ->
      available
```

The highlighting in this guide uses Haskell where convenient. The examples are Black sketches. Assume the relevant numeric and comparison names are in scope.

A file named `Billing/Credit.blk` under a source root defines `Billing.Credit`. The module lists its public surface. The signature reads as a function taking an available amount and returning a function from a requested amount to the amount applied. Calling `applyCredit 80 95` yields `80`. Binding `applyCredit 80` gives a reusable calculation with the first argument fixed.

The signature alone admits a function that always returns zero. We will come back to that distinction when reviewing a change.

### A small set of forms

The chapter rewrite favors reusing a construct when its meaning carries over to another setting.

- Application uses spaces. Parentheses group expressions. A record gives several values names where another language might use a tuple.
- Layout is significant, with two-space indentation. Identifiers, keywords and operators use ASCII. Text data can contain Unicode. Identifiers omit apostrophes.
- `::` introduces type information. A single `:` is available as an operator. Operators give named functions infix spellings with declared precedence and associativity. An underscore lambda such as `(_ + 1)` expresses a missing argument.
- `let ... in` introduces local bindings. `case ... of` handles a `Boolean` and a many-way domain decision by the same rules. There is no separate `if ... then ... else` form. Optional data uses `Just` and `Nothing`.
- `@` explicitly selects a semantic argument that would otherwise be implicit. A type application can select a type. In `append @ledger invoice`, the selection identifies the ledger effect instance. The selected name conveys no permission by itself.

There is a practical AI consideration here. Repeated punctuation, alternate spellings and layout choices can change the number of tokens a model spends reading or producing a program. Tokenization varies by model. The useful experiment is to measure representative code and edits across tokenizers while keeping the source clear to a human reviewer.

### Names that survive a refactor

Black has a deliberately small implicit Prelude. Ordinary imports select names explicitly or introduce a qualified alias.

```haskell
import Billing.Credit (applyCredit)
import Billing.Receipts as Receipts
```

The forms are mutually exclusive for an import. Duplicate explicit imports are errors. `import Prelude hiding (...)` is the targeted escape hatch for implicit names. Qualified operators are allowed. A re-export preserves the identity of the original declaration.

Module, type and term names occupy distinct namespaces. Constructors are terms. Record fields are structural labels. Ambiguous unqualified references fail resolution. Local shadowing can be diagnosed by policy. This matters to a refactoring tool because two occurrences of `amount` may be unrelated, while two differently qualified names may refer to exactly the same function.

### Evaluation and control flow

Evaluation is strict by default. Observable evaluation proceeds left to right. An optimizer may reorder work when it preserves the observable behavior, including failure and cleanup.

Strictness matters for a call like `both ready (send invoice)`. An ordinary function receives evaluated arguments. Giving it an operator spelling cannot make the second argument short-circuit. The chapter audit introduces `defer` for explicitly delayed expressions. Capturing a delayed expression raises the same questions as capturing a closure, including whether a borrowed input will still be valid when the work runs. The precise Boolean library interface remains a design question.

Guards must be observationally pure. Trying a guard on the way to another branch should never send the invoice. Matches must cover every case that can actually arise. Under the revised rules, unreachable code is an error.

## Data and types

### Shape, identity and representation

A record such as `{ invoiceId = key, amount = credit }` is a product. Code can ask for particular fields while remaining polymorphic in the rest of the record. A variant represents a choice. The following sketch uses the working leading-pipe form.

```haskell
type Decision =
  | Declined
  | Approved { amount :: Nat, remaining :: Nat }
```

The approved case carries one record. A caller has to establish which case it received before using the amount. The ongoing data chapter is considering how constructor identity, aliases, open alternatives and widening should compose. The sketch illustrates the data model, with final declaration syntax subject to that review.

A transparent alias can name a useful shape. A nominal type can keep an invoice identifier distinct from an account identifier even if both use the same machine representation. Hiding construction lets a module control how a value comes into existence. A one-case variant still introduces a case to construct and match. These choices give different interfaces even when a backend can erase their physical differences.

For a finite set of cases, Black separates several questions commonly bundled into an enumeration.

| Question | Information needed |
| --- | --- |
| How many cases exist? | A finite cardinality |
| Which position is valid in a collection of size `n`? | An index in `Fin n` |
| Which status sorts first? | An ordering |
| Which state may follow this one? | An adjacency or transition rule |
| Which bytes or text go on the wire? | An explicit stable representation |

Reordering a declaration should never accidentally change a stored protocol tag. Likewise, the next item in a display order need not be a legal workflow transition.

### What the checker knows

White uses bidirectional typing. Some expressions **synthesize** a type from their parts. Others **check** against an expectation supplied by a signature, argument position or surrounding expression. In the credit example, the expected return type constrains both branches. White can point to the branch that violates it and to the signature that supplied it.

The design retains rank-1 Hindley–Milner inference, unification and safe generalization of local bindings. A value restriction accounts for effects during evaluation and the creation of runtime identities. Constructing a function that performs an effect when called can itself be pure. Evaluating an allocation once and then treating the same resource as independently polymorphic would be a very different proposition.

Top-level function signatures are required by default under White policy. Polymorphic recursion needs an explicit signature. Higher-rank arguments and dependent relationships can also require help from the author. Type classes select coherent implementations and elaboration records the chosen evidence. A changed instance can therefore matter to review even when the call site is untouched.

Records, variants and effects share row machinery, including constraints that a label be absent. They occupy separate domains. A rule that permits a function requiring fewer effects to fill a slot allowing more does not automatically license changing a data representation.

### Refinements and dependent indices

Suppose a vector carries its length `n` in its type. A value of `Fin n` identifies a position from zero through `n - 1`. At length zero there is no such index. The useful work happens at the boundary where an external integer is checked. Once successful, the resulting index carries information downstream consumers can use.

Indexed variants take the idea further. If a constructor produces only a nonempty structure and the scrutinee is known to be empty, that constructor is impossible. Exhaustiveness ranges over inhabitable alternatives. An open remainder still needs coverage unless the checker can establish that it is empty. A failed attempt to prove impossibility leaves the branch in play.

## Numbers and their obligations

Black puts arithmetic choices in the program's meaning because a proof over mathematical integers can be wrong for the machine code a developer intended.

| Family | Intended meaning |
| --- | --- |
| `Int`, `UInt` | Signed and unsigned integers of the target machine width |
| Explicit widths | Signed and unsigned 8-, 16-, 32- and 64-bit values |
| `Integer`, `Nat` | Arbitrary-precision integers and nonnegative integers respectively |
| `F32`, `F64` | Finite binary floating-point values with specified rounding behavior |
| Full IEEE interop types | Explicit access to non-finite values at boundaries |
| `Ratio Integer`, `Scientific` | Exact rational values and exact finite decimal values |

Ordinary bounded addition requires the mathematical result to fit. For a signed eight-bit input, `x + 1` is justified under `x < 127`. Without that fact the author can guard the operation, use checked arithmetic that reports overflow as data, choose a larger domain or request wrapping explicitly. Checked unsigned eight-bit subtraction reports underflow for zero minus one. Wrapping subtraction yields 255.

Integer division uses a Euclidean remainder. For example, dividing −7 by 3 gives a quotient of −3 and a remainder of 2. The divisor must be nonzero and a bounded quotient must fit. Conversions are explicit, including widening. Literals use their expected type.

Ordinary floating-point operations similarly require finite results. Finiteness still permits rounding. The design calls for reproducible basic operations across supported targets given identical input bits. Fusing a multiply and an add can change the answer by removing a rounding step, so an explicitly fused operation has its own meaning. Details such as subnormal handling still need conformance tests.

For a JSON boundary, a decimal such as `1e400` illustrates why decoding and conversion are separate. The value can be represented as a decimal even though conversion to finite binary64 fails. The schema determines whether that conversion is appropriate.

## Effects and handlers

The credit calculation needs only its arguments. Recording the credit needs a ledger. A function signature can expose requirements in a postfix `with` row. An open row lets a higher-order function preserve effects introduced by its callback. If the higher-order function also logs, the implementation must account for that additional requirement. An arbitrary row variable cannot silently promise the presence of a logger.

Three decisions are easy to conflate in `append @ledger invoice`.

1. **Operation.** The interface specifies what an append accepts, what it returns, how it can fail and what a successful result promises.
2. **Instance and handler.** The selected ledger distinguishes this use from another ledger in the same computation. A lexical handler supplies an interpretation. A test may record entries in memory. A production handler may call a database.
3. **Authority.** In a restricted executable, an external write needs a valid grant for the actual resource and operation.

Handling an effect discharges the corresponding outward requirement according to the handler's type. The handler may introduce requirements of its own. An empty outward row alone tells a reviewer too little to conclude that running the computation touches no external resource.

### What happens when an operation interrupts a computation?

At an operation, the rest of the computation can be understood as a continuation. Handlers are deep by default, so resumed work remains under the handler. A clause can resume once or discard the continuation. This matters if the suspended work owns the only handle to a transaction.

- On resumption the work continues with its resources and outstanding obligations.
- On discard the abandoned path owes deterministic cleanup. A handler recovering from a failure can then supply a result for the whole handled expression.
- A completion clause governs the case where the handled computation returns normally.

A second resumption could attempt to commit or release the same unique resource twice. The single-use rule links the control-flow model directly to ownership.

Recoverable `Fail e` remains typed until handled. Returning a `Result` makes alternatives available for ordinary pattern matching. Structured cancellation has its own obligations. A computation that waits forever has yet another behavior. These distinctions matter when specifying exactly what a receipt guarantees.

## Ownership and concurrency

### Who is responsible for the resource?

Black separates the source-level relationship to a value from where the backend stores it.

| Relationship | What code can rely on |
| --- | --- |
| Ordinary immutable value | Use its value without spelling out a reference-counting strategy |
| `Unique a` | Exclusive ownership and a deterministic destruction obligation |
| `Borrow r a` | Temporary non-exclusive access bounded by the owner's lifetime |
| Exclusive borrow | Protected access for its duration, precluding conflicting use |
| `Shared a` | The object stays alive while a shared owner exists |

A `move` transfers responsibility. A `drop` ends an owned use and invokes the applicable cleanup rules. A transition through `share` needs evidence that sharing is safe. Shared ownership alone permits neither unrestricted mutation nor a promise of immediate physical reclamation after the last owner disappears.

For a batch of entries, the source can describe an update by returning a new value. If the old buffer is dead and no relevant alias can observe the change, lowering may reuse its storage. A retained view can prevent that optimization. White should be able to show the specific use that kept the old buffer alive.

The wider memory design accommodates scoped arenas and managed domains. Whichever strategy is chosen, a reference into an arena cannot remain usable after the arena is retired. The lifetime of a file descriptor or transaction also needs a defined cleanup path independent of when ordinary memory is reclaimed.

### Closures carry obligations

A callback that reads a rate table can be reusable. A callback that mutates a private accumulator may need exclusive access each time it runs. A callback that moves a transaction into a commit operation can be callable only once. The closure design distinguishes these capabilities even when all three callbacks have the same displayed input and output types.

A captured borrow limits where the closure can escape. A captured grant limits where it may be invoked or delegated. Partial application can capture both kinds of value. A helper that returns a function therefore needs scrutiny at the point it binds an argument as well as at the eventual call.

### Who waits for the worker?

Logical tasks belong to structured owners. On an ordinary successful path, code must account for a child by awaiting it, joining it, cancelling it with the required cleanup or transferring responsibility to another valid owner. A long-lived worker can belong to a server supervisor. Letting a handle fall out of scope is insufficient.

On exceptional paths the enclosing scope still needs to account for outstanding children. Cancellation is cooperative. Requesting it does not establish that the worker has stopped touching its buffer. An exclusive borrow held by a child must remain protected until release is established. Sending work across execution contexts also requires the relevant sendability guarantees. A logical task need not imply an operating system thread.

Now consider the proposed batcher. Transferring a task to a supervisor can solve its lifetime problem. It still cannot justify returning a committed receipt immediately. That requires a separate argument about the protocol.

## Contracts and proofs

A type says that `applyCredit` consumes two natural numbers and returns one. What would make the result correct? Write the available amount as `a`, the request as `r` and the result as `c`. In mathematical notation, the intended guarantee is

```text
c = min(a, r)
```

The weaker guarantee `c <= a` protects the balance while allowing every customer to receive zero. A proof of that weaker statement can be impeccable. The missing requirement is a human review problem that no amount of solver time can repair.

For the implementation above, the true branch supplies `r <= a` and returns `r`. The false branch supplies `r > a` and returns `a`. Both imply the same public guarantee. After the branches merge, neither branch's private assumption is generally available. A checker must preserve only justified facts at the join.

### What each promise buys

- `requires` places a condition on the caller. The implementation may rely on it.
- `ensures` describes a normal result under the precondition and the stated execution model. A function returning a `Result` can describe both returned alternatives.
- A termination assertion requires progress on the declared domain. A proposed `decreases` measure needs a well-founded order and a proof of descent.
- A class law requires evidence from each instance. A method with the right type can still violate an identity or composition law.

Ordinary computation may diverge. A declared terminating failure can satisfy a termination promise. A guarantee of successful normal return is stronger. A handler that can wait indefinitely for a network response needs a progress assumption before a caller can rely on termination. Likewise, counting solutions to a search is separate from proving that enumeration finishes.

Contract expressions belong to a pure, proof-safe fragment. A postcondition can use a specified guarantee of the append operation. Reading the database again to validate an entry is an additional operation in the program, with its own possible failures. A contract cannot quietly perform that read.

### Partial application and callbacks

Consider a curried `clamp lower upper value` that requires `lower <= upper`. Supplying `clamp 10 5` already makes the requirement impossible. Waiting for a third argument would only move the error farther from its cause. With unknown bounds, `clamp lo hi` can carry the condition forward to a context where the caller establishes the ordering. A remaining obligation must be discharged by the callable stage it governs.

For substitution, let a slot expect precondition `Pe` and guarantee `Qe`. The supplied callback has `Ps` and `Qs`. Once the argument and result binders are aligned, the two checks are

```text
Pe          implies Ps
Pe and Qs   implies Qe
```

A caller promising inputs above ten can use a callback accepting any positive input. Reversing them would let the caller pass five to a function that requires more than ten. For the result check, a callback guaranteeing `result >= input` meets a requirement of `result >= 0` when the caller already promises nonnegative inputs.

Effects, ownership and callability must also fit. White's design surfaces a successful contract mismatch by default and retains the justification even when that diagnostic is disabled. A returned closure that relies on a private bound must expose enough of a guarantee for clients to call it safely.

### What counts as evidence?

The intended verification architecture combines ordinary elaboration, proof search, verification conditions and help from external solvers such as SMT engines. The aim is a small trusted checker. Routine facts should be synthesized automatically. Harder cases may require a lemma, induction, an invariant or a different program. External evidence needs a checkable justification or a visible trust decision.

| Evidence state | Meaning for review |
| --- | --- |
| Kernel-checked | The checker accepted evidence for this goal under the recorded assumptions |
| Trusted external | Acceptance relies on an identified external authority allowed by policy |
| Disproven | There is evidence against the claim, such as a validated counterexample |
| Unresolved | The attempt did not settle the goal, possibly because a budget ran out |
| Unsupported | The requested reasoning falls outside the supported fragment |
| Invalid | The submitted evidence fails validation |
| Not analyzed | No applicable attempt has run |

A required proof cannot silently become a runtime assertion after a timeout. The author can choose an explicit checked operation where appropriate. The design retains evidence through Core validation, then permits erasure of proof-only material. A witness that the computation actually uses must survive.

### Coverage is a second question

Suppose every submitted proof checks, but the batcher's failure branch was never submitted. White needs to derive obligations from the elaborated program and the approved scope independently of the proof producer. A control-flow analysis must account for indirect calls, merges, loops, suspension, discard, cleanup and every relevant exit. Proving an edge infeasible also takes evidence. Recursion needs a sound induction or summary rule to avoid circular justification.

A reviewer needs three answers. Did the checks cover the required program? Did the evidence establish each goal? Are those goals still the ones the project approved? Each can fail while the other two succeed.

## Authority and isolation

A restricted profile is opt-in. Once enabled, external access and sensitive escape routes are denied by default. The following is one possible allocation of responsibility for the invoice service.

| Compartment | Intended access | An example of excess authority |
| --- | --- | --- |
| Credit calculation | Explicit input values only | Reading process environment variables |
| Posting | Append to the designated invoice ledger | Arbitrary SQL or table deletion |
| Reconciliation | Read the designated ledger | Sending email |
| Notification | Send through a bounded mail service | Reading every invoice directly |

A trusted entry point binds an approved provider to the ledger instance. An unforgeable grant identifies the resource or bounded resource set, operations, scope and constraints such as lifetime and delegation. A grant can be attenuated to a smaller set of rights. Moving, sharing, relabeling or combining handles must respect the issuer's limits. Discovering a table name or decoding a resource identifier creates no grant.

A database provider might need a network connection. Its client should receive a narrow append operation. An interface that accepts arbitrary SQL would make the nominal restriction meaningless. The same problem appears when a privileged service calls a callback supplied by an unprivileged caller. Cross-compartment calls need explicit rules for invocation and delegation so neither side automatically inherits the other's privileges.

### Enforcement has more than one stage

1. During compilation, resolve the reachable operations, captured grants, providers, cleanup paths and foreign calls. Record a conservative bound where exact reachability is unavailable.
2. At build and link time, check the actual provider bindings, dependencies, target and executable against the policy and evidence. A substituted native library can invalidate earlier conclusions.
3. At runtime, mediate access to the actual resource before an external operation takes effect. Account for inherited descriptors, ambient process services and other ways to bypass the intended interface.

An in-process boundary is only as strong as its memory isolation and trusted components. Native code able to overwrite a neighbor's grant handles can defeat a source-level compartment. A target may need stronger isolation, a trusted mediator or rejection of that configuration. The target's trusted computing base and limitations must be explicit.

### Foreign code

Black's foreign function interface separates raw declarations from safe bridges. Opaque foreign values are the default. A shared layout needs an explicit agreement on representation, alignment and calling convention. A safe wrapper also needs to address pointer lifetimes, ownership transfer, callbacks, error conventions and any external authority the foreign implementation can exercise.

Imagine an imported checksum routine whose initializer opens a telemetry connection. The types can line up perfectly. A conservative call graph may flag a possible network path. White should report the path, analysis method, exact library revision and unresolved question of feasibility. Restricted activation may require proof that the path is impossible or isolation that prevents it.

A clean analyzer report establishes only what the analysis covered. Source-level evidence must be connected to the linked artifact. The v1 direction is a useful supported subset with extensible foreign evidence. Arbitrary native code remains outside any blanket verification claim.

## Inside White

White is intended to be a deterministic compiler and toolchain. A language model can ask questions, generate code and suggest proofs. The compiler must perform its checks independently of the model, and a developer working without an agent should have access to the same facts.

### One program across several representations

| Stage | What becomes available | A question White should answer |
| --- | --- | --- |
| Source and parsed syntax | Tokens, comments, spans, syntax and recovery information | Which expression did this operator chain form? |
| Resolution | Declaration identities, imports, exports, candidates and fixity | Which `append` does this occurrence name? |
| Typed program | Expected and inferred types, rows, constraints, refinements and evidence | Why does this callback require a ledger? |
| Black Core | Explicit semantic operations, evidence and control transfers | Which path discards this continuation and who cleans it up? |
| Optimized Core | Semantics-preserving rewrites and their origins | Was a higher-order call specialized away? |
| Lower IR and backend | Representation, allocation, calling convention and emitted artifacts | Which buffer was reused on this target? |

The parsed tree preserves what the author wrote. The typed tree connects that spelling to a checked interpretation. Core makes implicit choices explicit enough to validate before executable lowering. The lower intermediate representation is where physical layout and machine choices belong.

For example, a call to a polymorphic helper might turn into two specialized copies, one inlined into the caller. Another expression might disappear entirely. White needs provenance links that support several descendants, merged origins and elimination. A source span need not correspond to a single machine instruction.

Optimization opportunities include closure elimination, specialization for known call targets, unboxing, bounds-check removal and avoiding reference-count traffic while a borrow protects a value. Each decision has two parts. Is it legal, and is it profitable here? A retained bounds check may reflect an unavailable proof, an unsupported optimization or a cost decision. A useful explanation distinguishes them when the compiler has that information.

### Semantic observability

White should populate a semantic index as the compiler works. A client should be able to start at a diagnostic and traverse the relationships that led to it. Consider the question “Why does this module need network access?”

1. Find the reference that introduced the reachable call.
2. Follow the selected instance and handler to the provider.
3. Follow the provider to its foreign operation or trusted runtime service.
4. Identify the target, compartment, grant and policy rule that permit or reject the operation.
5. Distinguish an established call from a conservative possible path, and show any gap in coverage.

An editor might present that information as a chain of clickable locations. An agent might request just the failing edge and its justification. A reviewer might ask for the difference from the previous revision. The intended query interface supports structured, versioned answers with deterministic ordering, scope, phase, validity, completeness and provenance. Transport and schema remain open.

Failed builds are particularly valuable. If resolution fails, the parser may still know the enclosing function, and the resolver may know which candidates conflicted. Later evidence may be unavailable. An editor can show a previous successful build if it identifies that revision. It must never present yesterday's successful proof as a fact about today's broken edit.

### Incrementality and identity

White needs to distinguish at least three identities.

- **Logical declaration** tracks the subject a developer means across edits and supported refactorings.
- **Semantic revision** identifies the particular meaning and dependencies against which a fact was established.
- **Executable generation** identifies the code that may still be running.

A spelling can stay the same while an imported instance changes. A declaration can move without a change to its behavior. Two running generations can share a public interface while relying on different private invariants. Conflating these identities makes both proof reuse and live replacement unsafe.

The goal is to revisit changed definitions and affected dependents at the appropriate stage. Proofs depend on assumptions, selected instances and the model of execution. Policy results depend on scope membership, grant providers and trust settings. Backend facts depend on the target. Reusing a cached result requires the relevant inputs to be valid, even when the source file itself is untouched.

### Builds, analysis and project policy

The intended `white build` workflow runs the canonical formatter on changed source, applies lint and static checks to the affected program, then compiles incrementally. Checks that need typed or lowered facts run when those facts become available. `white compile` is a narrower development path for rapid feedback. An unverified candidate can be useful for inspection while remaining ineligible for release or protected activation.

White's analysis should cover dependency direction, encapsulated module subtrees, public facades, placement of unsafe code and optional dead-code analysis. A library can expose several modules. Its reachability roots include the public declarations of those exposed modules. A private helper exported only to another internal module can still turn out to be dead.

A rule against importing infrastructure differs from a rule against a reachable database call. The second may need to follow re-exports, callbacks and type class selections. Project-defined rules should operate on these resolved relationships and explain their findings through the same evidence model.

Configuration can apply at workspace, package, target, compartment, module or declaration scope where meaningful. A test module might relax documentation warnings while remaining subject to a workspace ban on raw foreign calls. Preferences need deterministic precedence. Enforced limits accumulate according to their domain. Settings such as ABI compatibility require agreement across the relevant linkage boundary. Renaming a module must not silently free it from a protected restriction.

## Reviewing a change with White

Return to the request to batch ledger writes. A good agent workflow starts by retrieving the approved contract, affected callers and the handler that establishes commitment. The agent can then submit an implementation against a specific snapshot and ask White what changed.

Here is an illustrative review, expressed in English rather than a proposed wire format.

| Question | Old implementation | First batching attempt |
| --- | --- | --- |
| What triggers a receipt? | Provider confirms commit | Worker accepts a queue entry |
| What can the caller infer? | The entry was committed | The entry was queued |
| Who owns unfinished work? | Request scope | Worker with unresolved lifetime |
| Where is the ledger grant held? | Request handler | Captured by a longer-lived closure |
| Which proof fails? | Commitment follows from the provider guarantee | No evidence of commitment at return |

There is a concrete counterexample. The queue accepts the invoice, the caller receives a receipt and the process exits before the worker writes. The public return type can be identical in both versions.

A repair could keep batching, give a supervisor responsibility for the worker, bind a suitably scoped provider and return each receipt only after confirmation for the corresponding entry. The failure path must account for a rejected batch. If a provider reports partial success, the program needs enough information to associate each confirmation with the correct invoice. The revised implementation still owes evidence for those claims.

Alternatively, the product may genuinely need an asynchronous API. A distinct acknowledgement of queue acceptance and a later commitment result would make that change explicit. Callers relying on the old guarantee need review. This is a decision about the public contract.

### The Protected Change Gate

An editor that can change both a solution and its acceptance criteria can produce a green build by weakening the criteria. The proposed gate separates authority to edit an implementation from authority to revise protected requirements.

1. **Pin the inputs.** Identify the candidate, dependencies, compiler, verifier, target, provider bindings, relevant policies and separately approved baseline.
2. **Resolve what is protected.** Include the meanings of predicates and their dependencies. Leaving `committed receipt` untouched while redefining `committed` to mean “queued” changes the requirement.
3. **Derive the required scope.** Compute obligations from the program and policy. A patch cannot select only the easy branches, omit a changed instance or remove a required analysis.
4. **Check evidence and authority.** Validate the evidence against this candidate and its assumptions. Identify expanded grants, newly trusted foreign code, stale results and unresolved obligations.
5. **Decide against the approved revision.** Require preservation under the applicable policy or a separately authorized revision of the protected requirement. Bind acceptance to the actual artifact and recheck freshness before publication.

The gate must also protect its own policy inputs. A change that downgrades an enforced error, swaps in an unrestricted provider or marks an unverified dependency trusted can alter what acceptance means. These changes belong in the semantic review even if no Black function body changed.

An empty semantic diff has a limited meaning. It describes what the requested analyses found within their supported scope. Behavioral equivalence needs its own evidence.

## Replacing running code

Consider a game server updating the code that processes a simulation tick. A task holds an exclusive borrow of a component buffer. A suspended handler still has a cleanup path into the current generation. A native subsystem has retained a callback.

The proposed live replacement model lets eligible future calls enter a new generation while preserving the code and assumptions needed by existing work. Publishing a new entry point and reclaiming the previous code are separate events.

- The active borrow must keep its referent and exclusive access. A patch cannot move the buffer out from under it or reinterpret a field through an incompatible layout.
- Existing frames, tasks, closures, handlers, continuations and registered callbacks may keep old code alive. That includes destructors and cleanup code used only on failure.
- Old callers retain their dependency view by default. Redirecting one requires compatibility of the representation, ownership, effects, invariants and proof assumptions it relies on.
- A tightened authority policy may conflict with an active grant. The runtime needs a safe way to mediate or retire that grant, or it must wait before claiming the tighter guarantee.

Even a compatible candidate can lose a race. If generation 12 was checked against baseline A, and another update publishes generation 13 or changes the baseline before activation, the stale approval cannot authorize publication. The runtime must validate the expected generation, policy and artifact together at the publication boundary.

An unresolved proof leaves the candidate available for diagnosis while the last accepted generation continues. A state migration that cannot preserve live references may require quiescence or a restart. The exact migration, revocation and reclamation protocols remain open.

## Bend 2 and Rattle

All three projects take seriously the prospect of agents writing substantial programs. They offer different starting points for deciding what evidence a developer should demand. The comparisons below describe the projects' published approaches as of December 2026. Black's column describes design goals.

| Question | Bend 2 | Anthropic's Rattle | Black and White |
| --- | --- | --- | --- |
| Where does the programmer express intent? | Application laws and proofs | Function contracts and proofs in AnTT | Types, contracts, class laws, effects and protected project policy |
| What is a useful unit of review? | A change checked against declared laws | A function's obligations over MIR and the backend's preservation theorem | A candidate revision, its obligations, changed dependencies, authority and activation context |
| What execution concerns shape the design? | Purity, linearity and parallel execution, including GPU work | Rust-like systems programming and verified lowering to x86 Linux | Ownership, handlers, structured tasks, native boundaries and live generations |
| What can readers inspect today? | Published compiler, examples and law workflow | Research preview with compiler, logic, examples and backend proofs | This design guide |

### Bend 2

[Bend's current repository](https://github.com/bendlang/bend) describes a workflow in which `LAWS.bend` records properties edits must preserve. Its game example makes the appeal clear. A change to movement can accidentally make a previously impossible win reachable. A law can capture that global property even if a test author never thought of the particular sequence of moves.

Black shares the interest in stating intent independently of one implementation. Its design also asks who may change the law, whether an imported helper changed its meaning, which paths the proof covered and what additional resources the replacement can access. The language keeps human reading and maintenance central even when an agent writes the patch.

### Rattle

[Anthropic's Rattle overview](https://github.com/anthropics/rattle) and [language documentation](https://github.com/anthropics/rattle/blob/main/rattle/README.md) describe a Rust-like dependently typed language. Contracts generate proof obligations over its intermediate representation, MIR. The borrow checker handles routine obligations, with tactics and handwritten proofs available for the rest. The verification story extends into unsafe code.

Rattle is particularly useful for understanding where a verification claim starts and ends. Its formal semantics apply at MIR. The source frontend is trusted. For the covered programs without foreign code, verified backend work connects MIR reasoning to the executable under the target model. The authors label the release a research preview and caution against using it to verify untrusted code.

Black has no comparable backend theorem to claim here. Core validation, a source-to-artifact provenance trail and a proof that lowering preserves semantics are three different achievements. A future White report should identify exactly which of them supports a given conclusion.

These are selected points of comparison. An omitted feature says nothing about whether another project supports it. There are no head-to-head performance or assurance results here.

## How to judge the project

The most useful early benchmarks exercise complete edits. Start with a pinned program, a precise request and independently approved acceptance criteria. Include legitimate changes as well as tempting shortcuts.

| Experiment | Evidence worth collecting |
| --- | --- |
| Replace `applyCredit` with constant zero | The weak bound passes, the exact minimum property fails, and a small counterexample explains why |
| Change a helper used by a protected predicate | The dependency change is visible even when the contract text is identical |
| Batch invoice writes | A premature receipt is rejected and a correct implementation can be accepted |
| Add telemetry through a native dependency | The report identifies the path or the precise gap in foreign coverage |
| Publish during an exclusive borrow | Conflicting activation is blocked and the old cleanup path remains valid |
| Change policy while verification runs | Stale evidence cannot authorize the newer revision |
| Break a name during refactoring | Earlier phase facts remain queryable and later results are labeled accurately |

Measure parsing and compilation time separately from analysis and solver time. Count repair attempts, unresolved goals, false alarms, missed violations, manual interventions and total time to an accepted edit. Compare the same tasks with and without structured feedback, holding the model, tools and budgets constant. Record whether the author changed a requirement to achieve success.

For runtime work, measure allocation, retained checks, memory use and throughput on specified targets. For live replacement, measure activation latency and how long old generations remain pinned. A fast compiler can still produce a slow development loop if an agent spends twenty attempts guessing the missing invariant.

## Design status and open work

This guide follows the chapter-by-chapter reconstruction of the Black v1 specification. Where that review has made a decision, it takes precedence here. For topics the rewrite has yet to reach, the guide draws on the November 24 consolidated design, including the earlier verification, ownership and compiler work. Those carried-forward sections remain subject to review.

| Area | Current design position |
| --- | --- |
| Chapter 1 · Purpose | Human and agent authorship, semantic generality, security and authority are foundational goals |
| Chapter 2 · Surface conventions | Layout, character rules, application, operators and explicit semantic arguments have been reviewed |
| Chapter 3 · Modules and names | Explicit interfaces, lean Prelude, import discipline and identity-preserving re-exports have been reviewed |
| Chapter 4 · Expressions and evaluation | Strict evaluation, observationally pure guards, unreachable-code errors and explicit delay inform the examples |
| Chapter 5 · Data | Open review includes constructor identity, grouped alternatives, widening, list patterns, nominal elimination and the exact treatment of unit and empty types |
| Later language and systems work | The intended semantics and proposals described above still need the corresponding chapter reviews, formal rules and conformance tests |

Several implementation decisions have consequences well beyond syntax. The proof kernel needs a precise calculus and trust model. Persistent semantic identity needs rules for refactoring and invalidation. Each restricted target needs an enforceable isolation model. Live replacement needs a protocol for state compatibility and retiring old generations. White's query coverage needs tests that distinguish an absent fact from one the compiler cannot establish.

A useful milestone would let a reader make the invoice change, inspect the broken guarantee, follow it to the provider, repair the worker and see exactly why the revised change is acceptable. That is the practical aim of Black and White together. A reviewer should be able to ask **“What does this version promise, and why should I believe it?”** and follow the answer back to the program.
