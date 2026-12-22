Written 2023-01-25 11:48 KST · Updated 2026-12-22 17:23 KST

# FP32 Arithmetic Units in Verilog

Verilog adder/subtractor, multiplier and divider for IEEE 754 single-precision (32-bit) floating-point numbers. They were built in January 2023 for an undergraduate competition project, targeting the Zybo Z7-20 board. Each unit updates its result register on every clock and is reset by `reset_n` (active-low, asynchronous).

## Units

The sources are in `floating_point_number_calculator/`. Inputs `A`, `B` and output `result` are all single-precision bit patterns (1 sign bit, 8 exponent bits, 23 mantissa bits).

| File | Module | Behavior |
|---|---|---|
| `Fadder_Fsubtractor.v` | `Fadder_Fsubtractor` | Computes A+B when `IsSub`=0 and A−B when `IsSub`=1. It takes the operand with the larger magnitude as the reference, shifts the other mantissa right by the exponent difference, adds or subtracts, and normalizes the result. This is a behavioral model whose normalization uses a `while` loop. |
| `Fadder_Fsubtractor_synth.v` | `Fadder_Fsubtractor` | The same unit with the normalization loop rewritten to be synthesizable |
| `Fadder_Fsubtractor_synth_v2.v` | `Fadder_Fsubtractor` | The synthesizable version with fewer registers |
| `Fmultiplier.v` | `Fmultiplier` | XORs the signs and adds the exponents, then subtracts the bias (127). It multiplies the 24-bit mantissas (hidden bit included), then normalizes and rounds the product. It returns 0 when an input is 0 and flags exceptional inputs on the `exception` output. |
| `Fdivider.v` | `Fdivider` | Computes 1/B by Newton–Raphson, then A×(1/B). It maps the mantissa of B to D in [0.5, 1), starts from a linear initial estimate and iterates x ← x(2 − D·x) three times. It is built only from instances of the multiplier and subtractor above, so A and B must be held until the result appears. |

The three adder files define the same module name, so add only one of them to a project.

## Verification

- `test_bench/`: a testbench for each unit (`Fadder_Fsubtractor_tb.v`, `Fmultiplier_tb.v`, `Fdivider_tb.v`). Each applies random inputs on every clock.
- `test_bench/100_test_result/`: spreadsheets that list, for 100 input pairs per operation (add, subtract, multiply, divide), the expected value next to the simulated value.
- `real_to_float/real_to_float.py`: converts a tab-separated list of real numbers (`example.txt`) into 32-bit binary strings and writes them to `new_file.csv`. It was used to prepare test inputs.

## Usage

```bash
pip install -r requirements.txt        # bitstring
cd real_to_float && python real_to_float.py
```

To simulate, add the sources in `floating_point_number_calculator/` and the testbench you want to a Vivado project and run a behavioral simulation.

## Known limitations

- Overflow and underflow are not handled (see the NOTE in the source headers).
- The adder drops the bits shifted out during alignment (no rounding). The multiplier's rounding also differs from IEEE 754 round-to-nearest-even.
- The adder returns 0 whenever the two inputs have identical bits, regardless of `IsSub` (so A+A also gives 0).
- Infinity and NaN handling is incomplete: the multiplier's NaN check compares the exponent with `8'b1` instead of `8'hFF`.
- `Fdivider_tb.v` currently instantiates `Fmultiplier`; change it to `Fdivider` to simulate division.

## Neural network demo

`DNN.v` and `Neural_Netowrk/` hold a small neural network built from these units (3 inputs, 3 hidden neurons, 1 output, sigmoid activation, trained by backpropagation). It takes the price, distance and free spaces of a parking lot and predicts a user's rating. The structure is an unpolished early experiment, so treat it only as an example of wiring the units together. Its testbenches are `DNN_tb.v`, `sigmoid_tb.v`, `sigmoid_deriv_tb.v`, `backprop_step1_tb.v` and `backprop_step2_tb.v` in `test_bench/`.

<details>
<summary>Original description of the demo</summary>

When people look for a parking space today, they can find parking lots simply by searching in existing apps such as Naver Map or Google Maps. However, the results are usually ranked only by distance from the user's location. Studies of parking demand show that, besides distance, many factors affect the demand for a parking lot, such as parking generation per unit area, the peak concentration rate and the hourly fee. With this in mind, we train a circuit we designed on data in which users rated parking lots on three factors. The trained circuit predicts a given user's rating of a parking lot.

**1. Computation in the parking lot selection system**

The system maps three data items (price, distance and remaining spaces) onto each item's own scale and treats them as three inputs. It weights these inputs differently and recommends the data, that is, the parking lot, with the highest output.

To weight each item, it follows the basic neuron structure: multiply the inputs by weights and pass the result through a sigmoid function. We chose the sigmoid as the activation function because, unlike a step function, it is differentiable and lets us look at a wide range of data. All signals are processed as 32-bit floating-point numbers, which keeps the numbers in a normalized form and makes the arithmetic simpler.

![noname01](https://user-images.githubusercontent.com/88180151/215572145-60c56281-e650-4543-b86f-bf2c86bff460.png)

Figure: forward propagation

In this block diagram, W1–W12 are the weights, and Z1–Z4 are the sums of the lines connected to them. For example, Z1 is (Input1 * W1 + Input2 * W4 + Input3 * W7) and Z4 is (H1 * W10 + H2 * W11 + H3 * W12). H1, H2, H3 and O1 are Z1–Z4 passed through the sigmoid function.

**2. Training the parking lot selection system**

Many factors matter when choosing a parking lot, such as price, remaining spaces and distance, but each person weighs them differently. The system is designed to reflect these differences in preference.

It uses backpropagation. It first runs forward propagation with random weights, in the order drawn in the circuit diagram. It then compares the target value we set with the actual value from forward propagation, and uses the error to update the weights by backpropagation.

![noname02](https://user-images.githubusercontent.com/88180151/215572254-5f28ab59-af8d-401c-bca1-be60ab54810e.png)

Figure: backpropagation, step 1

In step 1, the target value is o1 and the value obtained with the random weights is z4. The error E follows the mean squared error, (o1 - z4)^2. We express how much each weight (w10–w12) affects E with an approximation of the partial derivative, then add that amount to the weight or subtract it.

![noname03](https://user-images.githubusercontent.com/88180151/215572314-20e7a0b6-c6cf-4e99-a873-190df93472d9.png)

Figure: backpropagation, step 2

In step 2, as in step 1, we express how much each weight (W1–W9) affects E with an approximation of the partial derivative and adjust the weight by that amount. In the figure, multiplying the inputs X1, X2 and X3 from the data set by random weights gives Z1, and passing Z1 through the sigmoid gives H1. We then plug these values into the partial-derivative approximations prepared in advance to get the amount to add to or subtract from each weight.

</details>
