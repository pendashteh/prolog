# Prolog is a cheat code — and nobody told you

Most programmers learn Python, JavaScript, maybe some C. They learn to *tell the computer what to do*. Prolog does something different: you tell it *what is true*, and it figures out what to do on its own.

That sounds abstract. It isn't. Here are four problems you've probably encountered — at home, at work, on a trip — where Prolog makes you look like a wizard and Python makes you write an algorithm.

---

## The grocery problem

It's 6pm. You want to cook dinner. You have eggs, spinach, pasta, garlic, cheese, and tomatoes in the fridge. You've had frittata twice this week already. You want something under 600 calories and on the table in 30 minutes.

In Python, you write a filter pipeline. Check ingredients. Check calories. Check time. Check history. It works fine.

But now your partner asks: *"what's the one ingredient I could buy on the way home that would unlock the most new meals?"*

Python can't answer that without a completely different function. You'd need to invert your filter — loop over every possible ingredient you *don't* have, re-run the query for each, count results, return the best.

In Prolog, you just ask:

```prolog
?- \+ have(X), can_cook_if_had(X, Meals), length(Meals, N).
```

The same rules that answer "what can I cook?" automatically answer "what would change that answer?" — because the knowledge is in the *rules*, not baked into a pipeline. Prolog runs the rules backwards.

---

## The hiring problem

A candidate lists "Next.js" on their CV. The job requires "JavaScript." Do they qualify?

Any experienced recruiter knows the answer is yes — Next.js implies React, which implies JavaScript. These implications are transitive and everyone in the industry knows them intuitively.

In Python, encoding this means writing a graph traversal. You build an adjacency list of skill implications, run BFS, expand each candidate's skill set into a full closure, then check for overlap with the role requirements. That's 30–40 lines before you've even started on the matching logic.

In Prolog, you write this once:

```prolog
knows(Person, Skill) :- has_skill(Person, Skill).
knows(Person, Skill) :- has_skill(Person, X), implies(X, Skill).
```

Every query automatically chains implications to any depth. Add `implies(nextjs, react)` and `implies(react, javascript)` as facts, and the inference propagates through the whole system for free — no traversal code, no BFS, no visited sets.

The deeper point: HR systems in large organisations have thousands of these implication rules. In Python each one adds complexity. In Prolog each one is just another line.

---

## The travel problem

You need to get from Sydney to London. Your budget is $800. You want at most two stopovers. And you'd rather not route through Frankfurt, which currently has a travel advisory.

A basic Python solution works — recursive DFS with early exits. But watch what happens as requirements grow:

- Add "no red-eye legs" → new parameter, new condition inside the recursion
- Add "prefer Star Alliance flights" → another parameter
- Add "I have lounge access in Dubai, factor that in" → now you're rethinking the data model

Each new constraint in Python means modifying the function signature, the recursion body, and potentially the data structures. The constraints aren't composable — they're woven into the algorithm.

In Prolog, a new constraint is a new *fact or rule*. It doesn't touch the search logic. The search logic is the language runtime — you never wrote it.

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
```

That's the *entire* search, with constraints, with loop prevention, with budget tracking. Change `3` to `2`. Add `\+ redEye(From, Next)`. Each modification is surgical and isolated.

---

## The trading problem

This one matters most in professional settings.

You manage a portfolio. Every morning you need to decide what to sell, but the decision involves simultaneous overlapping rules:

- **Wash-sale rule**: don't sell at a loss within 30 days of buying the same stock back
- **Tax-loss harvesting**: realise losses before year-end if you're in a high bracket
- **Rebalancing**: sell overweight positions regardless of gain/loss
- **Risk flags**: analyst downgrades, earnings warnings, sector rotation signals

In Python, these rules all end up as `if`-blocks inside a `for`-loop over your holdings. They work — until regulations change. Then a compliance team needs to find the right block, understand the surrounding logic, and make a careful edit without breaking the other rules. The rules are *entangled with the iteration*.

In Prolog, each rule is a named, isolated clause:

```prolog
should_sell(Stock, rebalance)  :- holding(Stock,_,_,_), overweight(Stock).
should_sell(Stock, risk)       :- holding(Stock,_,_,_), risk_flag(Stock).
should_sell(Stock, tax_loss)   :- holding(Stock,_,bought(D),loss), recent(D).
should_sell(Stock, wash_sale)  :- ..., recently_sold(Stock), \+ 30_days_clear(Stock).
```

A new regulation from the SEC? Add a new clause. It can't break the others because there are no others to break — each rule stands alone. A compliance team can *read* the rules in plain logic, not trace through imperative code.

---

## So why doesn't everyone use Prolog?

Because for most tasks, it's not the right tool. Prolog is poor at arithmetic, I/O, data manipulation, APIs, and anything that's *not* fundamentally about logical inference over structured knowledge. It has no ecosystem to speak of in 2025.

But the ideas it pioneered — constraint satisfaction, unification, backward chaining — are everywhere. Every SQL query is Prolog thinking. Datalog, the query language behind graph databases like Datomic and XTDB, is Prolog's direct descendant. TypeScript's type inference engine uses unification. Rust's borrow checker is a constraint solver.

The reason to understand Prolog isn't to use it. It's to recognise the class of problem where *declaring what is true beats writing an algorithm* — and to reach for the right tool (or library, or paradigm) when you hit one.

---

*These examples were built around the classic Zebra Puzzle pattern — a constraint satisfaction problem that Prolog solves in ~30 lines of declarations, and Python solves in 150+ lines of nested loops. The everyday versions are less dramatic, but the gap in how you think about the problem is identical.*
