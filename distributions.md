# Distributions Task

Please work in teams and research the distributions in the table below. Each team has 1.5 hours to research and learn about and give a short presentation (7 mins).

Your presentation should include:

- when the distribution occurs
- special properties of the distribution
- a comparison with the normal distribution (for non-normal distributions)
- how to test for normality (for the normal distribution)
- why does it matter?


Some reasons why knowledge of a distributions is important?

1. Proper outliers handling
2. Correct hypothesis creation
3. Better model fit
4. Realistic tests

[What is a statistical distribution?](https://youtu.be/oI3hZJqXJuc) on StatsQuest

| Team | Distributions                   | Starting notebook                                                                            |
| ---- | ------------------------------- | -------------------------------------------------------------------------------------------- |
| 1    | Bernoulli, Uniform and Binomial | [1_Binomial_and_Friends](notebooks/1_Binomial_and_Friends.ipynb)                             |
| 2    | Normal                          | [2_Normal_and_Paranormal_Distribution](notebooks/2_Normal_and_Paranormal_Distribution.ipynb) |
| 3    | Poisson                         | [3_Poisson](notebooks/3_Poisson.ipynb)                                                       |
| 4    | Exponential                     | [4_Exponential](notebooks/4_Exponential.ipynb)                                               |

---

## Setup

Please create a new environment:

````bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
````
And install libraries:
````bash
pip install --upgrade pip
pip install -r requirements.txt
````

If you are using VSCode for this assignment you need to install [Markdown Math](https://marketplace.visualstudio.com/items?itemName=goessner.mdmath) in order to visualize the math in markdown cells in Jupyter notebooks.
