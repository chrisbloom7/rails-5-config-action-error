Demonstrates that a controller action named `config` will result in a `SystemStackError` error in a Rails 5.2 app, as reported in https://github.com/rails/rails/issues/41323.

Run `bin/rails test`

## The problem

`ActionController::Base` includes `ActiveSupport::Configurable`, which defines a public `config` method that Rails calls internally (for example, `logger` is a configurable attribute that reads it). If a controller defines an action named `config`, that action overrides the inherited method. Rendering from the action eventually calls `logger`, which calls `config`, which is now the action again, which renders, and so on until Ruby raises `SystemStackError: stack level too deep`. Every other action on the same controller is affected too, because they also call `render` and therefore also call `config`; you do not have to request the `config` route to trigger it.

## Versions

From `Gemfile` and `Gemfile.lock`:

- Ruby 2.6.6 (`.ruby-version`)
- Rails 5.2.4.4 (`actionpack` 5.2.4.4)
- Bundler 2.1.4

## Steps to reproduce

The app has one controller with two actions (`app/controllers/config_controller.rb`), routed in `config/routes.rb`:

```ruby
class ConfigController < ApplicationController
  def notconfig
    render text: :notconfig
  end

  def config
    render text: :config
  end
end
```

```ruby
get "/config", controller: "config", action: :config
get "/notconfig", controller: "config", action: :notconfig
```

`test/controllers/config_controller_test.rb` requests each route and asserts a `200` status.

1. Check out this repo and install the gems with Ruby 2.6.6 (see "Installing the gems today" below).
2. Run `bin/rails test`.

## Expected vs. actual behavior

Expected (as stated in the upstream issue): both routes work as intended, or Rails raises a clear error about overriding `config` with an action.

Actual: both tests error. This is the output (the repeated `config` frames are trimmed):

```
Run options: --seed 6080

# Running:

E

Error:
ConfigControllerTest#test_config:
SystemStackError: stack level too deep
    test/controllers/config_controller_test.rb:10:in `test_config'

bin/rails test test/controllers/config_controller_test.rb:9

E

Error:
ConfigControllerTest#test_notconfig:
SystemStackError: stack level too deep
    test/controllers/config_controller_test.rb:5:in `test_notconfig'

bin/rails test test/controllers/config_controller_test.rb:4

Finished in 0.080637s, 24.8024 runs/s, 0.0000 assertions/s.
2 runs, 0 assertions, 0 failures, 2 errors, 0 skips
```

Each error's backtrace is the same line over and over: `app/controllers/config_controller.rb:7:in 'config'`.

### Caveat: `render text:` alone also fails on Rails 5.2

`render text:` was removed in Rails 5.1, so with the action renamed (for example `configure`) both tests still error, with `ActionView::MissingTemplate` instead of `SystemStackError`. The `SystemStackError` is the failure this repo is meant to show, but a passing "control" run would need `render plain:`.

## Installing the gems today

The committed `Gemfile.lock` no longer installs as is, and I did not change it in this README-only change:

- `mimemagic (0.3.5)` was yanked from RubyGems. `bundle install` stops with a message saying so. `bundle update mimemagic --conservative` moves it to 0.3.10 (plus `mini_portile2` and a platform-independent `nokogiri 1.11.1` in place of the locked `x86_64-darwin` one).
- `nokogiri` is locked only for `x86_64-darwin`, so other platforms need the update above.
- The app needs a JavaScript runtime for `uglifier`/`execjs`; without one, `bin/rails test` fails to boot with `ExecJS::RuntimeUnavailable`. Install Node.js.

The output above was produced in a `ruby:2.6.6` Docker container on Linux (aarch64) with Node.js 14 added, Bundler 2.1.4, and the `bundle update mimemagic --conservative` change applied.

## Upstream

- Issue: https://github.com/rails/rails/issues/41323 (closed). The Rails team concluded there is no way to fix this specific case in the framework, since a method overridden on purpose looks the same as one overridden by mistake, and agreed to document it instead.
- Documentation follow-up: https://github.com/rails/rails/pull/42483 added a note to the Rails guides about action names versus `ActionController` reserved methods.
- A broader survey of which method names are affected: https://github.com/chrisbloom7/rails-6-action-controller-reserved-methods
