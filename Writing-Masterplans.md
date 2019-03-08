`.masterplan` files use a minimal DSL to configure Mastermind and load planfiles.
Some of these commands have sensible defaults designed to keep configuration to
a minimum.

This is the masterplan for Mastermind itself.  Fully annotated for all the available commands.

```ruby
## Specifying the project root ##
#
# Use this command to specify the root of your project.
# You must pass a directory into this method
#
# project_root File.expand_path(__FILE__)

# Alternatively, if this masterplan is in the root of your project, this bit of
# syntactic sugar can be used instead.  It's equivalent to the example given
# above.

at_project_root

## Loading Plan files ##
#
# Specifies that plan files exist in the given directory.
# The given directory must exist and be a directory.  Directories passed in are
# expanded to absolute paths, so relative paths from this file may be given here.
#
# plan_files 'plans'

# Alternatively, if the plans directory you're planning to load is in this directory
# (e.g. it's at ./plans/), you can use this bit of syntactic sugar.  It's equivalent
# to the example given above.

has_plan_files

# Specify that a plan file exists in the given location.
# Multiple paths can be given to specify multiple independent plan files.
# Any paths given should be absolute or relative from this file.
#
# plan_file 'path/to/file.plan'

## Configuration for plans. ##
#
# Add a configuration attribute to the main configuration object.
# Cannot be used to override default methods (i.e. those defined by Ruby).
# Attempting to do so will likely result in an error being raised or unexpected
# behavior.
#
# Aliased as `set` if you prefer a shorter method name.
#
# The following are functionally equivalent:
#
#     configure :some_attribute, 'some value'
#     configure some_attribute: 'some value'
#
# If a proc is given, it will be lazily loaded.  The first time the attribute is
# requested, the given proc will be eval'd in the context of the configuration
# object (thus, can access all methods defined on it).
#
# The following are functionally equivalent:
#
#     configure(:some_attribute) { 'some value' }
#     configure :some_attribute, proc { 'some value' }
#     configure some_attribute: proc { 'some value' }

# This particular configuration option is used by the gem plans.  It contains the
# gemspec.  See plans/gem.plan to see how it is used.

configure(:gemspec) { Gem::Specification.load('cli-mastermind.gemspec') }

## Loading other Masterplans ##
#
# Immediately load the given masterplan.
# Does nothing if the given file does not exist.
#
# see_also 'path/to/other/masterplan'

## Defining aliases ##
#
# Aliases are expanded recursively (i.e. can reference each other).  You should be
# careful not to define circular aliases or alias over the name of an actual plan.
#
# For example, the following alias would expand forever and crash:
#
#     define_alias 'foo', 'foo bar'
#
# Aliases can be used to provide arguments to a command.  Arguments are _not_
# expanded!  So, the following is perfectly safe:
#
#     define_alias 'foo', 'bar -- foo'

## Silencing Confirmations ##
#
# By default, Mastermind asks if you're user before executing a plan.  This
# option can be given to disable that behavior.  It is functionally equivalent
# to passing the -A flag on the command line.
#
# skip_confirmation
```

#### Masterplan DSL

##### `project_root [directory]`

Specifies the root of your project.  Must be specified to prevent Mastermind
from scanning more of your file system than it needs to.  The easiest way to
do this is to just specify `at_project_root` in a `.masterplan` file in the 
actual root of your project.

----

##### `at_project_root`

Syntactic sugar for specifying that the current `.masterplan` is in the root of your repository.

It's equivalent to `project_root __dir__`.

----

##### `plan_files [directory]`

Specifies that plan files exist in the given directory.  Mastermind will search
this directory for any files that end in a supported extension and mark them
for loading.  By default, Mastermind only supports files with a `.plan` extension.

----

##### `has_plan_files`

Syntactic sugar for specifying that plans can be found in a `plans/` directory in this directory.

It's equivalent to `plan_files File.join(__dir__, 'plans')`.

----

##### `plan_file filename[, filename[, ...]]`

Instructs Mastermind to load the planfiles located at the given filenames.

----

##### `configure attribute [value] [&block]`

Alias: `set`

This command has two forms that are otherwise identical:

* `configure attribute, value # attribute and value as separate arguments`
* `configure attribute: value # attribute and value as key: value of a hash`

Used to set arbitrary configuration options.  When a configuration option is
set in multiple `.masterplan` files, the "closest" one to your invocation wins.
In other words, since Mastermind reads `.masterplan` files starting in your
current directory and working it's way "up" the hierarchy, the first `.masterplan`
that specifies a configuration option "wins".

When provided a block, the value is computed the first time the option is called
for.  The block runs in the context of the `Configuration` object built up by
all the loaded `.masterplan` files, so it has access to all previously set
configuration options.

The block is only executed once.  After that, the value is cached so that it
doesn't need to be recomputed.

If both a block and a value are given, the block is ignored and only the value
is stored.

----

##### `define_alias alias_name, alias_command`

Defines an alias for a particular command.  `alias_command` can be either an array of plan names or a space separated string of command names.  Plan arguments can be included in an alias by placing a `--` between the last plan name and the first plan argument (as in the example above).

For more information, see [[Alias Expansion|Alias-Expansion]].

----

##### `see_also filename`

Instructs Mastermind to also load the configuration specified in `filename`.
This file does _not_ have to be named `.masterplan` but _does_ have to conform
to the syntax outlined here.

----

##### `skip_confirmation`

Instructs Mastermind not to ask before executing plans.  This setting is identical to passing the -A (--no-ask) flag suppresses confirmation regardless of command line flags.  This is intended to be used by users and should not be used in project Masterplans.
