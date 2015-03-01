0.6.0
-----

Improves managing original events and payloads. Before 0.6.0 the whole concept of original events and payloads were pretty fragile. Subsequent "Next original events" and "next payloads" could easily and unintentionally overwrite or clear each other, and, you also had to set next original events and next payloads on each affected event space individually. The latter meant that you had to know which event spaces the internals of each event handler would affect. This made things difficult to follow.

From 0.6.0 on, next original events and payloads are kept in a global stack, so setting these values will affect *all* current and future event space instances, without the risk of losing or overwriting any of them. You still need to make sure to unset each next original event or payload you set.

    onEvent: function (event) {
        evan.eventPropertyStack.pushOriginalEvent(event);
        // do stuff
        // no need to worry about invoking subsequent calls to .pushOriginalEvent() or .popOriginalEvent()
        evan.eventPropertyStack.popOriginalEvent();
    }

Breaking changes:

Changes the API of original events and payloads.

- `Evented` and `EventSpace` no longer have the `.setNextOriginalEvent()` and `.setNextPayload()`.
- Introduces `evan.EventSpaceCollection`, which now has the methods
    - `.pushOriginalEvent()`, `.popOriginalEvent()`, & `.getNextOriginalEvent()`
    - `.pushPayload()`, `.popPayload()`, & `.getNextPayload()`

**Migration**:

Replace any usage of:
    - `.setNextOriginalEvent` with `evan.eventPropertyStack.pushOriginalEvent()`
    - `.clearNextOriginalEvent` with `evan.eventPropertyStack.popOriginalEvent()`
    - `.setNextPayload` with `evan.eventPropertyStack.pushPayload()`
    - `.clearNextPayload` with `evan.eventPropertyStack.popPayload()`
    - `.nextOriginalEvent` with `evan.eventPropertyStack.getNextOriginalEvent()`
    - `.nextPayload` with `evan.eventPropertyStack.getNextPayload()`

Other changes:

- Re-subscribes `Evented` instances when changing its `.eventPath` via `.setEventPath()`, so that the new subscriptions will be bound to the new event path.

0.5.0
-----

Refactors event sunscription and unsubscription for performance gain.

(Potentially) Breaking change:

Can't unsubscribe from single event on multiple paths anymore.

**Migration:**

Make sure you always specify

- both `eventName` and `eventPath` arguments when passing `handler`
- `eventName` argument when passing `eventPath`


0.4.2 - 0.4.5
-------------

Various fixes and improvements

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