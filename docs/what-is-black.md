# What is Black?

**Black is a general-purpose, statically typed functional systems language being designed for human and AI authors. White is its compiler and toolchain.** The project starts with a question about delegation. How much freedom can you give someone to change a program while keeping control over what that program promises, what it can do, and what it costs to run?

Consider a team that runs a multiplayer game. Players can trade items. Every successful trade waits for a durable write, and at peak hours those writes dominate the time players spend waiting. The team asks a coding agent to batch them.

The first patch is fast. It replies as soon as the worker accepts a trade into its queue. It passes the tests, but the agent can no longer establish a guarantee the team relies on. A player should receive confirmation only after the server has durably recorded the trade.

The second patch comes with a valid proof that every confirmed trade was recorded. The public contract reads exactly as it did yesterday. Buried in a helper, though, one definition has changed. A trade now counts as *recorded* when it enters a queue in memory. Yesterday it counted when the database confirmed the commit.

Restart the server at the wrong moment and a player can lose an item they just watched themselves acquire.

A human could have made exactly that change. What matters is how much work it takes the next person to discover it. The implementation, the tests and the proof can all agree with one another. **They can also agree on a different requirement from the one the team approved.**

Black aims to give engineers a way to express that original requirement in the program, alongside the logic of the trade itself. White aims to show what a particular revision establishes, what changed underneath an apparently unchanged promise, and which conclusions depend on taking somebody else's word for it. In a project that protects this requirement, White should reject both patches, for different reasons.

> Black and White are in design. This repository contains no released compiler or runtime. The examples below describe what the project intends to make possible and where the design still needs evidence.

## The problems Black is trying to solve

The trade exposes five problems that recur in very different kinds of software.

| Engineering problem | Black and White's proposed response |
| --- | --- |
| An agent can change more code than its reviewer can independently reconstruct. | Give both authors the same compiler-established evidence, including a report of which guarantees changed and why. |
| A clear functional implementation becomes expensive under load. | Give the compiler ownership and lifetime information it can use for efficient execution. Make the resulting costs traceable to source. |
| A program passes its checks and still does the wrong thing. | Let authors state stronger properties, check which cases the evidence covers and surface the assumptions that remain. |
| A component has more access than its job requires. | Give restricted programs a way to confine authority and follow it through handlers, dependencies and native code. |
| A change invalidates something outside the visible diff. | Track the meaning of dependencies across revisions and check the candidate against independently approved requirements, including at live activation. |

Each problem already has serious solutions. An engineer choosing a language today can use Rust to control borrowing, Koka to express effects, Bend 2 to state application laws or Rattle to explore verification down to executable code. The case for Black depends on what becomes possible when those concerns share one account of the program.

## Why build a language?

Much of the work of maintaining software involves reconstructing facts that were once known.

The designer knew that a trade was final when the player saw confirmation. The backend engineer knew which database response meant the write was durable. The engine programmer knew how long the inventory buffer would live. The operations team knew which service account could update it. The compiler knew which implementation a particular call selected and whether it could reuse the buffer.

A year later, the person reviewing the batching patch needs a little of everybody's knowledge. Some of it is in documents. Some is in tests and deployment settings. Some was computed during the last build and immediately thrown away.

There is a good case for solving as much of this as possible with better tools for existing languages. A test can reproduce the restart. A database constraint can prevent a duplicate transfer. An operating system can keep the trade service away from unrelated files. A language project should be able to explain why it needs to go further.

The reason to take on a new language is that **the same facts about the program** keep turning up in decisions that a team usually makes separately.

Suppose the new worker holds a reference into a player's inventory. Whether that reference can outlive the request affects memory safety, whether the work may move to another thread, when a cancelled request can release the inventory, whether the optimizer may reuse its storage and whether a new version of the running server can replace its layout. Each of those questions needs a consistent answer about ownership and lifetime.

Those relationships influence which programs are legal in the first place. A compiler can check a capture when a function is passed to another function, track a resource through a suspended operation and identify the assumptions a call into native code requires. Designing Black and White together gives the project a chance to use that work again in the editor, the debugger, the profiler and the review of the next patch.

The ambition extends from application software and developer tools to distributed services, game engines and performance-sensitive native code. A small command-line utility should benefit from exhaustive handling of errors and predictable cleanup without its author ever touching a theorem prover. A storage engine should be able to ask for much stronger guarantees about the same kinds of operations.

The engineering risk is substantial. The project has to make those relationships precise, check them quickly and explain them in terms a programmer recognizes. A beautiful model that takes an afternoon to understand every time a build fails would be a poor foundation for everyday software.

## A functional language for systems work

Black draws heavily on Haskell and the wider functional programming tradition. One of the most attractive properties of that tradition is how much of a complicated system can be expressed as a calculation over values.

Take two inventories, a proposed trade and the rules of the game. What are the resulting inventories, or why should the trade be refused?

That calculation ought to be useful to the live server, an offline simulator, a replay tool and a test looking for exploits in the game's economy. It should make sense to a reader who knows nothing about the database driver. A network connection ought to enter the picture only where the program actually needs one.

Black favors small, composable functions, immutable values and data types that express the choices a program can make. Inference should spare the author from spelling out every intermediate type while keeping the public contract clear. A refused trade can carry a reason, while an accepted one carries the proposed changes. A caller that handles success and forgets a possible refusal has left its program incomplete. A caller that has already established why refusal is impossible should be able to use that evidence.

Ordinary safe code has to account for absence, failure and the lifetime of resources. There is no null reference to smuggle through an otherwise valid interface and no implicit exception to rescue an incomplete match. General computation can still run indefinitely. A game server is supposed to keep running.

The systems part of the design becomes especially important when the inventories are large, the update budget is small and a second subsystem is looking at the same data.

### An immutable update can reuse memory

Imagine that the clearest expression of a trade takes an inventory and returns an updated one. A programmer working within a tight frame budget has a fair objection. Is the compiler about to copy the entire inventory to change one slot?

Black separates the meaning of the update from its physical implementation. If nobody can still observe the old value and the other ownership and representation conditions hold, White should be free to reuse its storage. If a replay recorder still needs the old state, the compiler has to preserve what that recorder can observe.

Now suppose enabling the recorder doubles allocations. A profiler may show where the new allocations occur. White should also be able to explain which capture kept the earlier value alive, which reuse opportunity disappeared and where that decision came from in the source. A developer might discover that the recorder only needs an item identifier and a timestamp.

That explanation would be useful to a person writing every line by hand. It would also give an agent a specific hypothesis to test before it starts rewriting the inventory system.

[Koka](https://github.com/koka-lang/koka) is a particularly close precedent. Its [Perceus work](https://www.microsoft.com/en-us/research/publication/perceus-garbage-free-reference-counting-with-reuse/) shows how a compiler can combine precise reference counting and reuse analysis to implement functional transformations in place. A useful comparison would run the inventory update with and without the recorder, count allocations in each implementation, and see whether White can identify the cause of the difference without a developer reading generated code.

### Who owns the work in flight?

One important departure from [Haskell](https://www.haskell.org/onlinereport/haskell2010/haskellch1.html) concerns when work happens. Haskell's non-strict semantics let a consumer demand just the parts of a result it needs. That can be an elegant way to compose a producer and a consumer. It also means that understanding which computation retains a large inventory may require following where its result is eventually demanded. GHC gives programmers [strictness controls](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/strict.html) and supports [linear types](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/linear_types.html) for expressing how arguments are consumed.

Black starts from strict evaluation and observable left-to-right order. Delay is explicit. A calculation saved for later still has to account for what it captures. The aim is to make the timing of work easier to locate in the source, at the cost of asking authors to make demand-driven behavior deliberate. It gives White a starting point for explaining why a value stays alive. It does little on its own to guarantee a small memory footprint.

Resources have lifetimes that the program must respect. Exclusive ownership includes responsibility for cleanup. Borrowing permits temporary access. Shared ownership keeps a value alive under the applicable sharing rules. A callback that consumes the unique transaction it captured can run at most once. A callback that receives a fresh transaction on each invocation can remain reusable.

The same reasoning extends to concurrent work. A server can own a long-lived batch worker. A request can lend data to a child while that child remains within the borrow's lifetime. Handing responsibility for the child to a supervisor cannot make a request's temporary storage live forever. Even after cancellation has been requested, the owner needs to know when the child has actually stopped using that storage.

Rust makes a useful distinction in its standard library. A [scoped thread](https://doc.rust-lang.org/std/thread/fn.scope.html) can borrow local data because it is joined before the scope returns. An [ordinary spawned thread](https://doc.rust-lang.org/std/thread/fn.spawn.html) can outlive its creator, and dropping its join handle detaches it. In Black's proposed task model, safe background work always has a structured owner. The program must account for the worker on successful paths, and the scope must finish cleanup on interrupted ones. The scheduler can decide where that work runs within the lifetime and thread-safety constraints. A task need not occupy its own operating system thread.

These constraints cost something. Some convenient programs will be rejected. A developer may need to give the worker its own data, narrow a capture or choose an explicitly shared representation. In return, the language should make clear whose responsibility the work is, what has to stay alive and when the program can safely move on.

## How much correctness can a program express?

There are several reasonable answers to the question “Did the trade work?” They are worth separating because each catches a different kind of mistake.

A type can distinguish a request to trade from a completed transfer. A module can limit who can construct evidence of completion. A refinement can establish that a quantity is positive, and a dependent type can tie an inventory index to the size of the inventory it addresses. These choices let the program establish facts once and carry them forward.

Then there are properties that span several values. Suppose the seller starts with seven units of an item, the buyer starts with two and the agreed quantity is three.

| Result | Seller | Buyer | Total | What happened? |
| --- | ---: | ---: | ---: | --- |
| Expected transfer | 4 | 5 | 9 | Three units changed hands |
| No change | 7 | 2 | 9 | The trade was ignored |
| Reversed transfer of one unit | 8 | 1 | 9 | An item moved the wrong way |
| Duplicate application | 1 | 8 | 9 | The same quantity moved twice |

Every row conserves the number of items. A proof of conservation could rule out creating extra stock in these two inventories. It would accept all four rows.

The team needs to say how much leaves the seller, how much reaches the buyer and what should happen when a request is retried. Even the right pair of balances says nothing about whether the transfer survives a restart.

Black's design gives authors several ways to express those stronger requirements. Function contracts describe what a caller must establish and what a successful return guarantees. A termination claim adds a separate obligation to make progress under stated assumptions. Class laws let a library require every implementation of an abstraction to preserve a common property. An author can opt into additional verification, and a project can require it in the parts of the system where a mistake is particularly expensive. Once a guarantee is required, a build that cannot establish it has an outstanding obligation.

### Where the proof ends

The proposed verification architecture combines routine reasoning during type checking, proof search, external solvers and explicit arguments such as lemmas or induction. The aim is a small trusted checker. Evidence that relies on an external tool or an assumption has to carry that dependency with it.

An existing Rust team has a credible route to stronger guarantees with [Verus](https://verus-lang.github.io/verus/guide/). It builds on Rust's ownership rules and uses automated theorem proving to check specifications for [a supported subset of Rust](https://github.com/verus-lang/verus). A team whose central problem is proving the inventory arithmetic might reasonably start there. Black has to justify a new language by making that proof useful across more of the development process. When the transfer rule changes, which callers relied on the old result, which previously checked arguments are still valid, and does the proposed release still meet the approved requirement?

A durable trade is a useful limit case. White could reason from a database provider's guarantee that a particular response means the transaction committed under a stated failure model. It cannot deduce what the storage hardware actually did from the name of a function. The provider, its configuration and the assumptions behind that response matter to the claim.

There is a second limit. A server that never confirms a trade satisfies “every confirmation follows a commit.” To rule that out, the team has to specify when a valid request should succeed and what progress it can assume from the provider. An implementation that promptly rejects every request would even satisfy a simple termination requirement.

This is why Black still needs engineers who understand the domain. A checker can make an assumption visible, follow its consequences and sometimes produce a counterexample. The decision that a player is entitled to get their item back after a crash belongs to the people designing the game.

## A correct program can still have too much power

The trade service may need to submit a transfer. Does it also need permission to change account credentials, read private messages or open a connection to an arbitrary host?

The trade service could satisfy every balance and durability property above while quietly sending a copy of each transaction to an analytics service. The balances would still be right. The receipts would still be valid. To say what went wrong, the program needs a way to talk about **authority**.

Black treats authority as a design concern in its own right. As in [Koka's model of effects and handlers](https://koka-lang.github.io/koka/doc/index.html), the service around a pure calculation can describe the operations it needs and supply their interpretation separately. A test can interpret those operations against a simulated ledger in memory. A production server can interpret them against a persistent database.

Four facts matter here. The effect describes the interface the computation requires. The chosen instance identifies which ledger it means. A handler supplies the behavior of that ledger. An authority grant determines which external operations are permitted on which actual resources.

The distinction matters even for a program whose outward effect requirements have all been handled. Somewhere inside, a handler may have performed a real write. A callback may have carried a privileged resource into an otherwise ordinary-looking function. A native library might have opened a connection while initializing itself.

Black's restricted execution model is opt-in. Within it, external authority is denied by default. A trusted host can give the posting component a narrowly defined right to append transfers to the game ledger. The calculation that decides whether a trade is valid can operate entirely on its inputs. A reconciliation service might receive permission to read the ledger without being able to alter it.

The boundary has to mean something at runtime. Giving a component a general SQL interface and asking it to stick to appends would leave the restriction in the hands of its caller. A privileged provider needs a narrow interface, a binding to the intended resource and an enforcement point that can reject unauthorized operations before they happen.

A useful precedent outside the language itself is [Wasmtime's implementation of WASI filesystem access](https://docs.wasmtime.dev/security.html). A host controls which files and directories a guest can access through those APIs. Black aims to bring an analogous question into development and review at the level of application operations. Can the posting component reach anything beyond the approved ledger, and did this change broaden that access? A build-time answer still depends on the runtime actually enforcing the boundary.

Native interoperability makes this difficult. An agreement about memory layout says little about the behavior of foreign code. If an unrestricted native extension can overwrite another component's authority handles, a source-level compartment alone cannot support a credible isolation claim. Some targets may require a trusted mediator or process isolation. If the target cannot enforce a required restriction, White must reject the restricted build or activation and explain why.

## What AI-first means for Black

A coding agent can write an implementation, change its tests, adjust a dependency and generate a persuasive account of the result in one session. The reviewer may have time to read only a fraction of what changed. Giving the reviewer a longer explanation written by the same agent still leaves them with the job of independently checking it.

An experienced maintainer may remember why the old implementation waited. A new hire can ask. An agent may enter the repository with a short task description, a limited amount of context and no reliable account of the design decisions behind the code. All three should be able to ask the toolchain what the current program actually establishes.

That premise shapes the language as well as its tools. A regular, readable source language gives a reviewer a chance to understand a proposed change without learning how the agent produced it. When comparing possible syntax, Black gives soundness first priority, then human readability and maintenance, then machine comprehension, consistency and finally token efficiency. Whether a particular spelling actually helps a model is a question for experiments.

The larger investment is in **semantic observability**. White is intended to retain the facts and decisions it establishes during compilation and expose them through a deterministic, structured interface. An editor, an agent, a debugger and a code review tool should be able to follow the same relationships. White's own authority to check programs, validate evidence and enforce policies must be independent of any language model.

### What an agent should be able to ask

Return to the batching patch. Before changing anything, an agent should be able to start at the point where the server sends a confirmation and ask which guarantee justifies it. The answer might take it through a callback, the contract on a ledger operation, the selected handler and the provider that the production executable actually links.

After its first attempt, the agent needs to know why the change failed. Imagine White can establish these facts at the proposed return point.

| Question | Evidence available for the proposed change |
| --- | --- |
| What must be true here? | The transfer identified by this receipt has already committed to the authorized ledger. |
| What has the worker established? | It accepted an entry into its in-memory queue. |
| Where does the required evidence first become available? | The provider supplies it later, when the worker receives confirmation for this entry. |
| Which change introduced the gap? | The response moved ahead of the wait for the provider. |
| What would refute the guarantee? | A permitted execution in which the service replies, the process exits and the queued entry is lost. |

This is an example of the information a client should be able to assemble. The last row requires an execution model that admits the crash and loss of the queue. Without evidence for a counterexample, White may only be able to report a missing justification.

That difference determines the next useful action. A counterexample calls for a different implementation or a reconsidered requirement. A solver that exhausted its budget may need a lemma. An unsupported foreign call may need a stronger provider contract, isolation or explicit acceptance of a trust assumption. Retrying the same edit in all three situations wastes time and can encourage an agent to delete the very condition it was struggling to meet.

Even a broken build contains useful knowledge. If a change leaves a name ambiguous, White can expose the competing declarations and where each entered scope. It may have no valid answer yet about the generated code. The client should be able to tell which facts belong to this failed attempt and which came from an earlier successful build.

### What the reviewer should see

Now consider the second patch. The agent changes the helper that defines *recorded*. The wording of the contract stays the same. The proof succeeds against the revised definition. Every submitted proof could be valid.

A reviewer needs three answers.

1. Did the evidence establish the claims it was submitted for?
2. Did those claims cover every required path, including failures and cleanup?
3. Are the claims and assumptions still the ones the project approved?

Black's proposed **Protected Change Gate** exists to keep those questions separate. The project retains an independently approved version of the requirements and trust policy. White determines which obligations apply to the candidate. The party submitting evidence cannot decide to omit a difficult branch, silently replace the approved predicate or add a new trusted provider to make an obligation disappear.

Protecting the contract text alone would miss this edit. White needs to follow what the contract refers to, including relevant definitions, selected implementations, assumptions and policies. The useful finding here would be quite specific. Yesterday, establishing the predicate required a database acknowledgement. Today, queue admission suffices. The patch has no independent approval for that change. The proof can stand as evidence about the new predicate while the patch still fails review against the approved one.

There are two legitimate ways forward for the trade service. The team can preserve the original promise by batching writes and waiting for confirmation of each entry before issuing its receipt. Or it can deliberately introduce an asynchronous protocol in which players receive a pending acknowledgement and later learn the outcome. That second decision affects the user interface, retries and recovery. The team may well prefer it. It deserves a review in which everyone knows what they are choosing.

An agent should be able to propose either design. Permission to implement a feature gives it no automatic authority to approve the change in terms.

## Why White reaches from the editor to the running program

White is intended to bring compilation, package management, formatting, static analysis, verification, debugging and profiling into a single toolchain. The reason for the breadth becomes clearer when the same piece of code has to be understood at several different moments.

While editing, the programmer cares about the expression they wrote. During verification, the checker needs to know which operations, ownership transfers and control paths that expression implies. During optimization, the compiler needs to decide how values are laid out and whether a closure or allocation can disappear. During profiling, the programmer wants to get back from a cost in the executable to the decision in the source.

Black Core is the proposed common representation for much of that reasoning. It makes semantic choices explicit while the source relationships are still available. Later stages choose representations and machine operations. A useful White query should be able to cross that boundary in either direction, even when one function has been specialized into several versions or inlined out of existence.

The distinction between static reasoning and runtime observation still matters. White might establish that an update can reuse storage when a particular uniqueness check succeeds. Only observing a run can tell the developer how often it succeeded in last night's match.

### The cost of knowing what changed

Retaining all this information would have limited value if an edit forced the compiler to reconstruct the entire project. White's design calls for incremental work at the level of individual definitions and the facts that depend on them.

Consider a library update that adds a second implementation eligible for a type class. The function that needs the class has the same source. The previously selected implementation also has the same source. Yet the old conclusion that exactly one implementation applies may now be false.

White needs to remember enough about the environment that justified a decision to know when to revisit it. That includes facts about what was absent. A proof can also depend on a target's arithmetic model, a particular external assumption or the authority policy for one executable. Treating every edit as a reason to discard everything would be slow. Reusing a proof after its assumptions changed would be worse.

[Unison](https://www.unison-lang.org/docs/the-big-idea/) offers a useful point of comparison. Its definitions are identified by their content, with references to dependencies contributing to that identity. Human-readable names can change independently. White also needs to reason below the level of files, but a live review has three distinct subjects. Which declaration is the maintainer following across refactors? Which revision justified a particular proof? Which generation is executing right now? Black has yet to settle the persistent representation of those relationships.

This creates a performance target that matters especially for agents. **How long does it take to get from the requested change to an acceptable implementation?** A compiler that responds in milliseconds can still leave an agent guessing at invariants for twenty attempts. Useful measurements include the number of repair attempts, which obligations survive an edit, how often people have to intervene and how much time passes before the change is safe to use.

### Changing a live system

The most demanding version of that question arises when the old program is still running.

Imagine deploying the corrected batcher while a worker owns a transaction, a suspended request borrows an inventory and a native callback is waiting for confirmation. The new implementation checks successfully in isolation. The old one still has work to finish.

[Erlang's code replacement model](https://www.erlang.org/doc/system/code_loading.html) already lets a running system execute both the old and current versions of a module. A fully qualified call targets the current version. This gives a long-lived process a way to cross into new code at a chosen point.

Black has to decide when such a crossing is safe in the presence of live borrows, handlers and proofs about the old implementation. Its proposed default keeps old callers on their existing view of dependencies. Eligible new calls could enter the new generation while existing work retains the code, cleanup paths and assumptions it needs. The runtime could reclaim the old code only after those dependencies expire or are safely retired.

That means a matching signature alone cannot justify redirecting a suspended operation. The new code may interpret a field differently, assume a stronger invariant or expect a grant that the old request never held. A tightened policy also cannot be claimed as effective while old work can still exercise a conflicting privilege.

Under the proposed protocol, publication is atomic with the final checks on the artifact, running generation, approved requirements, policy and live conditions. If another update wins the race, the candidate needs revalidation. If a safe transition requires draining the queue or restarting the service, that is a real constraint on deployment. The exact migration and revocation protocols remain open.

A player who received a confirmation under yesterday's rules has a particularly good reason to care. Publishing today's definition of a receipt cannot retroactively change what the server owed them.

## The same change in Bend 2, Rattle and Black

[Bend 2](https://github.com/bendlang/bend) and [Anthropic's Rattle](https://github.com/anthropics/rattle) are especially relevant because both take seriously the prospect of agents writing substantial programs. The most revealing comparison is to give all three projects the same two failures. First the worker replies too early. Then the author changes what counts as a commit.

### Can the worker reply before the trade is durable?

**Bend 2** gives a team a way to state application laws and require proofs from the implementation's author. Its [bank example](https://bend-lang.com/dl/bank/LAWS.bend.html) goes well beyond balancing an account. It states laws about privacy, authority over other accounts and money held in escrow. The model describes how a request can change the bank and what response it can produce.

For the game, a corresponding model could distinguish queue admission, durable commit and confirmation. A law could forbid a response confirming a trade whose commit is absent from the modeled history. If that history treats every enqueue as durable, an impeccable proof can still miss the crash. The model needs a justified connection to the storage service.

**Rattle** is a research preview of a Rust-like, dependently typed language. Its [program logic](https://github.com/anthropics/rattle/blob/main/rattle/logic/guarantees/README.md) can express a condition that must hold throughout the history of system calls, including on a server that never returns. If the trade protocol can be identified in those calls, the team could require a matching acknowledgement before sending a confirmation.

Rattle's [backend theorem](https://github.com/anthropics/rattle/blob/main/rattle/compiler/backend/refinement/README.md) connects proofs about its intermediate representation, MIR, to covered executions of x86-64 Linux binaries under its model. Its [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains the limits. The frontend's translation to MIR is trusted. Linking a foreign database driver introduces its contracts as assumptions and limits verification of that program to MIR. Even a verified sequence of network exchanges needs a reason to trust the provider's acknowledgement.

**Black** would put the commitment guarantee in the required ledger interface, then ask White to trace the selected implementation, the evidence for its promise and the grant that allows it to write. An in-memory test provider might be entirely appropriate for checking trade arithmetic and wholly inadequate for a production durability claim. White should tell the reviewer where that distinction enters the build. Black has no verified backend theorem comparable to Rattle's. Explaining how the compiler transformed a function is a different achievement from proving that the transformation preserves its meaning.

### Can an author change the rules and still pass?

[Bend's guide](https://github.com/bendlang/bend/blob/main/guide/GUIDE.md) recommends a division of labor in which a human owns the application laws and an agent supplies the code and proofs. Its checker rejects a `PROOF.bend` file that skips the adjacent `LAWS.bend`. That is a concrete defense against omitting the laws. The harder case here leaves the law file in place and changes a definition the law uses.

Rattle also draws a deliberate boundary. Its threat model requires review of the specifications and the lemmas they import. A reviewer can therefore ask what the contract assumes about a successful provider reply, even when they have no reason to inspect each individual proof step.

Black aims to make preservation of the **previously approved meaning** a routine part of reviewing a candidate. A changed dependency should bring the affected guarantee back into review. White would have to establish preservation under the project's policy or require separate approval for the revision. When neither is available, the candidate stays out of the protected release.

A team can already combine a verifier, a review process and deployment controls. The open question for Black is whether sharing the compiler's knowledge across those activities catches changes people would otherwise miss, with less work spent reconstructing the evidence. That is a measurable claim. Bend and Rattle have published implementations to inspect. Black still has to build one.

## What Black has to prove

The hardest risk is that the combined cost of expressing requirements, satisfying the checker and maintaining evidence will exceed the value engineers get back. A language can make a small verified example look effortless while moving a great deal of work into the library, the trusted runtime or the person who wrote the first set of lemmas.

A convincing demonstration would put a working trade service in the hands of an independent developer.

Give them the batching request. Let them write the patch themselves or hand it to an agent. Have them try the premature confirmation, a version that quietly weakens the definition of a commit and one that asks for broader database access. Give them a native provider whose behavior White cannot establish. Then let them implement a correct batcher and deploy it with trades in flight.

The failures ought to be different, and the explanations ought to tell the author what would resolve each one. The correct version has to remain practical to write, compile quickly enough to iterate on and deliver the performance improvement that motivated the work.

Compare that experience with the same tasks performed without White's structured feedback. Measure which bad changes got through, which legitimate changes were blocked, how much work went into the original specification and how long subsequent changes took. Repeat with unfamiliar developers and different agents. If only the people who built the checker can interpret its answers, the project has missed a central goal.

The comparisons above draw on the projects’ public documentation as of December 2026. The experiment is still ahead. The proof system needs a precise trusted foundation. The compiler needs to show it can retain useful evidence at a reasonable cost. Restricted execution needs enforceable boundaries on actual targets. Live replacement needs a runtime that can preserve the obligations of old code while new code takes over.

The point of building Black is to give the next engineer room to rethink the entire implementation and still know, before the change goes live, whether the server will keep its promise to the player.
