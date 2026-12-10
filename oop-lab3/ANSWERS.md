# Lab 3 — Inheritance in Practice

## Part 1 — Duplicated code

**Question 1.** I need to change `addCredits()` in two places, once in `Student` and once in `GraduateStudent`. With separate copies for exchange and doctoral students, I would have to change it in four places.

## Part 2 — Inheritance

**Prediction 1.** I expect all three calls to return `true`. Fatou now has the same credit limit as Awa, so she can take 9 + 6 = 15 credits. I expect her advisor's name to disappear because she uses the description from `Student`.

```text
true true true
Awa (S-001): 18 credits
Fatou (G-001): 15 credits
```

**Question 2.** The error message is `'super' must be called before accessing 'this' in the constructor of a derived class.`

**Prediction 2.** I think Node will stop with a `ReferenceError` at `this.advisor = advisor`.

**Question 3.** I have to call `super(name, id)` first. It runs the parent constructor and gives me the object I can use through `this`.

**Question 4.** The error is `Property 'name' is private and only accessible within class 'Student'.` Fatou has a name, but I cannot read `this.name` directly inside `GraduateStudent`. I can use `super.describe()` to get the description with her name.

## Part 3 — Overriding methods

**Question 5.** `This member cannot have an 'override' modifier because it is not declared in the base class 'Student'. Did you mean 'describe'?`

TypeScript suggests that I change `describ` to `describe`.

**Prediction 3.** I expect `Fatou (G-001): 15 credits`. The method I named `describ` is a separate method, so `fatou.describe()` still calls the parent method.

**Question 6.** If I misspell a method name, `override` helps me catch the mistake before I run the program.

**Prediction 4.** I expect `true true false` on the first line. Fatou already has 9 credits, and 6 more would take her over the limit of 12. I expect `false false` on the last line because both students need whole numbers of credits.

**Question 7.** When I call `fatou.addCredits(6)`, `this` refers to Fatou. She is a `GraduateStudent`, so her version of `getCreditLimit()` returns 12.

**Question 8.** I only need the whole-number check in `Student.addCredits()` now. In Part 1, I needed it in two places.

**Prediction 5.** Yes, I expect to see `Fatou (G-001): 9 credits, advisor: Dr. Diop`. Putting Fatou in a `Student[]` does not change which version of `describe()` she uses.

## Part 4 — Composition

**Prediction 6.** I expect no red underlines. The list starts with 3 names. Adding Awa again and adding Intruder brings the count to 5. After `clear()`, I expect 0.

**Question 9.** I can add Awa twice, go over the limit of three students and even clear the whole list. TypeScript allows these calls because `Course` inherits the public methods `add()` and `clear()` from `StudentList`. They skip the checks in `enroll()`.

**Question 10.** The error message is `Property 'add' does not exist on type 'Course'.`

**Prediction 7.** I expect the program to stop at `oop.add("Awa")` with `TypeError: oop.add is not a function`.

**Question 11.** I put the list inside the course. The `add()` method belongs to that list. When I call `oop.add()`, JavaScript looks for the method on the course and cannot find it. I can enroll a student through `oop.enroll()`, which checks the rules first.

## Part 5 — Keeping promises

**Prediction 8.** I expect `false` on the first line and `true` on the second. The regular course closes, but the seminar ignores the call to `closeRegistration()`.

**Question 12.** I think `AlwaysOpenCourse` is at fault because a course must refuse every new student after registration closes.

**Question 13.** I use `super.enroll()` for two reasons.

1. It already checks whether registration is open, whether the student is on the list and whether there is a free place.
2. The list is private to `Course`, so I cannot update it directly in `LabCourse`.

**Question 14.** When I call `enroll()`, I already know it can return `false`. A lab can refuse a student who has no safety training. Once I close registration, I should always get `false` for a new enrollment. The seminar breaks that rule.

## Part 6 — Design choices

| Design | Is-a? | Substitutable? | Stable? | Verdict |
|---|---|---|---|---|
| `GraduateStudent extends Student` | Yes | Yes | Yes, during the graduate program | I would keep inheritance. |
| `Course extends StudentList` | No | No, direct edits bypass the rules | No, the way I store names can change | I would give the course a private list. |
| `AlwaysOpenCourse extends Course` | Yes | No, it ignores the closing rule | Only if the policy stays the same | I would use a regular course and choose when to close it. |
| `LabCourse extends Course` | Yes | Yes | Yes, for that lab | I would keep inheritance and check training first. |

**Question 15.** I would use a separate teaching assistant role with a start date and an end date. The stability test fails because Mamadou is a teaching assistant for only one year. When the year ends, I can remove the role and keep the same student record.
