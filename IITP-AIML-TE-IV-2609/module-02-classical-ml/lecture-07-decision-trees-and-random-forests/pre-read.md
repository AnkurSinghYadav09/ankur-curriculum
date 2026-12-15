## <span style="color:#2F7DDE">Decision Trees & Random Forests</span>

### <span style="color:#2F7DDE">Mental Map</span>

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 45, 'rankSpacing': 55, 'padding': 20}}}%%
flowchart TB
  CUR["<b>Current Session</b><br/>Decision Trees &amp; Random Forests"]
  Q["<b>The Big Question</b><br/><i>When a straight line cannot separate two groups,<br/>how do you teach a model to ask the right yes/no questions?</i>"]
  CV["<b>Course use case</b><br/>Analysts train a tree on 1,200 labelled patient records,<br/>limit depth to 4, and extract which 2 of 6 features<br/>drive 80% of the triage decisions"]
  RL["<b>Real-world example</b><br/>A hospital triage nurse who follows a checklist<br/>of yes/no questions — heart rate, temperature, age —<br/>to decide if a patient needs urgent care"]

  CUR ==> Q
  Q ==>|&nbsp;Used in the course&nbsp;| CV
  Q ==>|&nbsp;Seen in real life&nbsp;| RL

  classDef currSes fill:#ffe0b2,stroke:#ef6c00,color:#4e342e,stroke-width:3px
  classDef ask fill:#e3f2fd,stroke:#1565c0,color:#0d47a1,stroke-width:3px
  classDef val fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20

  class CUR currSes
  class Q ask
  class CV,RL val

  linkStyle default stroke-width:3px
```

---

### <span style="color:#2F7DDE">What You'll Learn</span>

Have you ever wondered how a triage nurse decides who needs urgent care, using only three quick measurements?

By the end of this session, you will be able to:

- <span style="color:#D9660B">**Interpret**</span> a printed triage tree diagram as a chain of yes/no questions the nurse follows.
- <span style="color:#D9660B">**Demonstrate**</span> how to train a decision tree on the five patient rows and read its prediction for a sixth patient.
- <span style="color:#D9660B">**Apply**</span> depth and leaf-size limits to a triage tree so it stops memorising the five training patients.
- <span style="color:#D9660B">**Use**</span> a random forest fitted on triage records to output a majority-vote decision for a new patient.
- <span style="color:#D9660B">**Compare**</span> the training score with the validation score to spot when a triage tree has overfit.
- <span style="color:#D9660B">**Examine**</span> ranked scores to name the two patient measurements that drive most urgent-care decisions.

> <span style="color:#2F7DDE">**Topics you will meet:**</span> Error analysis shows patterns that straight lines miss; decision trees as if-then splits; tree depth and overfitting; Random Forests and bagging; feature importance.
>
> Join the session to learn each of these in detail.

---

### <span style="color:#2F7DDE">Why You Are Learning This Topic</span>

A patient walks into a hospital. The nurse does not draw a line through a chart. She asks: is the heart rate above 100? Is the temperature above 38.5? Is the patient older than 70? Each answer leads to the next question. A <span style="color:#D9660B">**decision tree**</span> means a model that learns those yes/no questions from past records and uses them on new patients. Earlier sessions used models that draw a straight line to separate groups. A triage decision often rests on a combination of conditions. No single straight line captures that. In this course you will build, constrain, and combine tree models on a labelled dataset.

> <span style="color:#2F7DDE">**Think about it:**</span> A patient has a normal temperature but a heart rate of 115. A straight-line model weighs each measurement on its own. Would it still flag that combination as urgent?

---

### <span style="color:#2F7DDE">The Triage Checklist Puzzle</span>

A nurse logged five patients from last Saturday's morning shift.

| Patient | Heart rate (bpm) | Temperature (°C) | Age | Urgent? |
|:-------:|:----------------:|:----------------:|:---:|:-------:|
| Priya   | 88               | 37.1             | 34  | No      |
| Rajan   | 112              | 39.3             | 61  | Yes     |
| Meena   | 76               | 36.8             | 45  | No      |
| Deepak  | 105              | 38.7             | 72  | Yes     |
| Sonal   | 94               | 37.4             | 29  | No      |

<span style="color:#D9660B">**What you want to happen:**</span>

- A model learns the pattern from these five rows and classifies a sixth patient correctly.
- The model stops splitting once it starts memorising training patients instead of finding real patterns.
- One score tells you which of the three measurements matters most for the urgent decision.

Here is how it might start. You do not need to understand it yet.

```python
clf = DecisionTreeClassifier(max_depth=2)
clf.fit(X_train, y_train)
print(clf.score(X_val, y_val))
```

> <span style="color:#D9660B">**Wonder about this:**</span>
>
> - If the tree grows until each training patient has its own leaf, what happens with a new patient?
> - Rajan and Deepak are both urgent but for different reasons. Can one straight line separate them from the non-urgent patients?

---

### <span style="color:#2F7DDE">Think It Through</span>

There is no wrong first try. Keep your guesses for the session.

**1. The tree's first question is: "Is heart rate above 100?" Rajan scores 112. Which branch does he follow?**
Hint: Check Rajan's heart rate against the split threshold and pick the matching side.

**2. A tree scores 100% on the five training patients but 55% on ten new patients. What does that gap tell you?**
Hint: Think about what happens when a model memorises rows instead of finding patterns.

**3. You train 100 trees, each on a different random subset of patients. Each tree votes urgent or not. How is the final decision reached?**
Hint: Think about the most common vote across all 100 trees.

---

### <span style="color:#2F7DDE">One Question to Carry Into the Session</span>

> <span style="color:#2F7DDE">**Why does a tree that fits training patients perfectly still fail on new arrivals?**</span>
>
> And how does building 100 slightly different trees fix that problem?
