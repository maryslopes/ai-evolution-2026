# AI Evolution 2026
# Heat transfer: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 49.1 |
| Success test | passed |
| Training time | 4 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 3.65 |
| Outside the range: law-learner / example-learner | 14.2 / 16.1 |
| Smallest model that passes | 33 numbers at 8 bits = 33 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 0.047, 467.08, 21.67 |
| Language model: biggest error / spread of its answers | 446 / 467 |
| Time per answer: language model / your model | about 11 s / 5.9 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 49.1 at the checking points, 49.2 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| k changed by 20% | the answer moves by 0.403; the model's own score did not warn us |

**What the law leaves out:** The model assumes constant heat capacity and heat-transfer coefficient. Heat transfer coefficients often change with temperature.

Saved: 7 figures, results.md and results_tables.tex, all in report_pack.zip. Download it from the folder icon on the left.


 
