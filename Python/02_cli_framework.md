# 🐍 Project 2: CLI Framework

## Overview
Build a extensible command-line interface framework with rich terminal UI, plugin system, and configuration management - similar to Click or Typer but from scratch.

## Learning Objectives
- Master decorators and descriptor protocols
- Implement plugin architecture
- Build rich terminal UIs with colors and formatting
- Handle argument parsing and validation
- Design extensible APIs

## Requirements

### Functional Requirements
1. Decorator-based command registration
2. Automatic help generation
3. Argument and option parsing with type conversion
4. Subcommand support (nested commands)
5. Plugin system for extending functionality
6. Rich terminal output (colors, tables, progress bars)
7. Configuration file support (YAML/TOML)
8. Shell completion generation

### Technical Requirements
- No external CLI libraries (build from scratch)
- Use `rich` for terminal UI only
- Type hints throughout
- Comprehensive error messages
- Plugin discovery via entry points

## Project Structure

```
cli_framework/
├── __init__.py
├── core/
│   ├── __init__.py
│   ├── app.py            # Main application class
│   ├── command.py        # Command decorator and class
│   ├── argument.py       # Argument/Option definitions
│   ├── parser.py         # Argument parsing
│   └── context.py        # Execution context
├── ui/
│   ├── __init__.py
│   ├── console.py        # Rich console wrapper
│   ├── prompts.py        # Interactive prompts
│   └── progress.py       # Progress indicators
├── plugins/
│   ├── __init__.py
│   └── loader.py         # Plugin discovery
├── config/
│   ├── __init__.py
│   └── loader.py         # Config file loading
├── exceptions.py
├── examples/
│   └── demo_app.py
└── tests/
```

## Implementation Guide

### Step 1: Core Abstractions (45 min)

Create `core/argument.py`:

```python
from dataclasses import dataclass, field
from typing import Any, Callable, Optional, Type, List, Union
from enum import Enum

class ArgumentKind(Enum):
    POSITIONAL = "positional"
    OPTION = "option"
    FLAG = "flag"

@dataclass
class Argument:
    name: str
    kind: ArgumentKind = ArgumentKind.POSITIONAL
    type: Type = str
    default: Any = None
    required: bool = True
    help: str = ""
    short: Optional[str] = None  # Short option (-v)
    choices: Optional[List[Any]] = None
    multiple: bool = False
    envvar: Optional[str] = None
    
    def __post_init__(self):
        if self.kind == ArgumentKind.FLAG:
            self.type = bool
            self.default = False
            self.required = False
    
    @property
    def option_names(self) -> List[str]:
        """Get all option names (--name, -n)."""
        names = [f"--{self.name.replace('_', '-')}"]
        if self.short:
            names.append(f"-{self.short}")
        return names
    
    def convert(self, value: str) -> Any:
        """Convert string value to target type."""
        if self.type == bool:
            return value.lower() in ('true', '1', 'yes', 'on')
        if self.type == int:
            return int(value)
        if self.type == float:
            return float(value)
        if self.choices and value not in self.choices:
            raise ValueError(f"Invalid choice: {value}. Choose from {self.choices}")
        return self.type(value)


def argument(
    name: Optional[str] = None,
    type: Type = str,
    default: Any = None,
    help: str = "",
    **kwargs
) -> Argument:
    """Create a positional argument."""
    return Argument(
        name=name or "",
        kind=ArgumentKind.POSITIONAL,
        type=type,
        default=default,
        required=default is None,
        help=help,
        **kwargs
    )

def option(
    name: Optional[str] = None,
    short: Optional[str] = None,
    type: Type = str,
    default: Any = None,
    help: str = "",
    **kwargs
) -> Argument:
    """Create an optional argument."""
    return Argument(
        name=name or "",
        kind=ArgumentKind.OPTION,
        short=short,
        type=type,
        default=default,
        required=False,
        help=help,
        **kwargs
    )

def flag(
    name: Optional[str] = None,
    short: Optional[str] = None,
    help: str = "",
) -> Argument:
    """Create a boolean flag."""
    return Argument(
        name=name or "",
        kind=ArgumentKind.FLAG,
        short=short,
        help=help,
    )
```

### Step 2: Command Decorator (45 min)

Create `core/command.py`:

```python
from dataclasses import dataclass, field
from typing import Callable, Dict, List, Optional, Any
import inspect
from functools import wraps
from .argument import Argument, ArgumentKind, argument, option

@dataclass
class Command:
    name: str
    callback: Callable
    help: str = ""
    arguments: List[Argument] = field(default_factory=list)
    subcommands: Dict[str, 'Command'] = field(default_factory=dict)
    parent: Optional['Command'] = None
    
    def __post_init__(self):
        # Extract arguments from function signature
        if not self.arguments:
            self.arguments = self._extract_arguments()
    
    def _extract_arguments(self) -> List[Argument]:
        """Extract arguments from function signature and annotations."""
        args = []
        sig = inspect.signature(self.callback)
        hints = getattr(self.callback, '__annotations__', {})
        
        for param_name, param in sig.parameters.items():
            if param_name in ('self', 'ctx'):
                continue
            
            # Check if there's an Argument annotation
            annotation = hints.get(param_name)
            if isinstance(annotation, Argument):
                arg = annotation
                arg.name = arg.name or param_name
            else:
                # Create argument from parameter
                arg_type = annotation if annotation and annotation != inspect.Parameter.empty else str
                has_default = param.default != inspect.Parameter.empty
                
                if has_default:
                    arg = Argument(
                        name=param_name,
                        kind=ArgumentKind.OPTION,
                        type=arg_type if not isinstance(arg_type, type(None)) else str,
                        default=param.default,
                        required=False,
                    )
                else:
                    arg = Argument(
                        name=param_name,
                        kind=ArgumentKind.POSITIONAL,
                        type=arg_type,
                    )
            
            args.append(arg)
        
        return args
    
    def add_command(self, cmd: 'Command') -> None:
        """Add a subcommand."""
        cmd.parent = self
        self.subcommands[cmd.name] = cmd
    
    def get_usage(self) -> str:
        """Generate usage string."""
        parts = [self.name]
        
        for arg in self.arguments:
            if arg.kind == ArgumentKind.POSITIONAL:
                if arg.required:
                    parts.append(f"<{arg.name}>")
                else:
                    parts.append(f"[{arg.name}]")
            elif arg.kind == ArgumentKind.OPTION:
                parts.append(f"[--{arg.name}]")
            elif arg.kind == ArgumentKind.FLAG:
                parts.append(f"[--{arg.name}]")
        
        if self.subcommands:
            parts.append("<command>")
        
        return " ".join(parts)
    
    def get_help_text(self) -> str:
        """Generate full help text."""
        lines = [
            f"Usage: {self.get_usage()}",
            "",
        ]
        
        if self.help:
            lines.extend([self.help, ""])
        
        # Arguments section
        positionals = [a for a in self.arguments if a.kind == ArgumentKind.POSITIONAL]
        if positionals:
            lines.append("Arguments:")
            for arg in positionals:
                lines.append(f"  {arg.name:<20} {arg.help}")
            lines.append("")
        
        # Options section
        options = [a for a in self.arguments if a.kind != ArgumentKind.POSITIONAL]
        if options:
            lines.append("Options:")
            for arg in options:
                opt_str = ", ".join(arg.option_names)
                default = f" [default: {arg.default}]" if arg.default is not None else ""
                lines.append(f"  {opt_str:<20} {arg.help}{default}")
            lines.append("")
        
        # Subcommands section
        if self.subcommands:
            lines.append("Commands:")
            for name, cmd in self.subcommands.items():
                lines.append(f"  {name:<20} {cmd.help}")
            lines.append("")
        
        return "\n".join(lines)
    
    async def invoke(self, ctx: 'Context', **kwargs) -> Any:
        """Invoke the command callback."""
        if inspect.iscoroutinefunction(self.callback):
            return await self.callback(**kwargs)
        return self.callback(**kwargs)


def command(
    name: Optional[str] = None,
    help: str = "",
):
    """Decorator to create a command."""
    def decorator(func: Callable) -> Command:
        cmd_name = name or func.__name__.replace('_', '-')
        return Command(
            name=cmd_name,
            callback=func,
            help=help or func.__doc__ or "",
        )
    return decorator
```

### Step 3: Argument Parser (45 min)

Create `core/parser.py`:

```python
from typing import List, Dict, Any, Tuple, Optional
from .command import Command
from .argument import Argument, ArgumentKind

class ParseError(Exception):
    """Raised when argument parsing fails."""
    pass

class Parser:
    """Parse command-line arguments."""
    
    def __init__(self, command: Command):
        self.command = command
        self._build_lookup()
    
    def _build_lookup(self) -> None:
        """Build lookup tables for options."""
        self.option_map: Dict[str, Argument] = {}
        
        for arg in self.command.arguments:
            if arg.kind != ArgumentKind.POSITIONAL:
                for opt_name in arg.option_names:
                    self.option_map[opt_name] = arg
    
    def parse(self, args: List[str]) -> Tuple[Optional[Command], Dict[str, Any]]:
        """
        Parse arguments and return (subcommand, parsed_args).
        Returns (None, args) if no subcommand matched.
        """
        parsed: Dict[str, Any] = {}
        positionals: List[str] = []
        i = 0
        
        # Set defaults
        for arg in self.command.arguments:
            if arg.default is not None:
                parsed[arg.name] = arg.default
            elif arg.kind == ArgumentKind.FLAG:
                parsed[arg.name] = False
        
        while i < len(args):
            token = args[i]
            
            # Check for subcommand
            if token in self.command.subcommands and not token.startswith('-'):
                subcmd = self.command.subcommands[token]
                sub_parser = Parser(subcmd)
                _, sub_args = sub_parser.parse(args[i + 1:])
                return subcmd, sub_args
            
            # Long option (--name or --name=value)
            if token.startswith('--'):
                if '=' in token:
                    opt_name, value = token.split('=', 1)
                else:
                    opt_name = token
                    value = None
                
                if opt_name not in self.option_map:
                    raise ParseError(f"Unknown option: {opt_name}")
                
                arg = self.option_map[opt_name]
                
                if arg.kind == ArgumentKind.FLAG:
                    parsed[arg.name] = True
                else:
                    if value is None:
                        i += 1
                        if i >= len(args):
                            raise ParseError(f"Option {opt_name} requires a value")
                        value = args[i]
                    
                    try:
                        converted = arg.convert(value)
                        if arg.multiple:
                            parsed.setdefault(arg.name, []).append(converted)
                        else:
                            parsed[arg.name] = converted
                    except ValueError as e:
                        raise ParseError(f"Invalid value for {opt_name}: {e}")
            
            # Short option (-n or -n value)
            elif token.startswith('-') and len(token) > 1:
                opt_name = token[:2]
                rest = token[2:]
                
                if opt_name not in self.option_map:
                    raise ParseError(f"Unknown option: {opt_name}")
                
                arg = self.option_map[opt_name]
                
                if arg.kind == ArgumentKind.FLAG:
                    parsed[arg.name] = True
                    # Handle chained flags like -abc
                    if rest:
                        # Re-parse rest as flags
                        for char in rest:
                            flag_name = f"-{char}"
                            if flag_name in self.option_map:
                                flag_arg = self.option_map[flag_name]
                                parsed[flag_arg.name] = True
                else:
                    if rest:
                        value = rest
                    else:
                        i += 1
                        if i >= len(args):
                            raise ParseError(f"Option {opt_name} requires a value")
                        value = args[i]
                    
                    parsed[arg.name] = arg.convert(value)
            
            # Positional argument
            else:
                positionals.append(token)
            
            i += 1
        
        # Assign positional arguments
        pos_args = [a for a in self.command.arguments if a.kind == ArgumentKind.POSITIONAL]
        for j, arg in enumerate(pos_args):
            if j < len(positionals):
                try:
                    parsed[arg.name] = arg.convert(positionals[j])
                except ValueError as e:
                    raise ParseError(f"Invalid value for {arg.name}: {e}")
            elif arg.required:
                raise ParseError(f"Missing required argument: {arg.name}")
        
        return None, parsed
```

### Step 4: Application Class (30 min)

Create `core/app.py`:

```python
import sys
from typing import Optional, List
from .command import Command, command
from .parser import Parser, ParseError
from .context import Context

class App:
    """Main CLI application."""
    
    def __init__(
        self,
        name: str = "app",
        version: str = "1.0.0",
        help: str = "",
    ):
        self.name = name
        self.version = version
        self._root = Command(
            name=name,
            callback=self._default_callback,
            help=help,
        )
    
    def _default_callback(self, **kwargs):
        """Default callback shows help."""
        print(self._root.get_help_text())
    
    def command(self, name: Optional[str] = None, help: str = ""):
        """Decorator to register a command."""
        def decorator(func):
            cmd = Command(
                name=name or func.__name__.replace('_', '-'),
                callback=func,
                help=help or func.__doc__ or "",
            )
            self._root.add_command(cmd)
            return cmd
        return decorator
    
    def group(self, name: Optional[str] = None, help: str = ""):
        """Create a command group (for nested subcommands)."""
        def decorator(func):
            cmd = Command(
                name=name or func.__name__.replace('_', '-'),
                callback=func,
                help=help or func.__doc__ or "",
            )
            self._root.add_command(cmd)
            
            # Return a decorator for adding subcommands
            def subcommand(sub_name: Optional[str] = None, sub_help: str = ""):
                def sub_decorator(sub_func):
                    sub_cmd = Command(
                        name=sub_name or sub_func.__name__.replace('_', '-'),
                        callback=sub_func,
                        help=sub_help or sub_func.__doc__ or "",
                    )
                    cmd.add_command(sub_cmd)
                    return sub_cmd
                return sub_decorator
            
            cmd.command = subcommand
            return cmd
        return decorator
    
    def run(self, args: Optional[List[str]] = None) -> int:
        """Run the CLI application."""
        if args is None:
            args = sys.argv[1:]
        
        # Handle --help
        if '--help' in args or '-h' in args:
            print(self._root.get_help_text())
            return 0
        
        # Handle --version
        if '--version' in args:
            print(f"{self.name} {self.version}")
            return 0
        
        try:
            parser = Parser(self._root)
            subcmd, parsed = parser.parse(args)
            
            target = subcmd or self._root
            ctx = Context(app=self, command=target)
            
            # Invoke command
            import asyncio
            if asyncio.iscoroutinefunction(target.callback):
                asyncio.run(target.invoke(ctx, **parsed))
            else:
                target.callback(**parsed)
            
            return 0
            
        except ParseError as e:
            print(f"Error: {e}", file=sys.stderr)
            return 1
        except KeyboardInterrupt:
            print("\nAborted.", file=sys.stderr)
            return 130
        except Exception as e:
            print(f"Error: {e}", file=sys.stderr)
            return 1
```

### Step 5: Rich UI Components (30 min)

Create `ui/console.py`:

```python
from rich.console import Console
from rich.table import Table
from rich.progress import Progress, SpinnerColumn, TextColumn, BarColumn
from rich.prompt import Prompt, Confirm
from rich.panel import Panel
from typing import List, Dict, Any, Optional

console = Console()

def echo(message: str, style: Optional[str] = None, **kwargs):
    """Print a message to console."""
    console.print(message, style=style, **kwargs)

def error(message: str):
    """Print an error message."""
    console.print(f"[bold red]Error:[/bold red] {message}")

def success(message: str):
    """Print a success message."""
    console.print(f"[bold green]✓[/bold green] {message}")

def warning(message: str):
    """Print a warning message."""
    console.print(f"[bold yellow]Warning:[/bold yellow] {message}")

def table(
    data: List[Dict[str, Any]],
    title: Optional[str] = None,
    columns: Optional[List[str]] = None,
):
    """Display data as a table."""
    if not data:
        return
    
    cols = columns or list(data[0].keys())
    t = Table(title=title)
    
    for col in cols:
        t.add_column(col.replace('_', ' ').title())
    
    for row in data:
        t.add_row(*[str(row.get(c, '')) for c in cols])
    
    console.print(t)

def prompt(
    message: str,
    default: Optional[str] = None,
    password: bool = False,
) -> str:
    """Prompt for input."""
    return Prompt.ask(message, default=default, password=password)

def confirm(message: str, default: bool = False) -> bool:
    """Prompt for confirmation."""
    return Confirm.ask(message, default=default)

def panel(content: str, title: Optional[str] = None):
    """Display content in a panel."""
    console.print(Panel(content, title=title))
```

### Step 6: Example Application (15 min)

Create `examples/demo_app.py`:

```python
import sys
sys.path.insert(0, '..')

from core.app import App
from core.argument import option, flag
from ui.console import echo, success, error, table, confirm

app = App(
    name="demo",
    version="1.0.0",
    help="A demo CLI application",
)

@app.command(help="Greet someone")
def greet(name: str, count: int = 1, shout: bool = False):
    """Say hello to someone."""
    message = f"Hello, {name}!"
    if shout:
        message = message.upper()
    
    for _ in range(count):
        echo(message)

@app.command(help="Show system info")
def info(verbose: bool = False):
    """Display system information."""
    import platform
    
    data = [
        {'property': 'System', 'value': platform.system()},
        {'property': 'Release', 'value': platform.release()},
        {'property': 'Python', 'value': platform.python_version()},
    ]
    
    if verbose:
        data.append({'property': 'Machine', 'value': platform.machine()})
    
    table(data, title="System Info")

# Command group example
@app.group(help="File operations")
def file():
    """Commands for file operations."""
    pass

@file.command(help="List files")
def list(path: str = "."):
    """List files in a directory."""
    import os
    for item in os.listdir(path):
        echo(f"  {item}")

@file.command(help="Show file info")
def show(path: str):
    """Show file contents."""
    with open(path) as f:
        echo(f.read())

if __name__ == '__main__':
    sys.exit(app.run())
```

## Testing

```bash
# Run demo app
python examples/demo_app.py --help
python examples/demo_app.py greet World
python examples/demo_app.py greet World --count 3 --shout
python examples/demo_app.py info --verbose
python examples/demo_app.py file list /tmp
```

## Extensions

1. **Shell completion** - Generate bash/zsh/fish completions
2. **Plugin system** - Load commands from installed packages
3. **Config files** - Load defaults from YAML/TOML
4. **Command aliases** - Support multiple names for commands
5. **Middleware** - Pre/post hooks for commands

## Key Concepts Demonstrated

- Decorators for API design
- Introspection with `inspect` module
- Recursive descent parsing
- Plugin architectures
- Rich terminal formatting
