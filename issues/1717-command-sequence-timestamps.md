# Issue #1717: Understanding CommandSequence timestamps

**Status:** Implementation complete; pull request #1945 is open

**Related pull request:** #1945

**Area:** Django ORM and event processing

## 1. The problem

Command sequences were intended to represent repeated sightings of the same ordered collection of commands. When the same sequence appeared again, the existing row should keep its original commands and first sighting time, while moving last_seen forward to the newer observation.

The existing `_process_commands` function used `get_or_create` with `timezone.now()` in the defaults. The defaults are used only when a row is inserted. When a matching row already existed, Django did not apply those defaults, so repeat sightings did not update `last_seen`. In addition, `timezone.now()` described processing time rather than the time attached to the event.

This mattered because `last_seen` is a record of observed activity. If it stayed fixed, reports and cleanup behavior based on sequence activity could look stale even though new events had arrived. Processing time could also be misleading for queued or replayed events, because it might place a sighting later or earlier than the sensor actually recorded it.

## 2. Understanding the existing system

The relevant event flow started in the Event Collector processing code. Raw events were normalized into Hit objects, and `_process_commands(ip_hits)` extracted command values for CommandSequence records.

The main pieces involved were:

1. `_normalize_raw_event_to_hit()` preserves the raw event timestamp as `@timestamp`.
2. `_process_commands()` receives a list of Hit objects and collects unique commands.
3. `hash_command_sequence()` creates the hash used as the unique sequence key.
4. `CommandSequence.objects.get_or_create()` creates or retrieves the sequence row.
5. CommandSequence stores the command list and its `first_seen` and `last_seen` timestamps.

The sequence hash came from the deduplicated commands, so identical command collections mapped to the same database row. For an existing sequence, the fix needed to update only `last_seen` and leave `commands` and `first_seen` alone.

## 3. My investigation

I started by reading `_process_commands` and the CommandSequence model rather than guessing at the desired ORM behavior. The key detail was that values in `get_or_create` defaults are used for creation but are not written to an existing row.

I then followed the timestamp data through event normalization and checked the Cowrie implementation for established timestamp semantics. Cowrie's sequence handling uses hit or session times instead of simply using the current processing time. That comparison helped separate two questions:

1. Should the sequence timestamp represent event time or processing time?
2. How should repeated sightings update an existing row?

The investigation showed that `@timestamp` should be the primary source for Event Collector hits, with `timezone.now()` as a fallback when a hit has no usable timestamp. It also confirmed that an older replay should not move `last_seen` backward.

My initial mental model was that fixing `get_or_create` alone would be enough. Reading Django behavior and the surrounding event flow showed that timestamp source and monotonic updates were part of the issue too.

## 4. Technical concepts I learned

### Django get_or_create defaults

`get_or_create` has two main roles: find an existing row or insert a new one. Values in `defaults` are used during creation. They are not an update instruction for an existing row.

For example:

```
sequence, created = CommandSequence.objects.get_or_create(
    commands_hash=commands_hash,
    defaults={"last_seen": observed_at},
)
```

When `created` is false, additional code is required to update an existing sequence.

### Event time and processing time

Event time is when the sensor says the activity occurred. Processing time is when GreedyBear handles the event.

For this issue, event time was more useful because `last_seen` describes recorded activity. Processing time can make backlog or replay work look newer than the events themselves.

### Monotonic timestamps

A timestamp that records the latest sighting should not move backward if an older event is processed later. A database filter can enforce this:

```
CommandSequence.objects.filter(
    pk=sequence.pk,
    last_seen__lt=observed_at,
).update(last_seen=observed_at)
```

The filter updates `last_seen` only when the new value is newer.

## 5. My approach

The implementation collected observed times from the relevant Hit objects. If timestamps were available, it used the earliest timestamp for `first_seen` and the latest timestamp for `last_seen`. If timestamps were unavailable, it used the current time as a fallback.

For a new sequence, both fields are set from those calculated values. For an existing sequence, the code updates `last_seen` only when the newly observed timestamp is later than the stored value. This preserves the original `first_seen` and command data.

I considered using `timezone.now()` for every sighting, but that would preserve processing semantics rather than sensor semantics and could distort queued or replayed events. I also considered assigning `last_seen` unconditionally. That would have been simpler, but older events could move the latest sighting backward. The chosen conditional update was a better match for the meaning of `last_seen`.

## 6. Testing and verification

The regression cases were:

1. A new sequence should use the earliest and latest event timestamps among its hits.
2. A repeated sequence should advance `last_seen` from the newer event timestamp.
3. Processing an older repeat should not move `last_seen` backward.
4. The repeat should preserve `first_seen` and commands.

I added focused tests in `test_process_event.py` for timestamp selection and repeat behavior. The pull request also updated the Hit handling in the event stress tests.

The pull request describes this test command:

```
uv run python manage.py test tests.greedybear.test_process_event
```

The pull request's CI checks for the branch passed, including the backend test suite. I would avoid claiming a local test result beyond what is recorded in the available PR information.

## 7. Review feedback and improvements

The available pull request review history did not include a written review or change request. The issue discussion itself was useful: it clarified the event timestamp question and suggested deriving `observed_at` from hits, with `timezone.now()` only as a fallback.

The implementation followed that direction and added explicit tests for:

1. Earliest and latest timestamps for a new sequence.
2. Advancement on repeated sightings.
3. Protection against older timestamps moving `last_seen` backward.

It also uses Hit objects in the tests, which keeps tests aligned with the actual `_process_commands` input rather than relying on plain dictionaries.

## 8. Key takeaways

1. ORM defaults do not update existing rows.
2. `last_seen` should describe observed event time, not just processing time.
3. Timestamp updates should be monotonic when the field means the latest sighting.
4. Tests should cover new, repeated, and out of order events.

## 9. References

1. Original issue #1717
2. Related pull request #1945
3. Cowrie command sequence handling in the GreedyBear codebase
4. Django documentation for get_or_create
