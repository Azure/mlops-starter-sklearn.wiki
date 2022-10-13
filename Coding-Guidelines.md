本コーディングガイドラインは MLOps のプロジェクトを進める上でベース
# ML Lifecycle の中でのコーディングガイドラインを適用すべきところを示す。

# Coding Guidelines

Here are some coding guidelines that we have adopted in this repo.

* [Test Driven Development](#test-driven-development)
* [Do not Repeat Yourself](#do-not-repeat-yourself)
* [Single Responsibility](#single-responsibility)
* [Python and Docstrings Style](#python-and-docstrings-style)
* [The Zen of Python](#the-zen-of-python)
* [Evidence-Based Software Design](#evidence-based-software-design)
* [You are not going to need it](#you-are-not-going-to-need-it)
* [Minimum Viable Product](#minimum-viable-product)
* [Publish Often Publish Early](#publish-often-publish-early)
* [If our code is going to fail, let it fails fast](#if-our-code-is-going-to-fail-let-it-fails-fast)

## Test Driven Development

### TODO
- コード例を示す
- examples の link を修復
- 具体的な流れを示す (commit したことをトリガーにして pipeline が動く etc)

We use [Test Driven Development (TDD)](https://en.wikipedia.org/wiki/Test-driven_development) in our development. All contributions to the repository should have unit tests, we use [pytest](https://docs.pytest.org/en/latest/) for Python files and [papermill](https://github.com/nteract/papermill) for notebooks. 

Apart from unit tests, we also have nightly builds with smoke and integration tests. For more information about the differences, see a [quick introduction to unit, smoke and integration tests](https://miguelgfierro.com/blog/2018/a-beginners-guide-to-python-testing/).

You can find a guide on how to manually execute all the tests in the [tests folder](https://github.com/microsoft/recommenders/blob/master/tests/README.md).

<details>
<summary><em>Click here to see some examples</em></summary>

* Basic asserts with [fixtures comparing structures like list, dictionaries, numpy arrays and pandas dataframes](https://github.com/miguelgfierro/codebase/blob/master/python/test/pytest_fixtures.py).
* Basic use of [common fixtures defined in a conftest file](https://github.com/miguelgfierro/codebase/blob/master/python/test/pytest_fixtures_in_common_file.py).
* Python unit tests for our [evaluation metrics](https://github.com/Microsoft/Recommenders/blob/master/tests/unit/test_python_evaluation.py).
* Notebook unit tests for our [PySpark notebooks](https://github.com/Microsoft/Recommenders/blob/master/tests/unit/test_notebooks_pyspark.py).

</details>

## Do not Repeat Yourself

[Do not Repeat Yourself (DNRY)](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) by refactoring common code.

<details>
<summary><em>Click here to see some examples</em></summary>

* See how we are using [DNRY when testing our notebooks](tests/notebooks_common.py). 

</details>

## Single Responsibility

[Single responsibility](https://en.wikipedia.org/wiki/Single_responsibility_principle) is one of the [SOLID](https://en.wikipedia.org/wiki/SOLID) principles, it states that each module or function should have responsibility over a single part of the functionality. 

<details>
<summary><em>Click here to see some examples</em></summary>

Without single responsibility:
```
def train_and_test(train_set, test_set):
    # code for training on train set
    # code for testing on test_set
```
With single responsibility:
```
def train(train_set):
    # code for training on train set

def test(test_set):
    # code for testing on test_set  
```

</details>


## Python and Docstrings Style
Python と Docstings のコードスタイルについて

### TODO
- 具体例をドキュメントに直接書く

We use the automatic style formatter [Black](https://github.com/ambv/black). See the installation guide for [VSCode](https://github.com/ambv/black#visual-studio-code) and [PyCharm](https://github.com/ambv/black#pycharm). Black supersets
the well-known style guide [PEP 8](https://www.python.org/dev/peps/pep-0008/), defined by Guido van Rossum and collaborators. PEP 8 defines everything from naming conventions, indentation guidelines, block vs inline comments, how to use trailing commas and so on.

We use [Google style](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) for formatting the docstrings.
See also the [reStructuredText documentation](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html) for the syntax of docstrings.

<details>
<summary><em>Click here to see some examples</em></summary>

* [Black formatting on Python files](https://github.com/ambv/black#the-black-code-style). 
* [Black formatting on Notebooks](https://github.com/csurfer/blackcellmagic).
* [Docstring with Google style](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html).

</details>     

## The Zen of Python
We follow the [Zen of Python](https://www.python.org/dev/peps/pep-0020/) when developing general Python code, for PySpark code, please see the note (1) at the end of this section.

```
Beautiful is better than ugly.
Explicit is better than implicit. 
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those! 
```

<details>
<summary><em>Click here to see some examples</em></summary>

Implementation of [explicit is better than implicit](https://miguelgfierro.com/blog/2018/python-pro-tips-understanding-explicit-is-better-than-implicit/) with a read function:
```
#Implicit
def read(filename):
    # code for reading a csv or json
    # depending on the file extension

#Explicit
def read_csv(filename):
    # code for reading a csv

def read_json(filename):
    # code for reading a json

```

</details>


*(1) Note regarding PySpark development*:
[PySpark](http://spark.apache.org/docs/latest/api/python/index.html) software design is highly influenced by Java. Therefore, in order to follow the industry standards and adapt our code to our users preferences, when developing in PySpark, we don't strictly follow the Zen of Python.

## Evidence-Based Software Design
When using [Evidence-Based Design (EBD)](https://en.wikipedia.org/wiki/Evidence-based_design), software is developed based on customer inputs, standard libraries in the industry or credible research. For a detailed explanation, see this [post about EBD](https://miguelgfierro.com/blog/2018/evidence-based-software-design/). 

<details>
<summary><em>Click here to see some examples</em></summary>

When designing the interfaces of the evaluation metrics in Python, we took the decision of using functions instead of classes, following standards in the industry like [scikit-learn](https://scikit-learn.org/stable/modules/classes.html#sklearn-metrics-metrics) and [tensorflow](https://www.tensorflow.org/api_docs/python/tf/metrics). See our implementation of [Python metrics](reco_utils/evaluation/python_evaluation.py).

</details>


## You are not going to need it

[You aren’t going to need it (YAGNI)](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) principle states that we should only implement functionalities when we need them and not when we foresee we might need them.

<details>
<summary><em>Click here to see some examples</em></summary>

* Question: should we start developing now computer vision capabilities for the Recommenders project?
* Answer: No, we will wait until we see a demand of these capabilities.

</details>

## Minimum Viable Product

We work through Minimum Viable Products (MVP), which are our milestones. An MVP is that version of a new product which allows a team to collect the maximum amount of validated learning about customers with the least effort. More information about MVPs can be found in the [Lean Startup methodology](http://theleanstartup.com/principles).

<details>
<summary><em>Click here to see some examples</em></summary>

* [Initial MVP of our repo](https://github.com/Microsoft/Recommenders/milestone/1) with basic functionality.
* [Second MVP to give early access](https://github.com/Microsoft/Recommenders/milestone/3) to selected users and customers.

</details>

## Publish Often Publish Early
Even before we have an MVP, get the code base working and doing something, even if it is something trivial that everyone can "run" easily. 

<details>
<summary><em>Click here to see some examples</em></summary>

We make sure that in between MVPs all the code that goes to the branches staging or master passes the tests.

</details>

## If it is going to fail, let it fail fast
Make sure that our code has sanity checks for all input parameters checking the validity of data to match the functional bounds to ensure that if the code is going to fail, then it fails as soon as possible.

<details>
<summary><em>Click here to see some examples</em></summary>

Function with no checkers:
```
def division(a, b, c):
    d = some_function(a, b)
    e = some_other_function(a, d)
    return e/c # this will fail and raise a ZeroDivisionError if c=0
```
Function with checkers:
```
def division(a, b, c):
    if c == 0: # this will raise an exception if c=0 early so we don't need to compute the subsequent functions
        raise ValueError("c can't be 0")
    d = some_function(a, b)
    e = some_other_function(a, d)
    return e/c
```


</details>
