# AI Evolution 2026
# Heat transfer: results
Week10

| Check | Result |
|---|---|
| New points | Biggest error 0.366 at the checking points, 0.369 at 1,000 new points |
| Must always be true | Holds at 100.0% of 2,000 moments |
| 20% wrong-law test | The answer moves by 26.5; the model's own score did not warn us |

**What the law leaves out:** The model assumes constant heat capacity and heat-transfer coefficient. Heat transfer coefficients often change with temperature.

Week 11
# Heat transfer: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.365 |
| Success test | passed |
| Training time | 5 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 2.78 |
| Outside the range: law-learner / example-learner | 0.271 / 11.4 |
| Smallest model that passes | 13 numbers at 16 bits = 26 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 21.55, 10.15, 0.02 |
| Language model: biggest error / spread of its answers | 200 / 21.5 |
| Time per answer: language model / your model | about 10.6 s / 9.2 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.366 at the checking points, 0.369 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| k changed by 20% | the answer moves by 26.5; the model's own score did not warn us |

**What the law leaves out:** The model assumes constant heat capacity and heat-transfer coefficient. Heat transfer coefficients often change with temperature.

 
