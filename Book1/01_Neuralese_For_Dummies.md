# Seeds of Logic
## A walkthrough of Neuralese

*A listener wants piano. The room votes for drums. Can a machine send a single message that lets someone else make the right choice in either setting?*

**Reading path** · Sections 01–03 build the rule system. Sections 04–06 train and translate a message. Sections 07–09 compose the learned operation and prove its range. Sections 10–12 connect it to AI research, decode the notation and give the full recipe.

## 01 / The seed

The [*Theory of Everything* blog](https://finaltheory.wordpress.com/) begins with a claim about rules. Every rule has an exception, and that claim supplies its own exception. The author then surrounds a familiar expression with two marks. Keep the expression intact. Record the larger setting on one side and its known exceptions on the other.

```text
@ (current formula) &
```

Read **@** as the rest of the universe beyond the expression, including influences we have yet to identify. Read **&** as the exceptions we can name. An empty right side says what we have recorded so far. Tomorrow’s discovery might fill it.

This is the origin seed for our walkthrough. The scaling question is precise. **How much of a situation can one representation carry, and how can another mind or machine recover the part that matters here?** We will follow that question from a handwritten rule to a network of learned messages. We are using the blog as a conceptual starting point. The historical record for the AI methods comes from the research papers linked throughout.

### Five pages, one starting point

| Page | What it contributes |
|---|---|
| [The Theory of Everything](https://finaltheory.wordpress.com/) | Proposes rules and exceptions as a unifying pattern. Its overarching rule makes itself the exception. The page illustrates its notation with the Einstein field equations and Planck scales. |
| [About](https://finaltheory.wordpress.com/about/) | Envisions a shared, open encyclopedia. For each phenomenon, record the rule and the conditions under which it changes. |
| [Primary Rule and Examples of Fundamental Rules of Subjectivity in Format](https://finaltheory.wordpress.com/primary-rule-and-examples-of-fundamental-rules-of-subjectivity-in-format/) | Gives rules and exceptions addresses. Individual and group perspectives can exchange precedence. A subject shapes the surrounding world and is shaped by it. |
| [Human Nature and the Roll of Technology in our Survival](https://finaltheory.wordpress.com/human-nature-and-the-roll-of-techonogly-in-our-survival/) | Uses a shared fire to ask how a tool can spread reason through generosity. It argues for sharing knowledge openly and against imposing a viewpoint through force or deception. |
| [Words to Live by](https://finaltheory.wordpress.com/166-2/) | Pairs knowledge, wisdom and strength with independent judgment, accountability for the past and resolve about the future. |

The first three pages supply the technical starting point. The last two give us a reason to make the machinery inspectable. A listener should be able to ask why the music changed.

### A rule you can hear

A music room has two recordings, **piano** and **drums**. Mara chooses piano. Three people vote for the room track. Two vote for drums and one for piano. The room has agreed that personal headphones follow the listener and shared speakers follow the vote.

```text
@ (play the listener’s choice) & (use the vote on shared speakers)
```

In the original subjectivity example the group can take precedence over the individual. We still need a way to decide when. Here the playback device supplies that condition. The setting, voting procedure and tracks are our teaching example. Here, changing the device alone changes the right answer. Neither preference has changed.

**Try it in your head.** Suppose both sides choose piano. The device still selects a different source, yet the same recording plays. Observing the final track alone cannot tell us which rule fired. This will matter when we try to translate a vector.

## 02 / Give the exception an address

The blog uses two templates. An exception receives its own address. A rule can point to it, and the exception can have exceptions of its own.

```text
@(P(Rt)nE)       rule
@(EP(Rt)nE)      exception
```

Here `P` identifies a family, `Rt` gives the kind of rule, `n` gives its two-digit priority and the final `E` introduces any linked exceptions (`ExceptionRef ::= PrimaryID RuleType Priority "E"`). An initial `E` marks an exception record. The source also sketches compact identifiers in prose. We will regularize the spelling so a reader can follow every link.

### Define the machine’s job

Use `u` for the personal choice, `v` for the group choice and `q` for the device. The code `q = 0` means headphones and `q = 1` means speakers. We need **two kinds of order**. The calculation order tells us when information becomes available. The decision rule tells us whose choice governs. A larger node number means later in this guide.

| Address | Job | Result in the opening scene |
|---|---|---|
| `@(Music(RP)00E)` | Set the goal and the allowed tracks. | Choose one track. |
| `@(Music(DEF)01E)` | Read both choices and the device. | `u = piano, v = drums, q = 1` |
| `@(EMusic(GATE)02E)` | Test whether the device is shared. | True |
| `@(Music(PRERF)03EMusicGATE02E)` | Start with `u`. Follow the named exception when it fires. | Use `v`. |
| `@(Music(RF)04E)` | Return the chosen track. | Drums |
| `@(Music(AUDIT)05E)` | Check that the chosen value came from the authorized source. | Group vote confirmed. |

Read the long address from left to right. `Music` is the family. `PRERF` means a default that can yield to an exception. `03` places it after the standalone test `02`. The suffix `EMusicGATE02E` directs the reader to `@(EMusic(GATE)02E)`. The link names the test. The test supplies the truth value. *(In larger proof encodings such as SL-UPSN, an exception `@(E...)` may either stand alone at an earlier priority `Pri(E) < Pri(PRERF)` linked via `⇒`, as here, or be co-located inline inside the same node at `Pri(E) = Pri(PRERF)` immediately beneath the `PRERF` bound it refines.)*

### Make the boundary explicit

For a complete ballot we can write the whole decision in one line. With numeric track codes the second expression gives the same result.

```text
choose(u, v, q) = u if q = 0, otherwise v if q = 1
                = (1 − q)u + qv        for q in {0, 1}
```

A missing vote on shared speakers changes the problem. We can record **pending** and ask for the missing ballot. A missing vote on headphones leaves the personal decision available. The arithmetic expression expects both numbers, so a program must check the selected input before trying to multiply missing data by zero.

**What survived the compression?** The equation retains the choice for valid inputs. The addresses retain the reason, the scope and the path to repair missing evidence. We need both if we want to explain a decision.

## 03 / Read a graph as a sentence

A longer rule system reuses facts. Give each fact one home, then point to it wherever it is needed. The following graph uses the same six records. The short names `N00` through `N05` are local labels. The longer addresses identify their meaning. A larger graph can give each room its own family of labels, so the same small procedure can be reused without confusing one ballot with another.

1. **N00 · Set the rule** — Choose one recording.
2. **N01 · Bind the facts** — Personal piano, group drums.
3. **N02 · Check the device** — Speakers activate the gate.
4. **N03 · Apply the exception** — Use the group preference.
5. **N04 · Return the choice** — Play drums.
6. **N05 · Audit the route** — Compare with the ballot.

| Link | How to read it | Music example |
|---|---|---|
| `A → B` | B consumes a result from A. | The device reading feeds the test. |
| `A ⇒ B` | A supplies an exception condition for B. | Shared playback switches the source to the vote. |
| `A ↦ B` | A fills an input slot of a reusable rule B. | A particular vote tally supplies `v` to an already defined selector. |
| `A ⊣ B` | The two claims cannot hold together in this setting. | Speakers require drums, yet a proposed output says piano. |
| `A ↺ B` | A failed check points to the step to revisit. | A missing tally sends the reader back to the ballot. |

For this run, `N01 → N02` supplies the device, `N01 → N03` supplies the choices and `N02 ⇒ N03` tells the selector when to override its default. The result travels through `N03 → N04 → N05`. At `N05` the checker also needs the original inputs from `N01`.

The calculation proceeds forward. A repair starts a new run after input changes. A slot can be filled later because the abstract rule was already defined for any valid value. Keeping these links distinct lets us check that a conclusion never supplies its own evidence.

### A six-field record

```text
N03 = [Gate, Music, Select, 03, CONDITIONAL, {N01,N02} -> {N04}]
```

Read this aloud. “This is a choice in the music domain. Apply the selector at step three. Its result depends on supplied inputs. Read the facts and the override test, then pass the result to the output.” The fields record **claim shape, subject (`Material` in mathematical SL-UPSN graphs), operation (`Tool`), order (`Priority`), status (`ClosureStatus`) and links (`InEdges -> OutEdges`, accepting either ASCII `->` or Unicode `→`)**. This is a vector in the everyday sense of an ordered record. Every field has a meaning assigned by a writer.

The operator below is defined for every valid triple. A claim about tonight’s actual track still needs tonight’s input. That distinction prevents a reusable rule from quietly turning into an observation.

| Mark | Question to ask |
|---|---|
| `[[C:Select]]` | What result was derived inside the system? Here it is the two-case selector identity. |
| `[[E:VotePolicy]]` | What rule did we import? Here it is the room’s published voting procedure. In a proof it could be a cited theorem. |
| `<<S:Ballot>>` | What must a caller supply for this instance? Here it is the actual ballot. |

A **socket** is an explicitly named input with a contract. If the rule needs an authenticated ballot, a count from another session fails the contract even if it happens to name the right track.

| Status in a compact record | What the reader has |
|---|---|
| `CLOSED_INTERNAL` | A derivation from the definitions and internal results. This can be a proved implication. |
| `CLOSED_MOD_EXT` | A derivation using named external results. Check their hypotheses at the point of use. |
| `CONDITIONAL` | An implication whose application still depends on a stated premise. |
| `EXTERNAL_SOCKET` | An imported fact or published result, with a source and conditions of use. |
| `USER_PREMISE_SOCKET` | A premise the caller must supply or establish for the intended conclusion. |

These labels record the writer’s assessment. To verify it, follow the incoming links and check the argument. A supplied premise has a scope. An internal deduction inherits the dependencies it uses. Preserve those dependencies even if a later summary shows only the result.

### Read a compact block

The following conventions extend the blog’s two identifier templates. They let us write a long process in a small space. The symbols belong to an explicit notation that humans can read and machines can parse.

```text
@(Music(PRERF)03EMusicGATE02E)
  !!execT100 $. /q in {0,1}
  =sub$. ls[u,v] from @@(N01)
  If @@(N02) Then:
      =subX$. chosen := v
  Else:
      chosen := u
  If chosen is missing Then:
      Else -> RouteRepair(N01)
  Else:
      @@(N04) := chosen
```

*(Or equivalently on a single guard line: `If chosen_present Then: @@(N04) := chosen` / `Else -> RouteRepair(N01)`.)*

Start at the current room, reject unknown devices, bring the two local choices into scope, follow the test, and return the selected track or request the missing input. **The punctuation has now done its job.** We know exactly which behavior a learned system should reproduce.

## 04 / How much meaning must travel?

Separate the job across two agents. The **sender** sees both preferences and has no access to the device. The **receiver** knows the device and has no access to either preference. The sender can transmit one message before the receiver chooses. Assume both choices are present throughout the neural experiments.

| What the sender sees | If asked for headphones | If asked for speakers |
|---|---|---|
| Piano, piano | Piano | Piano |
| Piano, drums | Piano | Drums |
| Drums, piano | Drums | Piano |
| Drums, drums | Drums | Drums |

Cover the first column. The two possible replies still identify the sender’s entire row. Keep the first column covered and hide either reply. Two rows become indistinguishable.

**A lower bound.** Suppose two different rows produced the same transmitted message. The rows differ in at least one column. In that setting the receiver would see exactly the same input but would need to give two different answers. Perfect deterministic performance is impossible under that collision. Four distinct messages suffice, and at least four are required.

A fixed-length binary code therefore needs two bits. A single real coordinate with four distinguishable levels could also carry four states if the decoder can separate them. Two floating-point numbers use more storage than two bits. The lower bound concerns distinguishable alternatives.

### Change who sees what

Give the sender the device first and it can send just the selected track. Two possible messages now suffice. Or keep the original information split and evaluate only cases where the two sides agree. A receiver using the personal choice alone would look perfect.

These are useful experiments because they show **why a protocol takes its shape**. The task, the information split and the questions we test all matter. The sender in our original setup must preserve both possible answers because the next question is still unknown.

## 05 / Let the agents learn the message

The blog gives the exception a name. In this experiment we give the two agents examples of successful decisions and leave the values crossing the channel open to learning. The label **Neuralese** follows the research usage in [Andreas, Dragan and Klein](https://aclanthology.org/P17-1022/), who studied how to translate learned messages between agents.

Use **−1 for piano** and **+1 for drums**. Write the two choices as a column `x = [u, v]ᵀ`. The sender has four adjustable numbers in a matrix `A`. The receiver has four more in `B`. Both begin with small pseudorandom values. A superscript `ᵀ` turns a row into a column. We count the two receiver rows starting from zero.

```text
m = tanh(Ax)                 sender produces two numbers
z = Bm                       receiver computes two scores
p = 1 / (1 + exp(−z[q]))     model probability for drums
r = 2p − 1 = tanh(z[q]/2)    signed output for the next stage
```

A matrix row mixes the two inputs using a weighted sum. The function `tanh` squeezes that sum into the interval from −1 to +1. The receiver reads one score using `q`. A positive score selects drums, a negative one selects piano, and zero records a tie. The model probability is an output of this training objective. It carries no independent guarantee of calibration.

### What we designed and what training discovered

We chose the two track codes, both input slots, the device switch, the size of the channel and the scoring rule. Training adjusts the eight weights. The training data never specify what the two numbers in a message should be. This experiment learns **how to communicate two alternatives**. The choice of whose preference governs is already in the task and the receiver’s switch.

For each of the four rows, ask both questions. The target sign `y` is the correct track. The cost of one answer is `log(1 + exp(−y z[q]))`. A confident error is expensive. Gradient descent adjusts the weights in the direction that reduces the mean cost over the eight questions. The error travels through the receiver and back across the channel to the sender. Foerster and colleagues describe this principle in [work on differentiable communication](https://arxiv.org/abs/1605.06676).

### One complete transmission

After 400 updates with initialization seed 7, the two learned matrices are approximately

```text
A = [ −0.891752   1.865894 ]     B = [ −1.556751   5.570846 ]
    [  1.844001   0.937774 ]         [  5.376055   1.334489 ]
```

Mara’s choice and the vote give `x = [−1, +1]ᵀ`. Multiply, squeeze, then read.

```text
Ax       ≈ [ 2.757646, −0.906227 ]
m        ≈ [ 0.991983, −0.719317 ]
Bm       ≈ [−5.551472,  4.373033 ]
P(drums) ≈ [ 0.003867,  0.987544 ]
```

The receiver gets one pair of numbers. On headphones it plays piano. On speakers it plays drums. **The switch happens at the receiver.** The sender never needed to know which device was connected.

### A second kind of vector

`[Gate, Music, Select, …]` lists facts about a procedure. `[0.991983, −0.719317]` is the output of a fitted function. In the first representation a person designated a place for the gate. In the second, both receiver rows mix the two coordinates. Writing a rule as a row of numbers would give us a chosen code. Learning changes which codes the agents use.

Where did the seed go? The setting `@` has become a finite set of observations distributed between the agents. The default is the first question the receiver can answer. The known exception `&` selects the second question. The learned message carries the information needed for both answers. The explicit graph keeps the explanation of who has authority to choose.

We can now compare the two representations by asking whether each device gets the track it should.

## 06 / Translate by changing the question

You intercept the pair `[0.991983, −0.719317]`. The speakers play drums. Does the message mean “play drums”? Plug in headphones without changing the message. The same receiver now chooses piano. A better translation for this pair is **“Personal choice, piano. Room choice, drums.”**

To get there systematically, send each message to the receiver twice. Keep the message fixed and vary only what the receiver knows. Record the probability for drums on each device. This pair of responses is a small, measurable description of what the message does.

| Message, rounded | Headphones | Speakers | Shortest row description |
|---|---:|---:|---|
| `[−0.751, −0.992]` | 1.26% | 0.47% | Both choose piano. |
| `[+0.992, −0.719]` | 0.39% | 98.75% | Personal piano, room drums. |
| `[−0.992, +0.719]` | 99.61% | 1.25% | Personal drums, room piano. |
| `[+0.751, +0.992]` | 98.74% | 99.53% | Both choose drums. |

For a proposed English reading, write the two predicted answers using 0 for piano and 1 for drums. “Play drums everywhere” predicts `[1,1]`. The personal-piano reading predicts `[0,1]`. For our second row the sum of squared differences from the two model probabilities is about **0.9924** for the first reading and **0.00017** for the second. The test requires a candidate to answer both questions.

The 2017 [*Translating Neuralese*](https://aclanthology.org/P17-1022.pdf) paper goes further. It matches messages across protocols by comparing what a listener would infer about the world. Our two-output test compares actions. Because every row has a unique pair of answers, those actions identify the row here. In a richer world several beliefs could produce the same action. A receiver could pick drums while knowing nothing about the vote margin.

### Three interventions

1. **Change the device.** The same message can support two different actions. This isolates the role of the receiver’s context.
2. **Swap the sender’s preferences.** Substitute the message for `[v,u]`. The two disagreement rows reverse their outputs. The two agreement rows stay correct. Four of eight decisions survive.
3. **Mute the message.** Send `[0,0]`. The bias-free receiver outputs two zero scores. All eight decisions are ties. A uniform random tie-breaker would give four correct in expectation.

A message may correlate with an action even when a receiver ignores it. Changing the channel while keeping the receiver’s other information fixed tests whether that channel affects behavior. See [Lowe and colleagues](https://arxiv.org/abs/1903.05168) for a concrete example of that pitfall.

### Rotate the language

Imagine turning a map by a quarter turn and turning your reading grid by the same amount. The addresses on paper change. The route stays the same. A rotation matrix `R` lets us do exactly this at the channel boundary.

```text
m′ = Rm                 change the transmitted coordinates
B′ = B Rᵀ               change the receiver’s reading grid
B′m′ = B Rᵀ Rm = Bm     since Rᵀ R = I
```

At 90° the opening message becomes `[0.719317, 0.991983]`. With a matching receiver all eight scores stay the same up to rounding. With the old receiver only four decisions remain correct. This rotation is applied after the sender’s nonlinear function.

**An interpretation needs a reference frame.** For this protocol, the two questions and the trained reader give each message its operational meaning. We can change both coordinates while preserving every answer.

## 07 / Make one answer another agent’s input

Imagine two rooms sharing a broadcast channel. Each room follows its own headphone or speaker setting. A producer chooses the left room or the right room for the final broadcast. The producer has just inherited the original problem with different nouns.

At the first level we put the preferences into two identical sender–receiver pairs. Each receiver passes on its continuous value `r`. The next sender receives `[r_left, r_right]` and uses the same learned matrix `A`. Its receiver uses the producer’s switch. We decode the sign only at the end. No intermediate stage writes a track name.

### A successful relay

| Selector | Input pair | Switch | Signed result |
|---|---|---|---:|
| Left room | Piano, drums | Speakers | +0.975088 |
| Right room | Drums, piano | Speakers | −0.975088 |
| Producer | +0.975088, −0.975088 | Left | +0.991762 |

The broadcast plays drums. The top sender transmits `[−0.990807, +0.708244]`. The values are close to the learned row for drums and piano. They differ because the inputs from the two rooms were continuous scores.

### A relay that fails even though every single test passed

Pause training at step 29. The model already gets eight of eight choices correct on the original examples. Now let the left room have drums and drums with speakers, and the right room have drums and piano with headphones. The producer selects left.

| Stage | What should happen | Actual signed output |
|---|---|---:|
| Left room | Drums | +0.006036 |
| Right room | Drums | +0.883889 |
| Producer | Drums | **−0.242854** |

Both rooms are right. The producer is wrong. The first room barely crossed zero. Its weak value and the second room’s stronger value form a pair the original model never saw during training. Rounding every intermediate answer to a track would fix this example. Keeping the continuous channel exposes the problem we must solve if we want to compose it.

### Count every case

At depth `d` there are `2ᵈ` track inputs and `2ᵈ − 1` independent switches. Each is binary, giving `2^(2^(d+1) − 1)` configurations. The following counts come from enumerating every configuration at the indicated depths using the same weights at every node. The only training data were the eight single decisions.

| Training updates | One selector / 8 | Two levels / 128 | Three levels / 32,768 |
|---|---:|---:|---:|
| 0 | 4 | 64 | 16,260 |
| 29 | 8 | 108 | 24,956 |
| 50 | 8 | 128 | 32,752 |
| 400 | 8 | 128 | 32,768 |

The 50-step model passes every two-level case and fails 16 three-level cases. At four levels we already have 2,147,483,648 configurations. A larger test suite will always leave a next level. To handle every finite depth we need a property that each stage passes to the next.

## 08 / A guarantee at any finite depth

Return to the 400-update model. We will prove something stronger than correct signs. **If both incoming values represent their tracks with magnitude at least 0.9 and at most 1, the selected output carries the right sign and stays inside that same range.** The proof covers the clean two-input channel with the stated weights and binary switches.

### The argument in ordinary language

A value near +1 is a strong drums signal. A value near −1 is a strong piano signal. Think of the two intervals `[−1,−0.9]` and `[0.9,1]` as the allowed inputs. Check the worst possible output when the two inputs agree, then when they disagree, for both possible switches. If each output lands in the correct interval, we can reuse the result as an input as many times as a finite network requires.

### Work through the bounds

Call the inputs `a` and `b`. Each printed weight below is rounded to six decimals. The inequalities use looser bounds that cover both these numbers and the full-precision trained weights.

```text
m₁ = tanh(−0.891752a + 1.865894b)
m₂ = tanh( 1.844001a + 0.937774b)
z₀ = −1.556751m₁ + 5.570846m₂
z₁ =  5.376055m₁ + 1.334489m₂
```

The sign of the first message coordinate follows `b` because `1.865 × 0.9 − 0.893 > 0.70`. The second follows `a` because `1.843 × 0.9 − 0.939 > 0.70`. Both have magnitude above `tanh(0.70) > 0.60`.

When the signs agree, the terms feeding `m₂` reinforce each other. Its magnitude exceeds `tanh(0.9 × (1.843 + 0.937)) > 0.98`. When the signs differ, the terms feeding `m₁` reinforce each other. Its magnitude exceeds `tanh(0.9 × (0.891 + 1.865)) > 0.98`.

Multiply the selected score by the sign it should have. A positive result means a correct decision. We obtain four conservative lower bounds.

| Input signs | Selected side | Lower bound on correctly signed score |
|---|---|---|
| Same | First | `5.570 × 0.98 − 1.558 > 3.90` |
| Same | Second | `5.375 × 0.60 + 1.334 × 0.98 > 4.53` |
| Opposite | First | `1.556 × 0.98 + 5.570 × 0.60 > 4.86` |
| Opposite | Second | `5.375 × 0.98 − 1.335 > 3.93` |

Every bound exceeds `log(19) ≈ 2.94444`, where `log` is the natural logarithm. Since `tanh(log(19)/2) = 0.9`, the outgoing value `r = tanh(z[q]/2)` has the required sign and magnitude. This proves the one-step property in real arithmetic.

**Base case.** Each initial recording is coded by −1 or +1, inside the allowed intervals.

**Inductive step.** Once both children have the right signs and stay inside the intervals, the four cases prove the same result for their parent.

**Conclusion.** The sign at the root matches the exact selector for every finite binary tree. The same argument works in topological order on any finite acyclic network of these selectors, even when one output feeds several later nodes. It covers arbitrary input signs and independent binary switches. The guarantee concerns this network and its stated operating conditions.

### How much disturbance can the channel tolerate?

Suppose each message coordinate picks up an error of at most 0.10 in absolute value after encoding and before decoding. The largest sum of absolute entries in a receiver row is below 7.14. The selected score can therefore change by at most `7.14 × 0.10 = 0.714`. Even the weakest bound leaves `3.90 − 0.714 = 3.186 > log(19)`. The induction still works when such an error occurs at every node.

This allowance applies to the two message coordinates at the stated boundary. A wrong switch, a missing vote or a retrained decoder changes the premise and calls for a new check.

## 09 / Compile an entire rulebook

So far every switch could be chosen independently. Reuse the same question at every node of a level and a new capability appears. The network can implement **any rule that assigns a yes-or-no answer to every possible combination of a finite set of binary inputs**.

Take three questions. Is playback shared? Is the group vote available? Does the listener prefer drums? For this exercise a valid group vote always requests drums. The room has adopted a fallback that uses the personal preference when the vote is unavailable. This changes the earlier pending policy explicitly.

| Shared | Vote available | Listener wants drums | Output |
|---|---|---|---|
| 0 | 0 | 0 | Piano |
| 0 | 0 | 1 | Drums |
| 0 | 1 | 0 | Piano |
| 0 | 1 | 1 | Drums |
| 1 | 0 | 0 | Piano |
| 1 | 0 | 1 | Drums |
| 1 | 1 | 0 | Drums |
| 1 | 1 | 1 | Drums |

The output column is `01010111`, in increasing binary input order. Write those eight outputs as −1 and +1. Pair neighbors and use the last question to select within each pair. Pair the four results and use the middle question. The first question selects between the final two values. The case `110` plays drums even though the listener chose piano.

### Why the construction scales

For a function `f` of `k` bits, hold the first bit at 0 to obtain a smaller function `f₀`. Hold it at 1 to obtain `f₁`. Apply the construction recursively to the remaining questions.

```text
f(q₁, …, qₖ) = choose(f₀(q₂, …, qₖ), f₁(q₂, …, qₖ), q₁)
```

At zero questions a rule is just a constant. At each higher level the chosen half contains exactly the requested row. Section 08 ensures that replacing each exact choice by the learned continuous channel preserves the final sign. The example’s eight adjustable weights can therefore be shared throughout every finite rule table of this form. **The table stores the policy. The weights implement the reusable selection operation.**

Three questions admit 256 distinct binary rulebooks. Testing all eight input combinations for each gives 2,048 decisions. The 400-step channel gets all 2,048 correct. The 50-step channel also passes this restricted test. It still failed 16 cases with independent switches in Section 07. Sharing questions changes which cases are reachable.

### What maximum complexity means here

There is no largest finite rule graph. An explicit table for `k` questions uses `2ᵏ` leaves, `2ᵏ − 1` selectors and `k` parallel stages. Twenty questions already allow 1,048,576 rows. Eight shared weights do not make that table disappear. Identical branches can share a result. A compact rule may also let us skip building most of the table.

Multiple output bits give a finite alphabet. A separate validity bit can carry **pending** alongside the track bit. Encode the current state and the next observation as input bits, and let the output include the next state. Feeding those state bits into the following tick implements a finite-state machine. At each tick we must explicitly decode valid signs and re-encode the state bits before using them as switches.

With that extension a room can remember its last ballot, retire it when the session ends and select a new one. Unrolling any fixed number of ticks gives a finite acyclic calculation. A proof that a continuing process eventually stops would need a separate termination argument.

## 10 / From a rule graph to a neural network

The selector construction gives us a precise case in which a symbolic decision and a learned calculation agree. Larger systems introduce another possibility. They can learn which pieces of information to combine, how to update a representation and what to send on the next round. Each of those choices changes what we must test again.

### Turn a record into a state

Start with the six-field record from Section 03. Give each type of claim, operation and subject an integer ID. Index a table of learnable vectors with each ID. Concatenate those vectors with the observed values and any missing-data flags, then project the result into a common width. Keep the directed links as an edge list.

```text
featuresᵢ = concat(embed(shapeᵢ), embed(subjectᵢ), embed(toolᵢ),
                   priorityᵢ, status_flagsᵢ, observationsᵢ)
hᵢ⁰       = tanh(W featuresᵢ + b)
```

The record still has a stable identifier. The state `hᵢ⁰` changes as training changes the vectors and weights. In a system predicting whether a claim holds, hide its answer and any downstream verdict from the features. Otherwise the network can copy what it was supposed to discover.

One practical design separates three jobs. Store definitions and evidence by stable ID. Pass numerical states along allowed edges. Let a deterministic checker decide whether a required condition has actually been met. This division lets a model suggest where to look while preserving an inspectable reason for every hard decision.

### Exchange messages on a graph

Suppose several rooms report a preference to a producer. Each room now has its own state. For round `t`, a sender `j` forms a message for receiver `i`. The type of their link is `eⱼᵢ`. A simple message-passing network uses this pattern, adapted from [Gilmer and colleagues](https://arxiv.org/abs/1704.01212).

```text
mⱼ→ᵢᵗ = M(hⱼᵗ, hᵢᵗ, eⱼᵢ)          make each permitted message
aᵢᵗ   = sum over j of mⱼ→ᵢᵗ       gather arrivals
hᵢᵗ⁺¹ = U(hᵢᵗ, aᵢᵗ)               update the receiver
output = Readout(final states)     answer the task
```

Here `M` and `U` stand for functions with trainable weights. With synchronous updates, each round can move fresh information one more edge. A feedback loop becomes a sequence of states indexed by time. For the room policy we can demand that only confirmed votes enter the calculation. If none are eligible, return pending before aggregation.

### Let the receiver ask a numerical question

Attention lets the receiver send a query into a collection of candidates. Each candidate supplies a key used for matching and a value carrying content. For one attention head, [Vaswani and colleagues](https://arxiv.org/pdf/1706.03762) use scaled dot products.

```text
scoreⱼ  = (query · keyⱼ) / √dₖ
weightⱼ = exp(scoreⱼ) / sum over eligible k of exp(scoreₖ)
answer  = sum over eligible j of weightⱼ × valueⱼ
```

If the two scores are `0` and `log(3)`, the weights are ¼ and ¾. For piano coded −1 and drums coded +1, the answer is +0.5. Our earlier hard switch would have returned +1 for the group. The blend has the same sign, but falls outside the strength interval used in Section 08. A different operation needs a different guarantee.

An eligibility mask can remove an expired ballot before computing weights. An attention weight describes how much of one value enters this weighted sum. To test whether a ballot determined the final choice, remove or replace it and rerun the downstream steps.

### Follow the boundary in a language model

A token is an item from the model’s vocabulary. Its embedding is a vector. Successive layers mix information from the available context and transform each position’s state. A final projection produces a score for each possible next token. Only some boundaries involve decoding those scores into words.

| Where the numerical state goes | What it does | Concrete example |
|---|---|---|
| To a different agent | Carries information that another policy can use. | The sender and receiver in Section 05, or [*Translating Neuralese*](https://aclanthology.org/P17-1022/). |
| To the next layer of one model | Updates how a position represents its context. | Attention and feed-forward computation in a [Transformer](https://arxiv.org/abs/1706.03762). |
| Back to the same model as its next input | Allows further computation before producing a word. | [Coconut](https://arxiv.org/abs/2412.06769) feeds the final hidden state back as an input embedding during latent steps. |
| To a shared working memory for several agents | Lets a later agent reuse intermediate numerical representations. | [LatentMAS](https://arxiv.org/abs/2511.20639) studies this kind of collaboration. |

The 2017 paper uses *Neuralese* for learned communication between agents. [Broader discussions of reasoning models](https://cdn.openai.com/pdf/d57827c6-10bc-47fe-91aa-0fde55bd3901/monitoring-monitorability.pdf#page=8) also use the term when intermediate reasoning may be unavailable as text. The useful first question is **who produced this vector, and what reads it next?** A layer update, a recurrent step and a message crossing between agents are three different operations.

A receiver must know how to read the sender’s representation. Two independently trained systems can have the same vector width and disagree completely on its meaning. The rotation experiment demonstrated that problem with only two numbers.

## 11 / Read a compact system in both directions

Start at an output and work backward until you can name every fact it would need. Then run forward from those facts. Use the backward pass to discover the obligations and the forward pass to see which ones were met.

### A complete miniature

A venue accepts a broadcast if each selected recording agrees with the room policy. The venue obtains its data from the two rooms in Section 07. An outside rule supplies the voting policy. The actual votes arrive from a caller. The graph computes a candidate and checks it against the authorized source.

```text
@(Broadcast(RP)00E)
  $.PK @@(1)nn =sub$. rooms := [left, right]
  [[E:VotePolicy]]  <<S:Ballots>>  <<S:Devices>>  <<S:Producer>>

@(Broadcast(DEF)01E)
  !!execT100 $.
  If all_required_inputs_present Then:
      ls[choices, votes, devices, producer] := bind(rooms, supplied facts)
  Else -> RouteRepair(missing_input)

@(EBroadcast(GATE)02E)
  !!execT100 $. laoo* ls[devices] from @@(N01)
  If shared Then: =subX$. source := group
  Else: source := personal

@(Broadcast(PRERF)03EBroadcastGATE02E)
  !!execT200 $. /both_choices_available
  laoo** ms[room_signals] := encode_and_read_each(@@(N01), @@(N02))
  =subX2$. combined := encode_and_read(room_signals, producer)

@(Broadcast(RF)04E)
  !!execT300 $. ns{eligible_sessions}
  expected := exact_select(choices, votes, devices, producer)
  If sign(combined) = expected Then: [[C:AgreementForThisRun]]
  Else -> RouteRepair(N03)

@(Broadcast(AUDIT)05E)
  Check evidence, active gates, result, unresolved inputs
```

This is an annotated description of the calculation. The companion interactive edition runs the examples in JavaScript. The order numbers, labels and execution marks belong to our written convention. They give a human reader reliable places to stop and ask a question.

**Read backward.** Agreement requires both a candidate and an independent reference. The candidate needs two room messages and the producer’s switch. Each room needs a device and its two complete choices for this encoder. A missing ballot leaves that run pending even though a headphones-only shortcut could answer a narrower question.

**Run forward.** Use the left and right room inputs from Section 07. Both devices are shared. Their authorized choices are drums and piano. The producer takes the left room. The continuous result is +0.991762 and the exact reference is drums. The two routes agree for this run.

**Now remove the left ballot.** The device still indicates a shared session, yet the requested value is absent. The run stops at input validation. The conditional statement about what would follow from a supplied ballot remains available. A high model score cannot supply the missing evidence.

### A reader’s key

| Written mark | Read it as |
|---|---|
| `$.` · `$.PK` | Begin in the active setting, or at its summary interface. |
| `@@(N03)` · `@@(1)nn` | Follow a node address, or reserve a numbered interface slot. A pointer names something you can look up. |
| `=sub$.` | Bind local facts inside this setting. |
| `{} $. proj()--` · `subX$.` · `=subX$.` | Isolate a branch and name its exceptional state. Check what remains in the ordinary branch. |
| `=subX2$.` | Recombine several branches or collections into one result. |
| `ls[…]` · `ms[…]` · `ns{…}` | Look for the local items, the merged calculation and the domain of the conclusion. |
| `laoo*` · `laoo**` · `laoo***` | Read a local pass, a grouped or nested operation, and a global or limiting argument. Each needs its own definition of what varies. |
| `!!execT100` · `!!execT200` · `!!execT200` / `!!execT300` | Locate the local calculation (`T100`), the analysis or aggregation (`T200`), and the final decision or closure (`T300`). |
| `/guard` · `If … Then` | Check what must already hold, then test what activates the branch. |
| `Else -> RouteRepair(…)` | Name the earliest fact or operation to revisit if the check fails. |
| `RP, DEF, PRERF, RF` | Root, definition, overridable default and fundamental rule. |
| `STEP, REM, GATE, AUDIT` | Intermediate calculation, remark or constraint, decision test and final check. |

### Twelve questions before accepting an output

| Check | Ask |
|---|---|
| 01 · Claim | Is the output about one session, the test set or every allowed network? |
| 02 · Dependencies | Which facts were derived, cited or supplied? |
| 03 · Quantifiers | Which choices are fixed, which may vary, and in what order? |
| 04 · Domain | Are the input codes, ranges and missing values handled? |
| 05 · Cases | Do the branches cover agreement, disagreement and every eligible switch? |
| 06 · Progress | Does recursion reach a base case, or is a time limit specified? |
| 07 · Contradiction | Which two statements cannot hold together for this same case? |
| 08 · Equivalence | If two descriptions are called equivalent, can we recover each from the other under the stated conditions? |
| 09 · Existence | Can we exhibit the required object, input or decision path? |
| 10 · Evidence | Which conclusion comes from a run, which from enumeration and which from a proof? |
| 11 · Independence | Did the proposed answer enter its own reference check? |
| 12 · Boundaries | What happens at a tie, a missing vote, a gate switch or the weakest allowed signal? |

### What the seed becomes

At the beginning, `@` made room for context and `&` recorded a known exception. In the music room we made one part of that context observable, gave the exception a test, and let two agents learn what had to cross the gap between them. We could translate their message because we knew which questions the receiver might ask. We could scale the protocol because we found a property that every receiver preserved for the next one.

The next time you see a dense message, begin with the same experiment. **Hold the message still. Change the question. Then hold the question still and change the message.** The difference between those two experiments tells you where to look for meaning.

## 12 / Reproduce the results

The blog links in Section 01 are the source of the seed and the two identifier templates. The music protocol, worked examples in the extended notation, experiments and interval argument were developed for this walkthrough. The research below supplies independent examples of related mechanisms.

### Exact training recipe

Use two row-major 2 × 2 matrices with no biases. Initialize a 32-bit unsigned integer to 7. For each of the four entries of `A` and then the four of `B`, advance the state and emit a weight. Use real-valued arithmetic for the equations and double precision to reproduce the displayed experiments.

```text
state  ← (1664525 × state + 1013904223) mod 2³²
weight ← state / 2³² − 0.5

Repeat for each full-batch update
    Set dA and dB to zero
    For x in [(−1,−1), (−1,+1), (+1,−1), (+1,+1)]
        m ← tanh(Ax)
        z ← Bm
        gᵢ ← −xᵢ / (1 + exp(xᵢ zᵢ))     for each of the two device scores
        dB ← dB + g mᵀ
        h  ← (Bᵀg) ⊙ (1 − m ⊙ m)
        dA ← dA + h xᵀ
    A ← A − (0.8 / 8) dA
    B ← B − (0.8 / 8) dB
```

Here `⊙` is elementwise multiplication and `ᵀ` is transposition. All eight errors contribute before either matrix changes. At step zero the mean loss is about 0.721958. At step 400 it is 0.008450. A tie counts separately from a correct prediction.

### Replay a numbered case

For tree depth `d`, let `n = 2ᵈ`. Read the lowest `n` bits of the nonnegative case number from least significant upward. They set the tracks from left to right, with 0 for piano and 1 for drums. The next `n − 1` bits set the switches from the bottom level upward and left to right within each level. A 0 takes the first input and a 1 takes the second.

At depth two, case 23 gives tracks `[1,1,1,0]` and switches `[1,0,0]`. Case 54 gives tracks `[0,1,1,0]` and switches `[1,1,0]`. At depth three, case 27182 exposes a failure at 50 updates. For the rule-table experiment, use a single shared switch per level and read the printed row labels in conventional most-significant-bit-first order.

### Research trail

1. [Foerster et al. · Learning to Communicate with Deep Multi-Agent Reinforcement Learning](https://arxiv.org/abs/1605.06676) (2016). How a training signal can pass through a communication channel.
2. [Andreas, Dragan & Klein · Translating Neuralese](https://aclanthology.org/P17-1022/) (ACL 2017). Learned agent messages and translation by comparing listener beliefs.
3. [Gilmer et al. · Neural Message Passing for Quantum Chemistry](https://arxiv.org/abs/1704.01212) (2017). Repeated message formation, aggregation, update and readout on graphs.
4. [Vaswani et al. · Attention Is All You Need](https://arxiv.org/pdf/1706.03762) (2017). Section 3.2 explains scaled dot-product attention and multiple heads.
5. [Lowe et al. · On the Pitfalls of Measuring Emergent Communication](https://arxiv.org/abs/1903.05168) (2019). Why evidence that a sender signals something can coexist with a receiver that ignores the signal.
6. [Hao et al. · Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769) (first posted 2024). The continuous feedback step in Coconut.
7. [Zou et al. · Latent Collaboration in Multi-Agent Systems](https://arxiv.org/abs/2511.20639) (first posted 2025). Latent steps and shared working memory in LatentMAS.

### Local Lean reconstruction (`MusicRoom.lean`)

Feed this Markdown document to an AI agent or run the extractor below to generate `MusicRoom.lean` locally in its entirety, then check it with `lean MusicRoom.lean` (zero Mathlib required, zero axioms):

```python
import pathlib, re
md = pathlib.Path("01_Neuralese_For_Dummies.md").read_text()
for path, code in re.findall(r"### File: `([^`]+)`\n\n```[a-z]+\n(.*?)\n```", md, re.S):
    p = pathlib.Path(path)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(code + "\n")
    print("Wrote", p)
```

### File: `MusicRoom.lean`

```lean
-- 1. The first draft. The theorem holds, but its scope is too narrow.
inductive Track where
  | piano | drums

inductive Device where
  | headphones | speakers

def draft (u : Track) (vote : Option Track)
    (device : Device) : Option Track :=
  match vote, device with
  | none, _ => none
  | some _, .headphones => some u
  | some v, .speakers => some v

theorem withVote (u v : Track) :
    draft u (some v) .headphones = some u := by
  rfl

-- 2. This confirms what goes wrong when no one votes.
example : draft .piano none .headphones = none := by
  rfl

-- 3. Choose the source first. Keep the ballot optional in both statements.
def choose (u : Track) (vote : Option Track)
    (device : Device) : Option Track :=
  match device with
  | .headphones => some u
  | .speakers => vote

theorem headphones (u : Track) (vote : Option Track) :
    choose u vote .headphones = some u := by
  rfl

theorem speakers (u : Track) (vote : Option Track) :
    choose u vote .speakers = vote := by
  rfl

-- 4. Apply the general theorems to Mara's missing ballot.
example : choose .piano none .headphones = some .piano :=
  headphones .piano none

example : choose .piano none .speakers = none :=
  speakers .piano none

#print axioms headphones
#print axioms speakers
```

