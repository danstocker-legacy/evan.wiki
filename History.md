0.4.1
-----

Adds `Evented.spawnEvent()`, which automatically sets `payload` and `originalEvent` on the spawned event to the values stored in `nextPayload` and `nextOriginalEvent` properties of the evented instance.

0.4.0
-----

Breaking changes:

- Removes resetting of events after bubbling. This way original events and payload will be accessible on events on original events that have been already processed. It is important though to release event references in application code, so that all related (original) events and payloads could be garbage collected.

Other changes:

- Adds `nextOriginalEvent` and `nextPayload` properties to `Evented`, as well as setters and clear methods for them. These properties, when set, will be used when triggering events on the evented class or instance.

0.3.0
-----

Breaking changes:

- Swaps `Event` constructor arguments. Was `Event.create(eventSpace, eventName)`, now `Event.create(eventName, eventSpace)`. This way surrogates to subclasses tied to specific event spaces can be maintained more efficiently.
- Renames `Event.data` to `Event.payload`.
- Removes `Evented.init()` altogether. Use methods `Evented.setEventSpace()` and `Evented.setEventPath()` instead. They work both on class and instance level.

Other changes:

- Adds `originalEvent` property to `Event`.
- Adds default event prevention to `Event`.
- Adds `handled` flag to `Event`.
- Adds global `e$` alias for `evan`.
- `Event.reset()` is made overridable for convenience.
- Adds method to query chain of original events.
- Introduces shared global event space instance: `e$.eventSpace`.

0.2.5
-----

Breaking changes:

- Refactors initialization of `Evented` trait.
    - `.initEvented()` is replaced by `.init()`, according to standard Troop trait rules.
    - Adds `.setEventSpace()` and `.setEventPath()`, methods applicable both statically and on the instance level.

Other changes:

- Fixes event delegation when delegate path is a query.
- Various documentation improvements.

0.2.4
-----

Updates dependencies. Identical to 0.2.3 in all other regards.

0.2.3
-----

Various improvements and fixes

0.2.2
-----

- Event unsubscription and triggering process refactored to make use of `sntls.Tree`'s query API.
- Various improvements

0.2.1
-----

- Various code re-arrangements and annotation changes

0.2.0
-----

Breaking changes:

- In order to comply with fluent naming conventions, the following methods have been renamed in `evan.EventSpace` and `evan.Evented`
    - `.on()` -> `.subscribeTo()`
    - `.off()` -> `.unsubscribeFrom()`
    - `.one()` -> `.subscribeToUntilTriggered()`
    - `.delegate()` -> `.delegateSubscriptionTo()`

0.1.1
-----

- Dependency updates

0.1.0
-----

First release.