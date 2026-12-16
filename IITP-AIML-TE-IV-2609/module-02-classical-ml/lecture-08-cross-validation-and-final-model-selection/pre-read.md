## <span style="color:#2F7DDE">Cross-Validation & Final Model Selection</span>

### <span style="color:#2F7DDE">Mental Map</span>

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 45, 'rankSpacing': 55, 'padding': 20}}}%%
flowchart TB
  CUR["<b>Current Session</b><br/>Cross-Validation &amp; Final Model Selection"]
  Q["<b>The Big Question</b><br/><i>How do you know if your model is truly reliable, not just lucky on one test?</i>"]
  CV["<b>Course use case</b><br/>Scoring three classifiers — logistic regression, decision tree, and random forest — on 5 rotating folds of a hotel-cancellation dataset, then refitting the winner on all 1,200 rows"]
  RL["<b>Real-world example</b><br/>A recruiter who tests a shortlisting rule on a different weekly batch of job applications each time to see whether the rule holds up"]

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

Have you ever wondered why a shortlisting rule that worked perfectly on Monday's applications suddenly fails on Friday's batch?

By the end of this session, you will be able to:

- <span style="color:#D9660B">**Explain**</span> why testing a model on one fixed group of examples can give a misleading score.
- <span style="color:#D9660B">**Describe**</span> how rotating through 5 batches — each serving as the test batch once — builds a more reliable picture.
- <span style="color:#D9660B">**Apply**</span> a grid of threshold settings to a rule and find the combination that scores highest.
- <span style="color:#D9660B">**Compare**</span> two or three shortlisting rules on the same rotating batches to get a fair result.
- <span style="color:#D9660B">**Justify**</span> which rule to put into production, then refit it on every application you have.

> <span style="color:#2F7DDE">**Topics you will meet:**</span> Why single train/test splits mislead; K-Fold & Stratified K-Fold cross-validation; cross_val_score and comparing models fairly; Hyperparameter tuning with GridSearchCV and RandomizedSearchCV; Choosing and finalizing the best model (refit on full data).
>
> Join the session to learn each of these in detail.

---

### <span style="color:#2F7DDE">Why You Are Learning This Topic</span>

Imagine you are a recruiter at a small company. You write a rule that shortlists applicants whose test score is above 70. You try it on this week's 20 applications and it performs well. Next week, the same rule misses half the qualified candidates on a fresh set of 20 applications.

What went wrong? The first 20 applicants happened to be an easy group for that threshold.

A <span style="color:#D9660B">**cross-validation**</span> means testing your rule on 5 different groups in turn and averaging the results. No single lucky or unlucky group can fool the final score.

In this course you will use this method to pick the strongest classifier and lock in its final settings.

> <span style="color:#2F7DDE">**Think about it:**</span> You test your shortlisting rule on 5 weekly batches and get: 88%, 61%, 85%, 90%, and 64%. Would you trust that rule — and what does the wide spread tell you?

---

### <span style="color:#2F7DDE">The Recruiter's Puzzle</span>

Your company received 120 applications last month, spread evenly across five weeks.

| Week | Applications | Hired | Rejected |
|:----:|:------------:|:-----:|:--------:|
| 1 | 24 | 4 | 20 |
| 2 | 24 | 4 | 20 |
| 3 | 24 | 3 | 21 |
| 4 | 24 | 5 | 19 |
| 5 | 24 | 4 | 20 |

<span style="color:#D9660B">**What you want to happen:**</span>

- Test the rule on each week's batch in turn, with the other four weeks used to learn.
- Keep the hired-to-rejected ratio equal across all batches, so none is unusually easy.
- Try a range of score thresholds and find which one performs best across all five weeks.

Here is how it might start. You do not need to understand it yet.

```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(rule, X, y, cv=5, scoring="f1")
```

> <span style="color:#D9660B">**Wonder about this:**</span>
>
> - Week 3 has 3 hires; the other weeks have 4 or 5. Does that unequal split break the rotation — or does the method handle it?
> - Once you pick the best threshold, do you refit on one week's data or on all 120 applications?

---

### <span style="color:#2F7DDE">Think It Through</span>

There is no wrong first try. Keep your guesses for the session.

**1. You score 92% on Week 1. Your colleague scores 68% on Week 4 with the same rule. Which score should you trust — or neither?**
Hint: one week's applicants might be unusually easy or hard by chance.

**2. Week 3 has 3 hires; the other weeks have 4 or 5. If Week 3 is your test batch, how might that skew your score?**
Hint: when hires are rare, always predicting "rejected" scores 87%. That does not mean the rule works.

**3. Rule A scores 79% on average with a 2% spread. Rule B scores 81% with a 15% spread. Which rule would you put into production?**
Hint: a 15% spread means the score shifts 15 points based on which applicants land in the test batch.

---

### <span style="color:#2F7DDE">One Question to Carry Into the Session</span>

> <span style="color:#2F7DDE">**You have picked the best rule and the best threshold. Should you now refit on the 96 training applications — or on all 120?**</span>
>
> Does training on more data strengthen the final rule, or does it erase the safety of a held-out test batch?
