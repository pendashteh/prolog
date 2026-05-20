# Prolog is a cheat code — and nobody told you

> Have you ever asked a question like one of these?
>
> *"What can I cook tonight with what's in my fridge — and what's the **one** thing I could buy to unlock the most new meals?"*
>
> *"Which candidates actually qualify for this role once you factor in implied skills?"*
>
> *"Find me a flight home under $800, with no more than two stops, avoiding Frankfurt."*
>
> *"When can all six of us meet — across three timezones — with at least one moderator present?"*
>
> *"What should I sell today given wash-sale rules, tax windows, and that analyst downgrade?"*

These aren't trick questions. They're Tuesday. And they share something in common: they're all **constraint satisfaction problems** — find the answer that satisfies a set of rules simultaneously.

Python solves them. Eventually. With loops, flags, recursive functions, and the quiet sense that you're building a small bespoke solver every single time.

Prolog just... answers them. Because in Prolog, you don't write a solver. You write the rules, and the solver is the language itself.

---

## The grocery problem

It's 6pm. You have eggs, spinach, pasta, garlic, cheese, and tomatoes. You've had frittata twice this week. You want something under 600 calories, on the table in 30 minutes.

In Python, you write a filter pipeline — check ingredients, check calories, check time, check history. It works.

Then your partner texts: *"what's the one thing I could grab on the way home to unlock the most new meals?"*

Python can't answer that without a completely different function. You'd need to invert your filter: loop over every ingredient you *don't* have, re-run the query for each, count results, rank them. That's a new algorithm for a question that feels like it should be the same question.

In Prolog:

```prolog
% declare what makes a meal valid
can_cook(Meal) :-
    recipe(Meal, Ingredients, Cals, Mins),
    maplist(have, Ingredients),      % all ingredients present
    Cals =< 600, Mins =< 30,
    \+ had_this_week(Meal).          % not eaten recently

% ask it backwards — what would I need to buy?
?- \+ have(X), can_cook_if_had(X, Meals), length(Meals, N).
```

The same rules that answer *"what can I cook?"* automatically answer *"what would change that answer?"* You wrote the knowledge once. Prolog runs it in any direction you ask.

---

## The hiring problem

A candidate lists Next.js on their CV. The job requires JavaScript. Do they qualify?

Any experienced recruiter says yes — Next.js implies React, which implies JavaScript. These implications are transitive, and everyone in the industry knows them intuitively.

In Python, encoding this means writing a graph traversal. Build an adjacency list of skill implications, run BFS, expand each candidate's skill set, then check for overlap with requirements. That's 30–40 lines before you've touched the actual matching logic.

In Prolog, you write this once and never touch it again:

```prolog
implies(nextjs, react).
implies(react, javascript).
implies(typescript, javascript).
implies(pytorch, python).

knows(Person, Skill) :- has_skill(Person, Skill).
knows(Person, Skill) :- has_skill(Person, X), implies(X, Skill).

qualifies(Person, Role) :-
    findall(S, requires(Role, S), Reqs),
    maplist(knows(Person), Reqs).
```

Add a new implication — `implies(vue, javascript)` — and it propagates through every query, every role, every candidate in the system instantly. No traversal code, no visited sets, no BFS. The inference *is* the language.

---

## The scheduling problem

This is the one that breaks people.

You need to schedule a one-hour meeting. Six attendees, three timezones — Sydney, London, New York. Each person has recurring commitments and personal blackout windows. And there's a hard constraint nobody thinks to encode until it bites them: **at least one moderator must be available**, or the meeting is pointless regardless of who else shows up.

In Python you typically reach for something like `itertools.product` over time slots, then filter. But the moderator constraint is a *global* condition — it doesn't apply to individual attendees, it applies to the *combination*. You end up with nested loops, aggregate checks after the inner loop, and a growing stack of conditions that each touch different parts of the data.

In Prolog, the moderator constraint is just another rule — and it composes cleanly with all the others:

```prolog
% time slot facts (UTC)
slot(monday, 9).  slot(monday, 10). slot(monday, 14).
slot(tuesday, 8). slot(tuesday, 15).

% who is free when (converted to UTC)
free(alice,   monday, 9).   % Sydney — moderator
free(bob,     monday, 9).
free(carol,   monday, 9).   % London — moderator
free(dave,    tuesday, 15).
free(eve,     monday, 9).
free(frank,   monday, 9).

moderator(alice).
moderator(carol).

% the rule
valid_slot(Day, Hour) :-
    slot(Day, Hour),
    % all attendees are free
    forall(member(P, [alice,bob,carol,dave,eve,frank]),
           free(P, Day, Hour)),
    % at least one moderator is free
    member(Mod, [alice,bob,carol,dave,eve,frank]),
    moderator(Mod),
    free(Mod, Day, Hour).

?- valid_slot(Day, Hour).
% Day = monday, Hour = 9.
```

Now add a new constraint — *"no meetings before 10am for anyone with school pickup"*. One new fact: `school_pickup(dave)`. One new line in `valid_slot`. Every prior logic stays untouched.

The Python equivalent has you passing new parameters into a function that's already doing too much, or splitting it into helpers that need to share state. The constraints aren't composable. They accumulate.

---

## The travel problem

Sydney to London. Budget $800. At most two stopovers. Avoid Frankfurt — travel advisory.

A Python solution works. Recursive DFS, early exits. But watch what happens as requirements grow:

- *"No red-eye legs"* → new parameter, new condition inside the recursion
- *"Prefer Star Alliance"* → another parameter, another check
- *"I have lounge access in Dubai, factor that in"* → now you're rethinking the data model

Each constraint in Python means modifying the function signature, the loop body, and potentially the data structures. The constraints are woven into the algorithm. There's no seam to cut.

In Prolog, a new constraint is a new line. The search logic — backtracking, loop prevention, pruning — is the runtime. You never wrote it and you never need to modify it.

```prolog
route(Dest, Dest, _, _, _).
route(From, Dest, Budget, Visited, Stops) :-
    Stops < 3,
    flight(From, Next, Cost),
    Cost =< Budget,
    \+ advisory(Next),
    \+ member(Next, Visited),
    Remaining is Budget - Cost,
    route(Next, Dest, Remaining, [Next|Visited], Stops+1).

?- route(sydney, london, 800, [sydney], 0).
% sydney → singapore → dubai → london ✓
```

Add `\+ red_eye(From, Next)`. Done. Nothing else changes.

---

## The trading problem

Every morning: what should I sell? The answer involves simultaneous overlapping rules —

- **Wash-sale**: don't sell at a loss if you've repurchased the same stock within 30 days
- **Tax-loss harvesting**: realise losses before year-end if you're in a high bracket  
- **Rebalancing**: sell overweight positions regardless of gain/loss
- **Risk flags**: analyst downgrades, earnings warnings, sector signals

In Python, these rules end up as `if`-blocks inside a `for`-loop. They work — until regulations change. Then a compliance team finds the right block, reads the surrounding logic carefully, makes a surgical edit, and hopes nothing else depended on the ordering.

The rules are entangled with the iteration. You can't read one without reading the other.

In Prolog, each rule is a named, isolated clause:

```prolog
should_sell(Stock, rebalance) :- holding(Stock,_,_,_), overweight(Stock).
should_sell(Stock, risk)      :- holding(Stock,_,_,_), risk_flag(Stock).
should_sell(Stock, tax_loss)  :- holding(Stock,_,bought(D),loss), recent(D).
should_sell(Stock, wash_sale) :- holding(Stock,_,_,loss), recently_sold(Stock).
```

A new SEC regulation? Add a new clause. It cannot break the others — there's no shared state, no loop it hooks into, no ordering dependency. A compliance team can *read* these as rules, not reverse-engineer them from code.

---

## The punchline

Here's the starkest possible version of what's happening. Say you want to find all pairs of people in a group who share at least one hobby.

**In Prolog — one line:**

```prolog
?- hobby(A, H), hobby(B, H), A \= B.
```

Prolog finds every valid `(A, B, H)` combination automatically. No loops. No nested iteration. You declared what *shares a hobby* means, and asked for everything that satisfies it.

**In Python — pick your approach:**

```python
# The readable way (~8 lines)
pairs = []
for a in people:
    for b in people:
        if a != b:
            if set(hobbies[a]) & set(hobbies[b]):
                pairs.append((a, b))

# The "Pythonic" way (~3 lines, but now it's a puzzle)
from itertools import combinations
pairs = [(a, b) for a, b in combinations(people, 2)
         if set(hobbies[a]) & set(hobbies[b])]

# The "actually correct" way (deduplication, ordering, no self-pairs)
# ... which is what the Prolog query already handles
```

Three Python versions, each with a different tradeoff, each requiring you to think about iteration, deduplication, and set operations. The Prolog query has none of those concerns — because you never asked it *how* to find the answer. You only told it *what* an answer looks like.

---

## So why doesn't everyone use Prolog?

Because for most work, it's the wrong tool. Prolog is poor at arithmetic, I/O, data wrangling, APIs, and anything that isn't fundamentally about logical inference over structured knowledge. Its ecosystem in 2025 is minimal.

But the ideas it pioneered are everywhere. Every SQL query is Prolog thinking. Datalog — the query engine behind graph databases like Datomic and XTDB — is Prolog's direct descendant. TypeScript's type inference uses unification. Rust's borrow checker is a constraint solver. Prolog's fingerprints are on the tools you already use daily.

The reason to understand it isn't to write it. It's to recognise the class of problem where **declaring what is true beats writing an algorithm** — and to stop reinventing constraint solvers in Python one `if`-block at a time.

---

*The through-line in all these examples is the same pattern as Einstein's Zebra Puzzle — a classic logic problem that Prolog solves in ~30 lines of plain declarations, while Python needs 150+ lines of nested permutation loops with hand-crafted pruning. The everyday versions are less dramatic. The gap in how you think about the problem is identical.*
