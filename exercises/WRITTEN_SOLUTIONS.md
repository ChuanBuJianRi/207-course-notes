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

## Chapter 1: Aliasing and parameter passing

**§1.7.4–1.7.6.** After `two = one`, both variables refer to the same monster.
When `two.grow()` doubles its size from 12 to 24, `one.size()` returns 24.
In the word-array example, `words` and `copy1` both contain
`[hello, xox, adieu, tschuss, ciao]`. The separate array `copy2` contains
`[hello, xox, adieu, yoy, ciao]`, since the loop copied the elements after
the change to index 1. Copying a two-dimensional array one row reference at
a time still shares those rows. Writing `copy[1][1] = -99999` therefore
changes `table[1][1]` as well.

**§1.9.1. Why does the Python version also print 14?** During
`increase(cost)`, the caller's name `cost` and the local parameter `i`
initially refer to the same immutable integer. Evaluating `i + 1000` and
assigning the result changes the local binding. The bindings just after
the assignment are shown below.

```mermaid
flowchart LR
    cost["Caller: cost"] --> old["int 14"]
    i["increase: i"] --> newInt["int 1014"]
```

When the call ends, `cost` still refers to 14. In Java, the primitive
parameter starts with its own copy of the value 14. In either language,
returning the new value and assigning it to `cost` updates the caller.

## Chapter 2: Equality and hashing

**§2.6.2–2.6.3.** Declaring `equals(Monster)` overloads the inherited
`equals(Object)`. With `@Override`, the compiler catches the signature error.
Without the annotation, a call through an `Object` reference can still use
identity equality. Override `equals(Object)` and compute `hashCode()` from
the same equality-relevant fields. A hash table uses the hash to locate a
bucket and equality to distinguish keys there. Equal keys need equal hashes
so a lookup can find the entry. Unequal keys can share a hash.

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

**§8.1. Where should restaurant reviews live?** One design gives each
`Review` a restaurant ID and a reviewer ID, and stores each review once in
a collection indexed by both. Looking up a restaurant's reviews and looking
up a reviewer's history then use the same record. Both indexes need updating
when a review is removed. Keeping reviews on the restaurant instead makes
its review page easy to build, but finding one author's reviews across many
restaurants would require a scan or a separate index.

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

## Chapter 10: Layered architecture

1. **What can a policy look like in code?** A policy is a decision the program enforces. In the library example, a `canRenew` method can check for another member's hold and refuse renewal. The same rule applies whether a member clicks a button or a librarian submits the request at a desk.
2. **What level is an event listener?** A Swing listener that reads the selected book and forwards a renewal request implements a low-level policy. It knows how a click becomes input. The rule that determines eligibility belongs further inside the application.
3. **What level are entity policies?** Entities carry the highest-level domain rules. For example, a bank account can enforce its overdraft limit even when a test calls it directly, without an ATM screen or a database.
4. **Why do layers recur in system design?** A stable interface lets one part change without requiring every caller to change. An application can read a file through the operating system while the drive hardware changes underneath it. Likewise, a renewal use case can switch from file storage to a database if both implement the same lookup contract.

## Chapter 11: Clean Architecture

1. **§11.1. Why keep high-level policy independent?** If booking a room requires a concrete SQL connection, a database migration can force a change to the booking code. Giving the use case an interface for checking availability also lets a test check the double-booking rule with an in-memory implementation.
2. **§11.2. Where does the UML apply dependency inversion?** Look at the **Output Boundary** and **Data Access Interface**. The use-case layer owns both interfaces. The interactor calls them, while the outer presenter and data-access class implement them. At runtime the call reaches an outer object. In the source code the outer class depends on the inner interface. On the input side, the controller likewise calls the Input Boundary implemented by the interactor.
3. **§11.4. What does the Input Boundary method return?** In the chapter's design it returns `void`. The controller passes in input data. The interactor consults the data gateway, applies the rules and sends output data through the Output Boundary. The presenter updates the view model and the view displays the result.
4. **§11.5. How would the main component build the engine?** The application entry point chooses concrete implementations and passes shared instances to their clients. In this illustrative room-booking example, the presenter updates the same view model the view observes.

   ```java
   BookingViewModel model = new BookingViewModel();
   BookingOutputBoundary presenter = new BookingPresenter(model);
   BookingDataAccess rooms = new SqlRoomGateway(connection);
   BookingInputBoundary bookRoom = new BookingInteractor(rooms, presenter);
   BookingController controller = new BookingController(bookRoom);
   BookingView view = new BookingView(controller, model);
   ```

5. **§11.5. How does each SOLID principle appear in this design?**

   | Principle | Concrete consequence |
   | --- | --- |
   | Single responsibility | Date formatting changes the presenter. A change to the booking rule changes the interactor or the domain entity that owns the rule. |
   | Open/closed | A command-line presenter can implement the same Output Boundary. The interactor's booking algorithm stays the same. |
   | Liskov substitution | An in-memory gateway can stand in for the SQL gateway if both honour the same contract, including how they report a conflicting booking. |
   | Interface segregation | A room-availability lookup needs only a read operation. Giving it a narrow interface keeps that client independent of cancellation or booking operations. |
   | Dependency inversion | The use case defines the storage operations it needs. The SQL gateway implements that interface, so the interactor can be compiled without importing the SQL gateway. |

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

## Chapter 14: Regex self-check

For §14.4's pattern `^[a-z][a-zA-Z0-9]*$`, the whole string must begin
with a lowercase ASCII letter. Later characters can also be uppercase letters
or digits.

| Input | Matches? | Reason |
| --- | --- | --- |
| `z3333` | Yes | The initial `z` is lowercase and each remaining character is a digit. |
| `aBcB041` | Yes | The initial `a` is lowercase. The later uppercase letters and digits are allowed. |
| `78a` | No | The first character is a digit. A lowercase letter at the end cannot satisfy the first position. |

## Embedded ethics: Disability and exclusion

**E1.1–E1.4. Who could be excluded?** A room-booking story that assumes every
student can inspect a colour-coded timetable misses a student using a screen
reader. The student has the same booking goal. Labelling each slot with its
availability and exposing it to keyboard navigation changes who can complete
the task. The course connects a physical or mental impairment to a particular
limitation. In its concentration example, the medical model asks how attention
difficulties affect sustained work. The social model asks how a noisy room or
a task with no breaks contributes to that limitation. Each suggests a
different place to intervene.

**E1.5. What harm does exclusion cause?** An inaccessible rideshare app can
cost someone a trip, a messaging app contact with friends, a passport app
access to a timely service, and a dating app opportunities to meet people.
Those are material losses. A public service that systematically excludes
older adults can also signal that they count less as participants. In the
chapter's comparison, ordinary device incompatibility need not convey that
message, even when the inconvenience is real. The decision maker's authority,
the importance of the service, and the history of the group being excluded
affect that judgment.
