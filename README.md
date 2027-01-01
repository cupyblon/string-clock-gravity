# Measure Gravity with a String and a Clock

Use a string, a small weight, and a stopwatch to measure how strongly Earth pulls on things. You don't have to take anyone's word for it.

**[Open the calculator](https://cupyblon.github.io/string-clock-gravity/)**: time your swings, see every step, or work out the math yourself and check your answers. It works on a phone.

| | |
|---|---|
| **Ages** | About 9 to adult. Younger learners guess, count, and time. Older learners do the square roots. |
| **Time** | About 60 minutes |
| **Group size** | 2 or more works best |
| **Math needed** | Multiply, divide, and use the square root button on a calculator |

**Files**

- `README.md`: this lesson plan
- [`worksheet.md`](worksheet.md): blank tables to fill in
- [`answer-key.md`](answer-key.md): expected results (no peeking before you measure)
- [`index.html`](index.html): the code for the [calculator page](https://cupyblon.github.io/string-clock-gravity/)

## What you will learn

1. How to measure gravity at home.
2. What makes a pendulum swing faster or slower, and what doesn't.
3. How to test an idea by making a prediction first.
4. Why a formula is a model, and how to find where it stops working.

## What you need

- Thin string that doesn't stretch, a little over 1 meter (40 inches)
- A small, dense weight, such as a metal nut
- A second, heavier weight, such as a larger nut
- A tape measure
- A stopwatch or phone
- A calculator with a √ button
- Tape, and a solid place to hang the string so it can swing freely
- A printed worksheet and a pencil

**Safety:** use small weights, tie them securely, and keep faces and breakable things out of the swing path. Don't stand on anything wobbly to hang the string.

## Background in plain English

**What is a pendulum?** A weight hanging from a string that can swing back and forth.

**What happens when it swings?**

1. Pulling the weight back also lifts it a little. That stores energy as height.
2. When you let go, gravity pulls it down, and height turns into speed.
3. It passes the bottom and climbs the other side, and speed turns back into height.
4. Air and friction slowly drain the energy, so the swings shrink. The time per swing barely changes.

**What does 9.8 m/s² mean?** Near Earth's surface, a falling object gains about 9.8 meters per second of speed every second, ignoring air. It varies slightly from place to place, from about 9.78 at the equator to 9.83 at the poles.

**Why doesn't a heavier weight swing faster?** Gravity pulls harder on a heavier object, but that object is also harder to get moving. The two effects cancel.

| Mass | Pull of gravity (force) | Acceleration |
|---|---|---|
| 1 kg | 9.8 newtons | 9.8 m/s² |
| 2 kg | 19.6 newtons | 9.8 m/s² |

**Why doesn't a wider swing take longer?** The weight travels farther, but it also moves faster. For small swings, those almost exactly cancel.

## The formula

**T = 2π × √(L ÷ g)**

| Piece | Meaning |
|---|---|
| T | Time for one full swing, over **and back**, in seconds |
| 2π | A number, about 6.28 |
| √ | Square root: what number times itself gives this? √9 = 3 |
| L | Length from the pivot to the **center** of the weight, in meters |
| g | Strength of gravity, about 9.8 m/s² on Earth |

In one sentence: a longer string swings slower, stronger gravity swings it faster, and the formula tells you by how much.

Rearranged to find gravity:

**g = 39.5 × L ÷ T²**

The 39.5 is 4 × π², rounded. T² means T times itself.

### If you pull it back a long way

The formula above assumes a small swing. To see how far off it gets, measure the **pull**: the sideways distance from where the weight hangs at rest to where you let go. Use the same unit for the pull and the length.

| What | Formula | Example: 1 m string, 20 in (0.508 m) pull |
|---|---|---|
| Starting angle | θ = sin⁻¹(pull ÷ L) | sin⁻¹(0.508 ÷ 1) = 30.5° |
| Starting height | h = L × (1 − cos θ) | 1 × (1 − 0.861) = 0.139 m (5.5 in) |
| Top speed at the bottom | v = √(2 × 9.8 × h) | √(2 × 9.8 × 0.139) = 1.65 m/s |
| Wide-swing stretch | 1 + θ²/16 + 11θ⁴/3072, with θ in radians (degrees ÷ 57.3) | 1.018 |

Multiply the formula's time by the stretch to predict a wide swing. Multiply your measured gravity by the stretch **squared** to correct it.

The calculator does this for you. Younger learners can skip the math and just compare the times.

## The lesson

### 1. Guess (5 minutes)

Everyone writes down answers before touching anything:

- How long will 10 full swings take on a 1-meter string?
- Will a heavier weight be faster, slower, or the same?
- Will a wider swing take more time, less time, or the same?

### 2. Set up (10 minutes)

1. Hang the string from something that doesn't wobble.
2. Tie on the small weight.
3. Measure **1 meter from the pivot to the center of the weight**. Adjust until it's right.

### 3. Measure (15 minutes)

1. Pull the weight back about 10 cm (4 inches) sideways and let go. Don't push. Write down how far you pulled it.
2. As it passes the lowest point, start the timer and say "**zero**."
3. Count each time it passes that point **going the same direction**.
4. Stop the timer at 10.
5. Repeat three times and average the results.

Why 10 swings? Your thumb might be off by 0.2 seconds. Spread over 10 swings, that's only 0.02 seconds per swing.

### 4. Calculate (10 minutes)

Example: 1-meter string, 10 swings in 20.1 seconds.

1. Time for one swing: 20.1 ÷ 10 = 2.01
2. Square it: 2.01 × 2.01 = 4.04
3. Multiply the length: 39.5 × 1 = 39.5
4. Divide: 39.5 ÷ 4.04 = **9.78 m/s²**

Now use your own numbers.

### 5. Predict, then test (10 minutes)

This is the most important step. Use the formula to predict something you haven't measured yet.

For a 25 cm string:

1. 0.25 ÷ 9.8 = 0.0255
2. √0.0255 = 0.160
3. 6.28 × 0.160 = 1.00 second per swing

Write down the prediction for your swing count, and **then** shorten the string and test it. Count 20 swings for short strings, because small timing errors matter more.

Two more lengths to try:

| Length | L ÷ 9.8 | Square root | × 6.28 = T |
|---|---|---|---|
| 50 cm (0.5 m) | 0.0510 | 0.226 | 1.42 s |
| 2 m (only with a safe, high place to hang it) | 0.204 | 0.452 | 2.84 s |

### 6. Change one thing at a time (10 minutes)

Go back to the 1-meter string.

- **Heavier weight:** keep 1 meter to its center, or you've changed two things.
- **Wider small swing:** compare 5 cm with 15 cm.
- **Very wide swing:** with the string tight, pull it back 20 inches (about 30°), then 34 inches (about 60°). Clear the area first. The swings shrink as they go, so time only 3 to 5.
- **Compare:** calculate gravity with the simple formula, then with the wide-swing correction. Gravity didn't change, so which answer makes more sense?

## What this shows, and what it doesn't

**It shows:**

- You can measure gravity yourself and compare it with the published value.
- Different string lengths all give nearly the same gravity.
- The formula can predict a result before you test it.

**It doesn't show:**

- That the formula is perfect or proven forever. Evidence supports a model, and a better test can still find its limits.
- The shape of the Earth. This measures the strength of gravity where you are. Shape needs different evidence.

## All models are wrong, but some are useful

That idea comes from the statistician George Box. A model is a simplified picture of the world, so the useful questions are *how wrong is it?* and *where does it break?*

You can find a breaking point yourself. This formula assumes small swings. At 60°, the real swing takes about 7% longer than the formula says. The wide-swing correction is a better model, but it isn't perfect either: it uses your starting pull, and real swings shrink as they go, so it corrects a little too much. Both formulas ignore air, the weight of the string, and friction at the pivot.

## If your result looks wrong

| What you see | Likely cause |
|---|---|
| About 10 seconds for 10 swings at 1 meter | You counted over and back as two swings |
| About 18 seconds at 1 meter | You said "one" instead of "zero" at the start, so you timed 9 swings |
| Gravity comes out a little high or low every time | The length is off. Measure to the center of the weight |
| Results jump around | The pivot is wobbling, or you need more swings |
| The weight moves in a circle | It was pushed sideways. Let go without pushing |

Don't explain away an odd result. Ask "what could have caused that?" and test your answer.

## Talk about it

1. Which guess surprised you most?
2. Why is predicting first more convincing than explaining afterward?
3. What result would have made you doubt the formula?
4. On the Moon, gravity is about 1.62 m/s². Would the pendulum be faster or slower?
5. Where else do people use models that are useful but not perfect?

## License

Created by cupyblon. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt this lesson, including commercially, as long as you give credit.
