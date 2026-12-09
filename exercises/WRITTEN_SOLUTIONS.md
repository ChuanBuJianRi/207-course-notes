# Written exercise solutions

These answers accompany the completed Java exercises. The original course notes
and test files are unchanged. The library design is one possible solution; its
assumptions and alternatives are stated below.

## Chapter 0: Branching and merging

This practice exercise accompanies [Working with Git in CSC207](../00-introduction-to-git.md).
Run the commands in a new temporary directory with Git author details configured.
The file `tasks.txt` stands in for the labels on a task screen.

### Merge a feature into main

```sh
git init -b main
printf 'Add task\n' > tasks.txt
git add tasks.txt
git commit -m "Add the task action"

git switch -c feature/complete-task
printf 'Complete task\n' >> tasks.txt
git add tasks.txt
git commit -m "Add the completion action"

git switch main
git merge --ff-only feature/complete-task
cat tasks.txt
```

The current branch receives the change. Here, `main` can move directly to the
feature commit because its tip is an ancestor of that commit. This is a
**fast-forward**. Both branch names now point to the same commit, and the file
contains both actions.

### Resolve a conflict after two branches diverge

Continue in the same repository. Both branches will rename the first action.
The feature specifies the verb *Create* and the main branch specifies the noun
*assignment*.

```sh
git switch -c feature/create-label
printf 'Create task\nComplete task\n' > tasks.txt
git add tasks.txt
git commit -m "Use Create for the first action"

git switch main
printf 'Add assignment\nComplete task\n' > tasks.txt
git add tasks.txt
git commit -m "Clarify what the first action adds"

git merge feature/create-label
```

The merge pauses because both branches edited the same line. Run `git status`
to find the unmerged file and `git diff` to inspect the conflict. In
`tasks.txt`, the `<<<<<<< HEAD` side contains `Add assignment` from the current
branch. The other side contains `Create task` from the feature branch.

Combine both wording changes into `Create assignment`, keep the second action,
and stage the resolved file. In this two-line example the following commands
write the full resolution and finish the merge:

```sh
printf 'Create assignment\nComplete task\n' > tasks.txt
git add tasks.txt
git diff --cached
git commit -m "Merge the task label changes"
cat tasks.txt
git log --graph --oneline --decorate --all
```

The file should contain `Create assignment` followed by `Complete task`.
The graph now shows a merge commit with two parents, one for each branch tip
before the merge. To abandon the attempt while the conflict is still pending,
use `git merge --abort` before committing the resolution.

## Chapter 3: UML and Java

### Question 1: Account declarations

The diagram calls for an abstract `Account`, two subclasses, and an
`InterestBearing` interface. The following is a declaration sketch, not runnable
banking code; method bodies are intentionally omitted as the question permits.

```java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) { /* ... */ }
    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;

    public ChequingAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) { /* ... */ }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) { /* ... */ }

    @Override
    public void addInterest() { /* ... */ }
}
```

Both subclasses extend `Account`. `SavingsAccount` additionally implements
`InterestBearing`. Each subclass constructor calls `super(balance)` because
`Account` has no zero-argument constructor. The diagram does not specify initial
values for the overdraft limit or interest rate, so no business defaults are
invented here.

### Question 2: Vehicle diagram

See [the completed vehicle diagram](../plantuml/exercises/vehicles-uml-starter.puml).
`Car` extends `Vehicle`; `ElectricCar` extends `Car` and implements `Chargeable`.
The diagram includes visibility, constructors, the abstract `maxSpeed` operation,
and the battery field. Inherited members are not repeated in subclass boxes.

## Chapter 8: Program specification

### Question 1: Noun–verb analysis

| Noun | Decision and reason |
| --- | --- |
| Library | System boundary; its responsibilities are divided among the catalogue, member registry, and domain objects rather than one large class. |
| Item | Abstract `Item`, with title and unique catalogue number. |
| Book, DVD | Values represented by `CirculatingItem` with loan periods of 21 and 7 days. The specification gives no other differing behaviour. |
| Reference-only item | `ReferenceItem`, which inherits item identity but does not implement `Borrowable`. |
| Member | `Member`, identified by a member number. |
| Librarian | `Librarian`, with catalogue maintenance and fee-waiver responsibilities. |
| Hold | `Hold`, recording the member, item, and placement time. |
| Loan | `Loan`, recording the borrower and due date; the item retains its current loan. |
| Catalogue | `Catalogue`, which indexes items by unique catalogue number. |
| Member registry | Supporting class needed to find a member during login. |
| Title, catalogue number, member number | Attributes, not separate domain classes. |
| Week, loan period | Duration values; store loan periods as integer days. |
| Late fee | A `BigDecimal` amount on the member; a fee history is outside this specification. |

| Responsibility | Owner and collaboration |
| --- | --- |
| Log in with a member number | `MemberRegistry.logIn` looks up a registered `Member`; unknown numbers fail. |
| Find an item | `Catalogue.findItem` resolves a catalogue number to an `Item`. |
| Borrow an item | `Member.borrow` delegates to `Borrowable.borrow`; `CirculatingItem` rejects a second active loan and creates a `Loan` with the appropriate due date. |
| Know whether an item is on loan | `CirculatingItem.isOnLoan` checks whether its current loan exists. |
| Place a hold | `Member.placeHold` delegates to `Borrowable.placeHold`; the circulating item requires an active loan and appends a `Hold`. |
| Add a catalogue item | `Librarian.addItem` delegates to `Catalogue.addItem`, which rejects duplicate catalogue numbers. |
| Waive a fee | `Librarian.waiveLateFee` tells the member to clear their late fee. Access to that operation is restricted to the librarian use case. |

See [the completed library diagram](../plantuml/exercises/library-uml-starter.puml).
Both concrete item types inherit the title and catalogue number from `Item`.
Only `CirculatingItem` realizes `Borrowable`, so borrowing is not part of the
reference-only type's contract. Books and DVDs need no subclasses when only the
loan-period value varies; additional format-specific behaviour could justify
subclasses later.

`Member` and `Librarian` remain separate. The specification supplies neither
shared personal fields nor shared behaviour that warrants a `Person` superclass.
A librarian could also have a member account without implying that every
librarian is a member or vice versa.

Assumptions: login here means recognizing a member number, since no credential
scheme is specified. Each catalogue number identifies one borrowable copy.
Holds are retained in placement order, but notification, fulfilment, cancellation,
and duplicate-hold rules are not specified. Returning items and charging late
fees are also beyond the supplied scenario. Production authentication and
concurrent loan updates would require additional requirements.

### Question 2: Place a hold on an item already on loan

1. `MemberRegistry` resolves the supplied member number to a `Member`. An unknown
   member number stops the operation without adding a hold.
2. `Catalogue` finds the requested item by catalogue number. An unknown number
   stops the operation. A `ReferenceItem` cannot be passed to the borrowing/hold
   operation because it does not implement `Borrowable`.
3. `Member.placeHold` calls `CirculatingItem.placeHold` through `Borrowable`,
   supplying the requesting member.
4. The circulating item checks `isOnLoan()`, using its current `Loan` reference.
   If no loan exists, it rejects the hold without changing its queue.
5. The item constructs a `Hold` containing the member, itself, and placement
   time, appends it to its ordered collection, and returns it to the caller.
   The caller can show confirmation from the returned hold.

The walk-through requires a member lookup, catalogue lookup, current-loan state,
and persistent hold collection. All four appear in the diagram. The queue lives
on the item, so it can be found when that item is eventually returned.

Two reasonable owners of loan status are:

- **The circulating item (chosen):** status is a direct check of `currentLoan`;
  borrowing and hold validation are local. Reporting across all loans and
  retaining history require additional support.
- **A loan register/service:** a central collection can index active loans by
  catalogue number and support history/reporting. Every borrowing/hold operation
  must consult it, and updates must avoid conflicting sources of truth. In this
  alternative, the item should not independently store a second authoritative
  on-loan flag.

### Question 3: Reserve a study room

**Name:** Reserve an available study room.

**Primary actor:** Student.

**Preconditions:** The student is signed in and has selected a room, date, and
requested time interval.

**Trigger:** The student submits the reservation request.

**Success outcome:** Exactly one reservation for that student and the selected
room/time is recorded, no overlapping reservation exists, and a confirmation is
displayed.

Main success scenario:

1. The student submits the selected room, date, and time interval.
2. The system validates the request and checks current availability.
3. The system records the reservation only if the room is still available for
   the whole requested interval, preventing conflicting reservations.
4. The system displays confirmation identifying the room, time, and reservation.

Extension **2a/3a — room becomes unavailable:** If another reservation makes the
room unavailable before this request is recorded, the system creates no
reservation for this request, tells the student that the room is unavailable,
and lets the student choose another room or time and submit again at step 1.
The other student's reservation remains unchanged.

Extension **2b — invalid time interval:** If the selected end time is not after
the start time, the system explains the problem and asks the student to correct
the interval. No reservation is created or changed; a corrected request starts
again at step 1.

This use case describes one observable goal and its outcomes without selecting
UI widgets, Java classes, or a storage technology. Acceptance checks include a
successful booking, a conflict introduced after selection, and an invalid time
interval; only the successful booking creates a reservation.

## Chapter 9: SOLID

### Language features and design principles

- Calling a superclass constructor helps establish the superclass's invariants,
  supporting Liskov substitution. It does not itself guarantee LSP: overrides
  can still strengthen preconditions or break postconditions.
- Generic classes and bounded type parameters let reusable algorithms operate
  on new types that meet a contract without changing the algorithm. This can
  support open/closed design; a `Comparable` bound supplies the needed contract.
- `private` fields hide implementation choices and allow a class to preserve its
  invariants. Encapsulation makes responsibilities easier to keep independent,
  but private fields alone do not ensure single responsibility.
- Interface reference types allow high-level code to depend on abstractions
  (DIP) and accept new implementations (OCP). Narrow interfaces also support ISP
  by exposing only the operations a client needs.

### Report design

`Report` violates the Single Responsibility Principle: report formatting, file
storage, and email delivery have separate reasons to change. Keep text generation
in `Report`, move file output to `ReportFileWriter`, and email delivery to
`ReportEmailer`. Where callers need interchangeable delivery, define a small
`ReportOutput` interface and inject its implementation. That further supports
DIP without requiring unrelated clients to know every delivery mechanism.

## Chapter 12: Deriving design patterns from principles

[Chapter 12 reflection, §12.1.2](../12-design-patterns.md#1212-an-analogy-mathematical-axioms-and-theorems)

| Pattern | How the principle leads to the design |
| --- | --- |
| Simple Factory | A drawing client that switches on user input to construct shapes has two reasons to change. Either the drawing rules change or the available shapes change. Applying single responsibility moves construction into `SimpleShapeFactory.getShape`. Adding a triangle changes one factory switch, and the client still draws a `Shape`. |
| Abstract Factory | Suppose a renderer needs to create shapes repeatedly after the user chooses a shape type. Dependency inversion suggests giving the renderer a `ShapeFactory`. It can call `getShape()` without knowing a concrete constructor. To support triangles, add a `TriangleFactory` and select it at setup. The renderer stays closed to that change. |
| Builder | A request under construction has a growing list of headers, while a finished request is ready to send. Separating these responsibilities puts the intermediate state in `Request.Builder`. The caller names each step with `url` and `addHeader`, and calls `build()` when the request is complete. |
| Strategy | If `Navigator.getDirections` switches on the mode of travel, adding cycling requires editing the navigator. The open/closed principle suggests defining a `DirectionGenerator` and delegating the route calculation to it. Cycling then needs one new implementation. Exercise 16's `setDirectionGenerator` also lets the same navigator switch modes at runtime. |
| Observer | If a ViewModel calls each concrete view when its data changes, adding a second view requires editing the ViewModel. Dependency inversion suggests a listener interface. Views subscribe through that interface, and the ViewModel publishes one change event to its listeners. Each view decides how to display it. |
| Façade | Pay calculation, hours reporting, and storage change for different reasons, so single responsibility separates them into three classes. To keep clients from having to coordinate those classes, `EmployeeFacade` exposes the common operations and delegates each call. A change to payroll rules belongs in `PayCalculator`. |
| Adapter | The box office depends on `Sellable`, but the existing `Ticket` provides `sell()` and `getNumber()`. To preserve the client abstraction, `MovieTicket` implements `Sellable` and wraps a `Ticket`. Its `sellTo` delegates to `sell()`, and its description combines the ticket number with a seat number. This extends the box office to another ticket type through its existing interface. |
