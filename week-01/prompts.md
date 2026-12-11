# Week 01 – Prompt Engineering (T-C-R-E-I)

**Name:** Hamza Ebrahim
**Track:** SharafAI – Intro to AI, Session 1

Framework used for every prompt:
**T**ask (+ role) · **C**ontext (+ constraints) · **R**eferences (+ examples) · **E**valuate · **I**terate

## Summary

| # | Topic | Source | Models used |
|---|-------|--------|-------------|
| 1 | OOP refactoring (salaries) | Lab Exercise 1 | Claude |
| 2 | Two Sum: O(N²) to O(N) | Lab Exercise 4 | Claude, DeepSeek (comparison) |
| 3 | Form request for adding a member | Own project (gym management system) | DeepSeek |
| 4 | Action that generates the member code | Own project (gym management system) | DeepSeek |
| 5 | Filament form for adding a member | Own project (gym management system) | DeepSeek |

---

## Prompt 1: OOP Refactoring (Lab Exercise 1)

**Goal:** Change the salary code (3 lists + `if/else`) to clean OOP.
**Model:** Claude

### Weak prompt

```
convert this code to OOP
```

(Original code pasted after it.)

**Weak result:**

```python
from abc import ABC, abstractmethod


class Employee(ABC):
    def __init__(self, name: str, hours: float):
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        """Return the salary for this employee."""

    def __str__(self) -> str:
        return f"{self.name} {self.calculate_salary()}"


class FullTimeEmployee(Employee):
    HOURLY_RATE = 25
    BASE_BONUS = 500

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE + self.BASE_BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


class Payroll:
    def __init__(self, employees: list[Employee] | None = None):
        self.employees = employees or []

    def add(self, employee: Employee) -> None:
        self.employees.append(employee)

    def print_salaries(self) -> None:
        for employee in self.employees:
            print(employee)


if __name__ == "__main__":
    payroll = Payroll([
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
        FullTimeEmployee("Omar", 150),
    ])
    payroll.print_salaries()
```

Same output as the original (4500, 1600, 4250), but no table, no tests, no new-type example. The print is inside the class, and `list[Employee] | None` needs Python 3.10+.

### Improved prompt

```
You are a Python code quality engineer.

Refactor the code below to clean OOP.

Rules:
- single responsibility: salary logic, data and printing must be separate
- abstract base class Employee with abstract calculate_salary()
- FullTimeEmployee and PartTimeEmployee must override it (polymorphism)
- adding a new employee type must not change the old code
- full time = hours * 25 + 500, part time = hours * 20
- no print inside the employee classes
- Python 3.8 compatible, no external libraries

Output:
1. before/after table
2. final code
3. small example of adding a new type (Intern) without touching old classes
4. 3 assert tests: Ahmad 4500, Sarah 1600, Omar 4250

Code:
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
```

**Improved result:**

| Concern | Before | After |
|---|---|---|
| Data | 3 parallel lists, linked by index | `Employee` objects (name + hours) |
| Salary logic | `if/else` on a type string | `calculate_salary()` per subclass (polymorphism) |
| Printing | Mixed into the calculation | Separate `print_payroll()` function |
| New type | Edit the `if/else` | Add a new subclass, no old code touched |
| Testability | Only via stdout | Pure methods, easy to assert |

Final code:

```python
from abc import ABC, abstractmethod
from typing import Dict, List, Type


# ---------- Salary logic (one class per employee type) ----------
class Employee(ABC):
    def __init__(self, name: str, hours: float) -> None:
        self.name = name
        self.hours = hours

    @abstractmethod
    def calculate_salary(self) -> float:
        """Return the salary for this employee."""


class FullTimeEmployee(Employee):
    HOURLY_RATE = 25
    BONUS = 500

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE + self.BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


# ---------- Data: type registry + creation ----------
_REGISTRY: Dict[str, Type[Employee]] = {}


def register(type_name: str):
    """Class decorator: new types register themselves."""
    def decorator(cls: Type[Employee]) -> Type[Employee]:
        _REGISTRY[type_name] = cls
        return cls
    return decorator


register("FullTime")(FullTimeEmployee)
register("PartTime")(PartTimeEmployee)


def create_employee(type_name: str, name: str, hours: float) -> Employee:
    try:
        return _REGISTRY[type_name](name, hours)
    except KeyError:
        raise ValueError("Unknown employee type: " + type_name)


def load_employees() -> List[Employee]:
    raw = [
        ("Ahmad", "FullTime", 160),
        ("Sarah", "PartTime", 80),
        ("Omar", "FullTime", 150),
    ]
    return [create_employee(t, n, h) for n, t, h in raw]


# ---------- Printing ----------
def print_payroll(employees: List[Employee]) -> None:
    for emp in employees:
        print(emp.name, emp.calculate_salary())


if __name__ == "__main__":
    print_payroll(load_employees())
```

Adding `Intern` without touching old code:

```python
# intern.py (separate file or section; nothing above is edited)
@register("Intern")
class InternEmployee(Employee):
    HOURLY_RATE = 10

    def calculate_salary(self) -> float:
        return self.hours * self.HOURLY_RATE


intern = create_employee("Intern", "Lina", 100)
print(intern.name, intern.calculate_salary())  # Lina 1000
```

Tests:

```python
def test_salaries():
    ahmad = create_employee("FullTime", "Ahmad", 160)
    sarah = create_employee("PartTime", "Sarah", 80)
    omar = create_employee("FullTime", "Omar", 150)

    assert ahmad.calculate_salary() == 4500
    assert sarah.calculate_salary() == 1600
    assert omar.calculate_salary() == 4250


test_salaries()
print("All tests passed")
```

### What I noticed (Evaluate → Iterate)

- I ran the final code: same output as the original, all asserts pass.
- I added "no print inside the employee classes" and "Python 3.8 compatible" because of the first answer.
- The `Intern` example and the asserts let me check "no change in old code".
- The registry is more than needed. Next time: "keep it simple, no registry".

### Why the improved prompt is better

The weak prompt left the design, the Python version and the format to the model. The improved prompt gave rules, formulas and the output format, and the asserts proved that a new type needs no change in old code.

---

## Prompt 2: Two Sum – O(N²) to O(N) (Model comparison: Claude vs DeepSeek)

**Source:** Lab Exercise 4
**Goal:** Change the Two Sum function to O(N), with edge cases and tests.
**Models:** Claude and DeepSeek (same prompts, a new chat for each)

### Weak prompt

```
speed up this code
```

(Original `two_sum` pasted after it: two loops, returns the first pair `[i, j]` with `i < j`.)

**Weak result, Claude:**

```python
def two_sum(nums, target):
    seen = {}  # value -> index
    for i, n in enumerate(nums):
        j = seen.get(target - n)
        if j is not None:
            return [j, i]
        seen[n] = i
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

O(N) time, O(N) space. It says the pair can differ from the original when several pairs are valid.

**Weak result, DeepSeek:**

```python
def two_sum(nums, target):
    seen = {}  # value -> earliest index

    for i, num in enumerate(nums):
        need = target - num
        if need in seen:
            return [seen[need], i]
        if num not in seen:      # keep earliest index for duplicates
            seen[num] = i

    return None


print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

```python
from collections import defaultdict

def two_sum_exact(nums, target):
    positions = defaultdict(list)
    for i, num in enumerate(nums):
        positions[num].append(i)

    ptr = {num: 0 for num in positions}

    for i, num in enumerate(nums):
        need = target - num
        if need not in positions:
            continue

        lst = positions[need]
        p = ptr[need]

        while p < len(lst) and lst[p] <= i:
            p += 1

        ptr[need] = p

        if p < len(lst):
            return [i, lst[p]]

    return None
```

Same idea, O(N). It also gave `two_sum_exact` to match the original pair. Neither model gave a table or asserts.

### Improved prompt

```
You are a Python developer who cares about performance.

Rewrite this Two Sum function from O(N²) to O(N) time.

Rules:
- one loop over the list, use a dict (hash map)
- if many pairs are valid, return the same pair as the original code
- handle: empty list, no solution (return None), negative numbers, same number twice (like [3, 3] with target 6)
- Python 3.8, no libraries, no print inside the function

Output:
1. complexity table: before / after (time and space)
2. final code
3. assert tests for every edge case above

Code:
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None
```

**Improved result, both models (complexity table):**

| | Time | Space |
|---|---|---|
| Before (nested loops) | O(N²) | O(1) |
| After (one loop + dict) | O(N) | O(N) |

**Improved result, Claude:**

```python
from typing import List, Optional


def two_sum(nums: List[int], target: int) -> Optional[List[int]]:
    first_seen = {}   # value -> first index where it appears
    best = None       # best pair so far: smallest i, then smallest j
    for j, x in enumerate(nums):
        i = first_seen.get(target - x)
        if i is not None and (best is None or i < best[0]):
            best = [i, j]
            if i == 0:        # i can't get smaller; this j is the smallest for i=0
                break
        if x not in first_seen:
            first_seen[x] = j
    return best
```

```python
assert two_sum([2, 7, 11, 15], 9) == [0, 1]           # basic
assert two_sum([], 5) is None                          # empty list
assert two_sum([5], 10) is None                        # single element, no self-pairing
assert two_sum([1, 2, 3], 100) is None                 # no solution
assert two_sum([-3, 4, 3, 90], 0) == [0, 2]            # negatives
assert two_sum([-1, -2, -3, -4], -6) == [1, 3]         # all negative
assert two_sum([3, 3], 6) == [0, 1]                    # same number twice
assert two_sum([3, 2, 4], 6) == [1, 2]                 # 3 must not pair with itself
assert two_sum([1, 2, 3, 4], 5) == [0, 3]              # many pairs: same as original
assert two_sum([1, 1, 1, 1], 2) == [0, 1]              # duplicates
assert two_sum([0, 4, 0], 0) == [0, 2]                 # zeros
```

**Improved result, DeepSeek:**

```python
def two_sum(nums, target):
    seen = {}          # value -> earliest index at which that value appeared
    best = None        # (i, j) pair, i < j

    for j, value in enumerate(nums):
        i = seen.get(target - value)
        if i is not None and (best is None or i < best[0]):
            best = (i, j)
            if i == 0:          # no smaller first index is possible -> optimal
                break
        if value not in seen:   # keep the FIRST occurrence, later ones are useless
            seen[value] = j

    return None if best is None else [best[0], best[1]]
```

```python
# --- empty list ---
assert two_sum([], 5) is None
assert two_sum([], 0) is None

# --- no solution ---
assert two_sum([1, 2, 3], 100) is None
assert two_sum([1], 2) is None                # single element
assert two_sum([0], 0) is None                # element cannot pair with itself

# --- negative numbers ---
assert two_sum([-3, 4, 3, 90], 0) == [0, 2]
assert two_sum([-1, -2, -3, -4], -7) == [2, 3]
assert two_sum([-5, 10, 4], 5) == [0, 1]

# --- same number twice ---
assert two_sum([3, 3], 6) == [0, 1]
assert two_sum([3, 3, 3], 6) == [0, 1]
assert two_sum([0, 0], 0) == [0, 1]
assert two_sum([4, 4, 4, 4], 8) == [0, 1]

# --- same pair as the original O(N^2) scan (smallest i, then smallest j) ---
assert two_sum([2, 7, 11, 15], 9) == [0, 1]
assert two_sum([1, 2, 3, 4], 5) == [0, 3]     # NOT [1, 2]
assert two_sum([1, 1, 1, 1], 2) == [0, 1]
assert two_sum([5, 5, 1, 9], 10) == [0, 1]

# --- cross-check against a brute-force reference on fixed inputs ---
def _brute(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

for _nums in ([], [1], [3, 3], [0, 0, 0], [1, 2, 3, 4], [2, 7, 11, 15],
              [-3, 4, 3, 90], [-1, -2, -3, -4], [5, 5, 1, 9], [1, 1, 1, 1],
              [4, 4, 4, 4], [6, 1, 9, -3, 0]):
    for _t in (-7, -2, 0, 1, 2, 5, 6, 8, 9, 10, 100):
        assert two_sum(_nums, _t) == _brute(_nums, _t), (_nums, _t)
```

Both keep the first index of each value and keep the pair with the smallest `i`, like the original (`[1, 2, 3, 4]`, target 5 gives `[0, 3]`).

### Comparison

| Point | Claude | DeepSeek |
|-------|--------|----------|
| Correctness | Weak: same pair as the original in 95.1% of 20,000 random tests. Improved: 0 differences in 50,000 tests | Weak: 98.4% (`two_sum_exact`: 100%). Improved: 0 differences in 50,000 tests |
| Follows the rules | Yes | Yes |
| Output format | Table + code + 11 asserts | Table + code + 16 asserts + brute-force check |
| Speed (N = 20,000, no solution) | 0.0027 s (original: 6.4 s) | 0.0018 s (original: 6.4 s) |
| Notes | Shorter, easy to read | Longer, more tests |

### What I noticed (Evaluate → Iterate)

- I ran all the code and compared it with the original on random lists. All asserts pass.
- With the weak prompt the pair was sometimes different, so I added "return the same pair as the original code".
- I added the table and "assert tests for every edge case" because the weak answers had neither.
- With the improved prompt both models gave almost the same code. Next time: "max 10 asserts".

### Why the improved prompt is better

The weak prompt let each model choose its own solution and format. The improved prompt fixed the method, the edge cases and the output, and "same pair as the original" removed the pair problem.

---

## Prompt 3: Form request for adding a member (own project)

**Source:** Own project: gym management system (Laravel + Filament 5, Arabic UI)
**Model:** DeepSeek

### Weak prompt

```
write a Laravel form request for adding a member
```

**Weak result summary:**
A generic request in `App\Http\Requests` with fields my project does not have (`first_name`, `email`, `address`, `avatar`, `accept_terms`, ...). `authorize()` only checked login, messages were English, and it added a controller example. No `full_name`, emergency contact or `health_notes`.

### Improved prompt

```
You are a senior Laravel engineer.

Task: write app/Http/Requests/Members/StoreMemberRequest.php (namespace App\Http\Requests\Members).

Context:
- Gym management system, Arabic UI. Laravel + Filament 5.11.4.
- This request is only a SOURCE OF RULES. The Action CreateMember calls Validator::make($data, $request->rules(), $request->messages(), $request->attributes()). The Action also trims strings and turns '' into null, so do NOT add prepareForValidation().
- Authorization is done inside the Action with Gate::forUser($actor)->authorize(...). So authorize() just returns true.

Fields and rules (use exactly these, nothing else):
- full_name: required, string, max 120
- phone: required, string, max 20
- gender: nullable, string, max 10, allowed values male,female
- birth_date: nullable, date, not after today's business date (use the existing global helper business_date(); do not reimplement it)
- emergency_contact_name: nullable, string, max 120
- emergency_contact_phone: nullable, string, max 20
- health_notes: nullable, string, max 65535
- notes: nullable, string, max 65535
- joined_on: nullable, date

Constraints:
- Do NOT add any other field (no email, no code, no created_by, no id, no avatar, no terms).
- No hardcoded English text. messages() returns []. attributes() returns Arabic labels with __('gym.members.fields.<field>').
- Return types on all methods.

Output:
1. the full file
2. a table: field -> rule -> reason
3. the list of lang keys you used (so I can add them to lang/ar/gym.php)
```

**Improved result (code):**

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests\Members;

use DateTimeInterface;
use Illuminate\Foundation\Http\FormRequest;

/**
 * Source of validation rules for creating a member.
 *
 * This class intentionally contains no authorization logic and no
 * prepareForValidation(): the CreateMember action trims strings, normalizes
 * empty strings to null, and performs the Gate check for the acting user.
 * It consumes rules(), messages() and attributes() via Validator::make().
 */
class StoreMemberRequest extends FormRequest
{
    /**
     * Authorization is handled by the CreateMember action via the Gate.
     */
    public function authorize(): bool
    {
        return true;
    }

    /**
     * @return array<string, array<int, string>>
     */
    public function rules(): array
    {
        return [
            'full_name'               => ['required', 'string', 'max:120'],
            'phone'                   => ['required', 'string', 'max:20'],
            'gender'                  => ['nullable', 'string', 'max:10', 'in:male,female'],
            'birth_date'              => ['nullable', 'date', 'before_or_equal:' . $this->businessDateForValidation()],
            'emergency_contact_name'  => ['nullable', 'string', 'max:120'],
            'emergency_contact_phone' => ['nullable', 'string', 'max:20'],
            'health_notes'            => ['nullable', 'string', 'max:65535'],
            'notes'                   => ['nullable', 'string', 'max:65535'],
            'joined_on'               => ['nullable', 'date'],
        ];
    }

    /**
     * No custom messages: Laravel's default (localized) messages are used.
     *
     * @return array<string, string>
     */
    public function messages(): array
    {
        return [];
    }

    /**
     * Arabic attribute labels for validation messages.
     *
     * @return array<string, string>
     */
    public function attributes(): array
    {
        return [
            'full_name'               => __('gym.members.fields.full_name'),
            'phone'                   => __('gym.members.fields.phone'),
            'gender'                  => __('gym.members.fields.gender'),
            'birth_date'              => __('gym.members.fields.birth_date'),
            'emergency_contact_name'  => __('gym.members.fields.emergency_contact_name'),
            'emergency_contact_phone' => __('gym.members.fields.emergency_contact_phone'),
            'health_notes'            => __('gym.members.fields.health_notes'),
            'notes'                   => __('gym.members.fields.notes'),
            'joined_on'               => __('gym.members.fields.joined_on'),
        ];
    }

    /**
     * Normalize the global business_date() helper into a Y-m-d string
     * usable by the before_or_equal rule, without reimplementing it.
     */
    private function businessDateForValidation(): string
    {
        $businessDate = business_date();

        return $businessDate instanceof DateTimeInterface
            ? $businessDate->format('Y-m-d')
            : (string) $businessDate;
    }
}
```

Lang keys:

```php
'members' => [
    'fields' => [
        'full_name'               => 'الاسم الكامل',
        'phone'                   => 'رقم الهاتف',
        'gender'                  => 'الجنس',
        'birth_date'              => 'تاريخ الميلاد',
        'emergency_contact_name'  => 'اسم جهة الاتصال للطوارئ',
        'emergency_contact_phone' => 'رقم هاتف جهة الاتصال للطوارئ',
        'health_notes'            => 'ملاحظات صحية',
        'notes'                   => 'ملاحظات',
        'joined_on'               => 'تاريخ الانضمام',
    ],
],
```

### What I noticed (Evaluate → Iterate)

- The weak answer had the wrong namespace, invented fields and a login check in `authorize()`. The improved prompt fixed all three.
- The 9 fields match my list, with no extra field.
- It added a private helper for `business_date()` that I did not ask for. Next time: "call business_date() directly".

### Why the improved prompt is better

The weak prompt said nothing about my project, so the model guessed a generic member. The improved prompt gave the namespace, the exact fields with limits, and the role of the class.

---

## Prompt 4: Action that generates the member code (own project)

**Source:** Own project: gym management system
**Model:** DeepSeek

### Weak prompt

```
write a Laravel class that generates a member code
```

**Weak result summary:**
A `MemberCodeGenerator` service with 3 strategies, a new config file, a new migration (`member_code_sequences`), a model event, and a column named `member_code`. My column is `code`, and the code comes from the member id.

### Improved prompt

```
You are a senior Laravel engineer.

Task: write app/Actions/Members/GenerateMemberCode.php (namespace App\Actions\Members) with one public method: execute(Member $member): string.

Context:
- The member code is built from the member's database id: prefix + id padded with zeros. Example: M-000001.
- Prefix = config('gym.member_code_prefix') (value "M-"). Pad length = config('gym.code_pad') (value 6). Both keys already exist.
- The members table already has a nullable UNIQUE column named `code`. It is NOT in $fillable.
- This Action is called by CreateMember inside the same DB transaction, right after the member row is created. It has no permission check.

Rules:
- If $member->code is already set, return it unchanged and do not write anything.
- Otherwise build the code from $member->id, save it with forceFill(['code' => ...])->save(), and return it.
- It must work for a soft-deleted member (do not run any query that skips trashed rows).

Constraints:
- No sequence table, no migration, no new config file, no random strategy, no model event.
- No new dependencies. Return types on all methods.

Output:
1. the full file
2. three short test case descriptions (new member, member that already has a code, soft-deleted member), without code
3. one sentence: why no sequence table is needed here
```

**Improved result (code):**

```php
<?php

namespace App\Actions\Members;

use App\Models\Member;

class GenerateMemberCode
{
    /**
     * Build and persist the member code for the given member.
     *
     * The code is derived from the member's own primary key, which already
     * exists because this runs inside the CreateMember transaction right
     * after the row has been inserted.
     */
    public function execute(Member $member): string
    {
        if (filled($member->code)) {
            return $member->code;
        }

        $code = $this->buildCode($member);

        $member->forceFill(['code' => $code])->save();

        return $code;
    }

    /**
     * Compose prefix + zero-padded primary key (e.g. "M-000001").
     */
    private function buildCode(Member $member): string
    {
        $prefix = (string) config('gym.member_code_prefix');
        $pad = (int) config('gym.code_pad');

        return $prefix.str_pad((string) $member->getKey(), $pad, '0', STR_PAD_LEFT);
    }
}
```

The auto-increment id is already unique, so no counter table is needed.

### What I noticed (Evaluate → Iterate)

- The key sentence was "the code is built from the member's database id". Without it the model made its own counter table.
- It uses `filled()`, so an empty string also counts as not set.
- The model gave the 3 tests only as descriptions. Next time: ask for them as code.

### Why the improved prompt is better

The weak prompt made the model design a general generator. The improved prompt gave the formula, the config keys, the column name and where the Action is called, and listed what not to add.

---

## Prompt 5: Filament form for adding a member (own project)

**Source:** Own project: gym management system (Filament 5.11.4)
**Model:** DeepSeek

### Weak prompt

```
write a Filament form for adding a member
```

**Weak result summary:**
A `CreateMember` page with the old `Filament\Forms\Form`, invented fields (`name`, `email`, `role`, `bio`), `->alpha()` on the name (it rejects spaces), English labels, and a `Repeater` example.

### Improved prompt

```
You are a Filament 5 developer.

Task: write app/Filament/Resources/Members/Schemas/MemberForm.php (namespace App\Filament\Resources\Members\Schemas), a final class with one static method: configure(Schema $schema): Schema.

Context:
- Filament 5.11.4. Use Filament\Schemas\Schema (NOT the old Filament\Forms\Form) and the field components from Filament\Forms\Components.
- This form is for ADDING a gym member. The create page will call the CreateMember Action (not part of this task). Real validation is done by StoreMemberRequest rules inside the Action, so here use only UX limits that match them.

Fields (exactly these, in two columns):
- full_name: text, required, max length 120
- phone: tel, required, max length 20
- gender: select, options male and female
- birth_date: date picker, max date = today
- joined_on: date picker, default today
- emergency_contact_name: text, max length 120
- emergency_contact_phone: tel, max length 20
- health_notes: textarea, full width, visible only if auth()->user()?->can('members.health_notes')
- notes: textarea, full width

Constraints:
- No hardcoded text. Every label and option uses __('gym.members.fields.<field>') or __('gym.members.gender.<value>').
- Do not use ->alpha() (it rejects spaces and Arabic names have spaces).
- No email, role, bio, avatar, password, Repeater, unique rule, or relationship.
- Do not write the Resource or the Create page.

Output:
1. the full file
2. the list of all lang keys you used
3. one sentence: why health_notes uses can('members.health_notes')
```

**Improved result (code):**

```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Members\Schemas;

use Filament\Forms\Components\DatePicker;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\Textarea;
use Filament\Forms\Components\TextInput;
use Filament\Schemas\Schema;

final class MemberForm
{
    public static function configure(Schema $schema): Schema
    {
        return $schema
            ->components([
                TextInput::make('full_name')
                    ->label(__('gym.members.fields.full_name'))
                    ->required()
                    ->maxLength(120),
                TextInput::make('phone')
                    ->label(__('gym.members.fields.phone'))
                    ->tel()
                    ->required()
                    ->maxLength(20),
                Select::make('gender')
                    ->label(__('gym.members.fields.gender'))
                    ->options([
                        'male' => __('gym.members.gender.male'),
                        'female' => __('gym.members.gender.female'),
                    ]),
                DatePicker::make('birth_date')
                    ->label(__('gym.members.fields.birth_date'))
                    ->maxDate(today()),
                DatePicker::make('joined_on')
                    ->label(__('gym.members.fields.joined_on'))
                    ->default(today()),
                TextInput::make('emergency_contact_name')
                    ->label(__('gym.members.fields.emergency_contact_name'))
                    ->maxLength(120),
                TextInput::make('emergency_contact_phone')
                    ->label(__('gym.members.fields.emergency_contact_phone'))
                    ->tel()
                    ->maxLength(20),
                Textarea::make('health_notes')
                    ->label(__('gym.members.fields.health_notes'))
                    ->columnSpanFull()
                    ->visible(fn (): bool => auth()->user()?->can('members.health_notes') ?? false),
                Textarea::make('notes')
                    ->label(__('gym.members.fields.notes'))
                    ->columnSpanFull(),
            ])
            ->columns(2);
    }
}
```

Lang keys: `gym.members.fields.*` (9 fields), `gym.members.gender.male`, `gym.members.gender.female`.
`health_notes` uses `can('members.health_notes')` because health information is sensitive and only staff with that permission should see it.

### What I noticed (Evaluate → Iterate)

- Naming `Filament\Schemas\Schema` in the prompt fixed the old `Form` API.
- Without `->alpha()`, Arabic names with spaces are accepted.
- The model gave the gender label keys but not their Arabic text. Next time: ask for the Arabic values.

### Why the improved prompt is better

The weak prompt gave no version, no model and no fields, so the model used an older API and invented a generic member. The improved prompt gave the version, the exact fields with limits, the permission rule, and a list of things not to add.

---

## Final notes

- No passwords, API keys, or personal data were pasted into any model.
- Repo: `track-ai-sharafai` → `week-01/prompts.md`
