# UV rundown
UV is created by Astral, the same organization that is also behind Ruff, a very powerful python linter.
UV is a package manager and an environment manager in one.  

## Why use UV?
It is a one-stop-shop for you python projects. Sharing your project with others is simple, you can simple share
the codebase, and have them run the main scripts, and UV will take care of all environment management en the packages
for you. 

It is also incredibly fast. Because UV is written in Rust it is much much faster than pip, while having all the functionality
of pip (and then some).

## Some useful commands

Initialize uv in an existing project
`uv init`

### Adding packages
Add a package to your environment
`uv add numpy`

Or, you can add a package directly with pip through uv
`uv pip install numpy`

When you do this, the pyproject.toml file automatically gets updated. No more pip freeze needed :)
Of course, you can also add a package directly in the pyproject.toml file. You can also specify the 
source of a package.

For example, you want to add transformers as a dependency but want to use their github repo as the source.
You can simple add transformers to the dependencies like this: 
`uv add transformers`

Then, you can specify the exact source for the transformers dependency like this:
```
[tool.uv.sources]
transformers = { git = "https://github.com/huggingface/transformers" }
```

There are many more things you can do with this, such as different sources for different operating systems,
or using particular wheels. I have implemented those in this repo, but are also documented online. 

### Removing packages
You can simply do:
`uv remove numpy`

Alternatively, you can also remove the dependencies from the pyproject.toml and run a `uv sync`

### Running a script
UV let's you run scripts directly. If you have an up-to-date pyproject.toml file, you can simple run a script 
like this, and it should start building your coding environment for you. No more need for python -m venv venv, pip install -r requirements.
`uv run main.py`

If you added dependencies to the pyproject.toml directly, you can run this to sync between the file and the environment:
`uv sync`

### Using tools
You can install a tool like this:
`uv tool install ruff`

This way, the tool is installed on your computer, so it is available globally, also through cmd/terminal. 
This is an efficient way of handling tool dependencies, because a tool only has to be installed the one time 
for all your python projects. 

You can also run tools with UV without needing to install them. 
You can do so with the following command.
`uv tool run ruff check`
or
`uvx ruff check`

# Ruff rundown
Ruff is a python linter that is - again - way faster than it's competition because it is written in Rust.
I have less experience with Ruff, but I'll try to add some functionality here for your convenience.

## Installing Ruff
Ruff can be installed with pip, but the preferred way is of course with uv:
`uv tool install ruff@latest`

Of course this version is also available:
`pip install ruff`

## Using Ruff
You can use Ruff to check all files in the current directory like this. 
`uvx ruff check`

Ruff will then point out all mistakes based on the current ruleset that you are using. Initially, Ruff 
will be pretty lenient, and will only implement a few rules. But there are over 800 rules that you can implement
on a project-by-project basis. This is a great way to enforce coding standards in teams. A list of all rules
can be found here: https://docs.astral.sh/ruff/rules/

What is nice, is that Ruff lays out all errors along with a description and the Error code, so if you are 
not sure where the error is coming from you can always take a look in their documentation. 

Once you have looked at your mistakes, and are sure that you want them changed you can let Ruff handle (a part of)
that for you by running: 
`uvx ruff check --fix`

Some mistakes are not fixed by Ruff in this way, so run aonther uvx ruff check to see which errors are remaining.
For example, in this project we have set up the max line-length rule, which is something that Ruff won't handle
for you. However you can let Ruff format your code as well, and this will fix that error for you:
`uvx ruff format`

You can add any of the 800+ rules to your project by adding them with this code block:
```
[tool.ruff.lint]
# Add the `line-too-long` rule to the enforced rule set.
extend-select = ["E501"]
```


