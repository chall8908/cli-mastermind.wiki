By default, planfiles use a very simple DSL that will feel familiar to anyone
that's ever used Rake.  The biggest difference between Rake (and similar tools)
and Mastermind is that Mastermind has no support for dependent tasks or parallel
tasks.  If your workflow requires either of those things, Mastermind is probably
not the tool you want to use.  Or, rather, not the _only_ tool you want to use.

Example:

```ruby
plot :calculator do

  description 'Add numbers together'
  plan :add do |args|
    puts args.map(&:to_i).reduce(&:+)
  end

  description 'Multiply numbers together'
  plan :mutliply do |args|
    puts args.map(&:to_i).reduce(&:*)
  end

  description 'Perform an arbitrary calculation'
  plan :calculate, Calculator::Calculate
end
```

#### Planfile DSL

##### `plot name &block`

Creates a Plan that contains children with the given `name`.  This is similar
to the `namespace` command in a Rakefile.  The Plans created inside the block
are added as children of this Plan.

##### `description text`

Provides a description for the next Plan created.  Plans created with `plot`
can also have descriptions.

##### `plan name, [class] [&block]`

Creates a Plan with the given name.

If passed a class, that class must implement the [Plan interface](https://github.com/chall8908/cli-mastermind/blob/master/lib/cli/mastermind/plan.rb).  The easiest way to do this is to subclass `CLI::Mastermind::Plan`, but this isn't required.

If passed a block, that block is used to create an instance of `CLI::Masterplan::Plan` with the block as its action.

In either case, when called, any plan arguments are passed to the action as an array with _no_ processing done.  You can process these arguments however you like from there.