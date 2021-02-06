# What is Pollination DSL

Pollination Python DSL is a Python package to allow you develop Pollination Plugins and Recipes using Python syntax.

# What is Pollination

Pollination is a collaborative platform for environmental building simulation. It leverages the use of re-usable workflows by creating
functions and recipes. These functions and recipes are written in Queenbee workflow language.

# What is Queenbee

Queenbee is a Workflow language to build complex workflows described as inter-related
tasks. For more information see Queenbee [source code](https://github.com/pollination/queenbee)
and [Queenbee documentation](https://pollination.github.io/queenbee/).

# Why a Python DSL?

Queenbee is written in YAML format and has tens of objects that you need to remember to
be able to write a recipe. Even though all the objects have been
[documented](https://pollination.github.io/queenbee/schemas/index.html)
it can still be very hard to develop a Queenbee Recipe in YAML format.

The Python DSL simplifies the syntax and uses a Python Object Oriented Programming (OOP)
features and Python packaging tools to simplify the process of developing Queenbee recipes
for Pollination.

Pollination-dsl also provides functionalities to write Queenbee YAML Recipes which can be
translated to [Luigi](https://github.com/spotify/luigi) pipelines or
[Argo](https://argoproj.github.io/) workflows for execution on a Desktop or execution on
Cloud.


![image](https://user-images.githubusercontent.com/2915573/103444096-5a7b3880-4c33-11eb-98a3-09df1ab6c76e.png)

# Terminologies

Before we get to a step by step tutorial here is a quick overview of the main concepts
in Queenbee: `Function`, `Plugin` and `Recipe`.


## Function

A `Function` is a templated command. Functions are designed to make a command
reusable by adding `inputs` and `outputs` to the `command`. Functions generate files
and folders that can be passed to other functions.

```python
from dataclasses import dataclass
from pollination_dsl.function import Function, command, Inputs, Outputs

@dataclass
class SayHi(Function):
    """A function to say hi."""
    
    name = Inputs.str(
        description='A name to say hi to.',
        default='world'
    )

    @command
    def say_hi(self):
        return 'echo hello {{self.name}} > hello.txt'

    greeting = Outputs.file(
        description='A text file with hello message.',
        path='hello.txt'
    )
```

## Plugin

A `Plugin` is a collection of `Functions` that are packaged together. You can think of
them like software packages (e.g. `numpy`). A package is a collection of several modules
that provide additional functionalities. Similarly a Queenbee Plugin is a collection of
Queenbee Functions that do the same.

For a real world example see [honeybee radiance](https://github.com/pollination/honeybee-radiance)
plugin. It looks like a standard Python package with a number of extra lines in
[setup.py](https://github.com/pollination/honeybee-radiance/blob/master/setup.py)
and [\_\_init__.py](https://github.com/pollination/honeybee-radiance/blob/master/honeybee_radiance/__init__.py).


## Recipe

A `Recipe` is a collection of Directed Acyclic Graphs (`DAG`) and a `DAG` is a collection
of `Task`s. A Queenbee `Task` uses a Queenbee `Function` as a template. You can define
the relationship between the tasks by passing the output of one task to another or
explicitly declare that a task can only be executed after another task.

```python
from dataclasses import dataclass
from pollination_dsl.dag import Inputs, DAG, task, Outputs
from pollination_hello_world import SayHi, SayBye  # SayHi is the Function that we wrote above

@dataclass
class Greeting(DAG):
    
    name = Inputs.str(
        description='A name to say hi to.',
        default='world'
    )

    @task(template=SayHi)
    def say_hi(self, name=name):
        return [
            {'from': SayHi()._outputs.greeting, 'to': '{{self.name}}_greeting.txt'}
            ]

    # We only want to say bye after we say hi to someone.
    # That means say_bye needs say_hi and will only be executed after say_hi
    # is finished.
    @task(template=SayBye, needs=[say_hi])
    def say_bye(self, name=name):
        ...

    greeting = Outputs.str(
        description='A text file with hello message.',
        path='{{self.name}}_greeting.txt'
    )
    ...

```

See [daylight-factor](https://github.com/pollination/daylight-factor) recipe for a real world sample file with two `DAG`s and nested for `loops`.

