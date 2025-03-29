# CLI Usage

To launch the CLI, enter the command:

```bash
python -m application.presentation.cli <command_name>
```

By default, the CLI does not contain commands.
You must create them yourself to use it.

## Creating a New Command

Create a class and inherit it from the `application.presentation.cli.command.Command` base class.
Override the `handle()` method and add the logic to be executed when the command is called.

```python
from typing import Any
from application.presentation.cli.command import Command

class HelloWorld(Command):
    def handle(self, **kwargs: Any) -> None:
        print("Hello world!")
```

This command will print "Hello world!" to the console when called.
Use the lowercase class name (without the "Command" suffix) to invoke it:

```bash
python -m application.presentation.cli helloworld
# Output: Hello world!
```

### Setting Command Name and Description

Override the following class properties to customize the command name and metadata:

| Property    | Description                                                                 | Default Value                                 |
| ----------- | --------------------------------------------------------------------------- | --------------------------------------------- |
| name        | The name used to invoke the command in the console                          | Lowercase class name without "Command" suffix |
| description | Short help text shown in `<command_name> --help`                            | Value of `Class.__doc__`                      |
| help        | Detailed help text shown in `python -m application.presentation.cli --help` | Empty string                                  |

### Adding Command Arguments

Override the `add_arguments()` method to define command-line arguments.
Use the `parser.add_argument()` method.
Refer to the [official argparse documentation](https://docs.python.org/3/library/argparse.html#the-add-argument-method) for details.

Arguments are passed to the `handle()` method as keyword arguments. Example:

```python
from typing import Any
from argparse import ArgumentParser
from application.presentation.cli.command import Command

class Echo(Command):
    name = "echo"
    description = "Repeat user input"

    def add_arguments(self, parser: ArgumentParser) -> None:
        parser.add_argument("input", nargs="+", help="Text to repeat")

    def handle(self, *, input: list[str], **kwargs: Any) -> None:
        print(" ".join(input))
```

Invocation example:

```bash
python -m application.presentation.cli echo uno dos tres
# Output: uno dos tres
```

### Type Annotations in `handle()`

Specify argument types in the `handle()` method signature after the `*` separator.
This improves type checking with tools like `mypy`:

```python
def handle(self, *, input: list[str], **kwargs: Any) -> None:
    print(" ".join(input))
```

This approach replaces manual extraction from `kwargs`:

```python
def handle(self, **kwargs: Any) -> None:
    print(" ".join(kwargs["input"]))  # Less type-safe
```

## Command Registration

Register commands in the `cli.cfg` file by adding their fully qualified paths to the `commands` list:

```json
{
  "commands": [
    "third_party.commands.hello.HelloWorld",
    "third_party.commands.debug.Echo"
  ]
}
```

## Logging Configuration

To configure logging, edit the `logging` object in `cli.cfg`. The configuration follows Python's `dictConfig` format.
See [official documentation](https://docs.python.org/3/library/logging.config.html#logging.config.dictConfig) for details.

### Example Configuration

```json
{
  "logging": {
    "version": 1,
    "formatters": {
      "detail": {
        "format": "{asctime} {module:<12} {levelname:>8} {message}",
        "style": "{"
      },
      "simple": {
        "format": "%(message)s"
      }
    },
    "handlers": {
      "console": {
        "class": "logging.StreamHandler",
        "level": "INFO",
        "formatter": "simple",
        "stream": "ext://sys.stdout"
      },
      "file": {
        "class": "logging.FileHandler",
        "level": "DEBUG",
        "formatter": "detail",
        "filename": "./logs/app.log"
      }
    },
    "loggers": {
      "": {
        "level": "WARNING",
        "handlers": ["console"]
      },
      "application": {
        "level": "DEBUG",
        "handlers": ["file"],
        "propagate": false
      }
    }
  }
}
```

Result:

- Root logger: WARNING+ logs to console (simple format).
- `application` logger: DEBUG+ logs to `app.log` (detailed format).

Sample log output:

```log
2025-03-17 13:15:57,191 logs            DEBUG This is a debug message
2025-03-17 13:15:57,191 logs             INFO This is an info message
2025-03-17 13:15:57,191 logs          WARNING This is a warning message
```


