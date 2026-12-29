# Poisoned Wine (Divide and Conquer)

A C++ solution to the poisoned wine puzzle. This is Task 7 of the EED461 Design and Analysis of Algorithms group project, Ain Shams University, 2026/2027.

## The problem

One of 1000 wine barrels is poisoned, and the poison kills exactly 30 days after tasting. The feast is in 5 weeks (35 days). Can 10 testers find the poisoned barrel in time? Can 8?

**Answer:** yes for both. The minimum is 7 testers.

## The idea

There is time for two tasting days: day 0 and day 5. So each tester has 3 possible results:

| Result | Meaning |
|---|---|
| 0 | Survives |
| 1 | Dies on day 30 (drank the poison on day 0) |
| 2 | Dies on day 35 (drank the poison on day 5) |

So `k` testers can tell apart 3^k barrels. 3^7 = 2187 is enough for 1000 barrels, but 3^6 = 729 is not.

1. **Divide:** split the barrels into 3 parts.
2. **Conquer:** one tester skips part 0, drinks part 1 on day 0, and drinks part 2 on day 5. The other testers repeat the same idea inside each part.
3. **Combine:** nothing to merge. To find the barrel, follow the testers' results down the same splits.

Building the schedule takes Θ(n log n) time. Finding the barrel from the results takes Θ(log n).

## Run it

```
g++ -std=c++11 task7_poisoned_wine.cpp -o wine
./wine < task7_test_input.txt
```

The input is one or more tester counts. For each one, the program says if it is possible and tests the plan with every one of the 1000 barrels as the poisoned one.

| Testers | 3^k | Result |
|---|---|---|
| 10 | 59049 | Possible, all 1000 barrels verified |
| 8 | 6561 | Possible, all 1000 barrels verified |
| 7 | 2187 | Possible (minimum), all 1000 barrels verified |
| 6 | 729 | Not possible |

The full output is in [task7_expected_output.txt](task7_expected_output.txt).

## Files

| File | Content |
|---|---|
| `task7_poisoned_wine.cpp` | The solution |
| `task7_test_input.txt`, `task7_expected_output.txt` | Test input and its output |
| `docs/Report.pdf` | Report section with the full complexity analysis |
| `docs/Slides.pptx` | Presentation |
| `demo/task7-poisoned-wine.mp4` | Recorded explanation and demo |

Made by Mina Faleh Aziz.
