---
name: ruby-on-rails-best-practices
description: Ruby on Rails conventions. Load before writing or reviewing Rails code, or running rails, rspec, rubocop, rake, or other gem executables.
---

# Ruby on Rails Best Practices

## Commands

- Run project commands through binstubs (`bin/rails`, `bin/rspec`, `bin/rubocop`) or `bundle exec`, never bare gem executables — bare ones can resolve to a stale shim or a version that does not match `Gemfile.lock`.

## Models

### Domain logic

- Do not create service classes (Service Objects). Business logic should primarily reside in models. For logic tied to a database table, use an ActiveRecord model. For logic not directly tied to a table, create a plain Ruby model (a class that does not inherit from `ApplicationRecord`).
- Gather domain logic in models through the Active Model APIs, such as validations and callbacks, rather than in code that calls them.
- Do not add calls to existing service classes either. When the logic you need lives only in one, move it into a model first.

### Transactions

- Never open an explicit `transaction` block. Let the transaction ActiveRecord opens around `save`/`destroy` carry multi-record writes: put dependent writes in callbacks of the record being saved.
- Keep transactions short: a migration's DDL waits for the metadata lock (MDL) held by any open transaction on the table, and every later query on that table queues behind it.

### External resources

- Create or delete a resource at an external service that a record points to inside the transaction, before the write that records it, so that a failed call raises and rolls the write back instead of committing a state that is not true.
- Make the call idempotent: when it succeeds and the commit fails, a retry repeats it, and the repeat must succeed.
- Give the call a short timeout, since it holds the transaction open.

### Notifications

- A call that only reports a committed fact (mail, Web Push, notifications) runs outside the transaction. Sent from inside the transaction, it cannot be taken back when the transaction rolls back.
- A job enqueued with `deliver_later` or `perform_later` from a callback inside the transaction already runs outside it: Active Job holds the enqueue until the transaction commits, so a rolled-back transaction enqueues nothing. This needs `enqueue_after_transaction_commit` enabled on `ActiveJob::Base`, so that it also covers mail delivery jobs, which do not inherit from `ApplicationJob`.
- Jobs pushed through Sidekiq's own API (`Sidekiq::Job.perform_async`) bypass Active Job and are enqueued at once, even inside a transaction: push them from `after_commit`, or enable `Sidekiq.transactional_push!`.

### Validations

- Use Rails' built-in validators (`presence`, `inclusion`, `comparison`, `format`, `length`, `numericality`, ...) whenever they can express the rule, and write a custom `validate` method only when they cannot. Back every integrity rule with a database constraint (NOT NULL, unique index, foreign key), because validations alone race.
- Enforce uniqueness with a unique index alone, never a `uniqueness` validation: a repeated write is made idempotent by rescuing `ActiveRecord::RecordNotUnique`, which the validation preempts with a validation error.

### Locking

- Do not reach for `lock!`/`with_lock` first; prefer a unique index, an insert-only design, or optimistic locking (`lock_version`), and take a row lock only when none of these can serve.
- Like `preload`, a row lock is the caller's concern: take it with `with_lock` in the controller action, job, or task that needs it, never inside a model method. This is the one exception to opening a transaction explicitly; `lock!` outside a transaction releases the lock immediately.

### Callbacks and validations

- Do not write through methods that skip them, such as `update_column`, `update_columns`, `update_all`, `delete`, `delete_all`, `insert_all`, `upsert_all`, `touch_all`, `update_counters` and `increment_counter`. Write through `create!`, `update!`, `save!` and `destroy!`, so that every write runs the validations and callbacks the model keeps its invariants with, and a callback added later reaches every existing write path. If a skipping method seems unavoidable, state why in the PR description. Tests are exempt when they use one to set up a state the application cannot reach, such as a backdated `created_at` or a reference to a record that no longer exists.

## Migrations

- Create every table with `t.timestamps`, including an insert-only table for an immutable data model: leaving out `updated_at` departs from the Rails Way that generators, gems and `touch` assume, and if a row is ever updated through `update!` or `save!` despite the design, `updated_at` records when.

## Controllers

### Strong Parameters

- Read request parameters only through a private `<resource>_params` method that calls `params.expect` (e.g. `params.expect(post: [:title, :body])`), never `require`/`permit` or `params[...]` in the action: `expect` answers a missing or mistyped top-level key with 400 Bad Request instead of raising a 500.
- Use a boolean parameter of a JSON request body as received, without `ActiveModel::Type::Boolean.new.cast`: `params.expect` keeps JSON types, so it arrives as `true` or `false`, and handling a value outside the API contract, such as the string `"false"`, is not the API's responsibility.

## N+1 Queries

- Avoid N+1 queries with `preload`, not `includes` or `eager_load`. Of the three, `preload` states its intent most plainly, which is to load these associations for the records already selected, and its behavior is the easiest to predict: it always runs one separate query per association. `includes` switches to a JOIN when the relation references the association's table, so its queries depend on the rest of the chain. `eager_load` always joins, so the association's rows can change which rows the main query returns.
- Write the `preload` inline in the controller action, on the relation whose records the action serializes. Do not wrap it in a scope, a model method, or a helper method.

## Logging

- Log structured events: a message plus key-value fields, never values interpolated into a string.
- The message is for people reading the log, not for search: put each value to filter or aggregate on in a field of its own.
- Log an exception at error level with the fields the logging backend expects (for Datadog, `error.kind`, `error.message`, `error.stack` and a `service` attribute), so the backend's standard error tracking groups and alerts on it without custom parsing.

## Rake Tasks

- Keep domain logic in models, as above; the task body itself may then be a plain procedural sequence of model calls, which keeps a one-off maintenance task easy to follow.
- Leave declared task arguments out of `desc`: `rake -T` already lists them.
- Log progress and failures as structured events, as above.
- Set `runtime: task.name` as a default field of every log the task writes, through the logger's context or tags, and leave the task name out of each message.
- Stop on an invalid argument or an unmet precondition with `abort` and a message saying what is wrong, not with `raise`: it is the operator's input to fix, not a bug, and a backtrace only buries the message.
- Never swallow an exception: do not rescue it only to log and exit successfully. Let it propagate so the task exits non-zero.
- Process records fail-fast: do not rescue an exception per record to carry on with the rest. One failing record usually means something is wrong, and continuing turns it into a flood of the same error.
- Do not raise to mark a run as failed once it has finished without an exception. When it finishes but some records need attention, such as a record the code skips because its state is unexpected, log each as a structured event at error level so it is detected, and let the task exit successfully.
- Rescue an exception to log it as a structured error event, with context such as the record being processed, since Rake reports an uncaught one only as plain text on stderr; end that rescue with a bare `raise`. A rescue that handles the error, such as `ActiveRecord::RecordNotUnique` for idempotency, is not covered.
- Leave retries and alerting to what triggered the task (a cron job or a scheduler) and configure them there, since a trigger such as plain cron neither retries nor alerts by default; do not retry inside the task.
- Make a task safe to rerun from the start, since a retry repeats all of it, including side effects that ran before the failure.

## RSpec

- Write each behavior as an example (`it`) of its own, named after that behavior, instead of packing several behaviors into one example: the first failed expectation stops the example and hides the rest, and the example's name cannot say which behavior broke. Several expectations on one behavior, such as the attributes of one created record, still belong in one example.
- Reproduce the condition a `context` names inside that context, with `before` or `let`/`let!`, instead of leaving it to the outer setup or to the examples, so that the context's own block shows the state its examples run in. Use `let!` or `before` for setup the examples do not reference, such as a record a query should find: a lazy `let` that nothing calls never runs, and the examples pass without the condition.
- Spec validations and associations declaratively with shoulda-matchers one-liners (`it { is_expected.to validate_presence_of(:title) }`, `it { is_expected.to belong_to(:user) }`), not by building an invalid record and inspecting its `errors`.
