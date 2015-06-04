## 0.7.7

- Adds `parentChain` property to `Link` instances.
- Moves `.unLink()` from `ValueLink` to `Link`.
- Restricts link addition to unconnected links. Links already connected won't be accepted by `.addAfter()` & `.addBefore()`.
- Various improvements and fixes

## 0.7.6

Improves event bubbling robustness.

## 0.7.5

Fixes setting `sender` in `Evented`, so that the `sender` property is set on spawning the event not triggering / broadcasting.

## 0.7.4

Various improvements

## 0.7.3

Upgrades to `sntls` 0.20.x

## 0.7.2

Adds `sender` property to events triggered on `Evented` instances or classes.

## 0.7.1

- Adds documentation
- Various fixes

0.7.0
-----

Refactors original events and payloads, bringing invasive, breaking changes. If your application is not relying on either original events nor custom event payloads, skip to the general migration notes.

Breaking changes:

- Changes `Event.payload` into an object. This change replaces `Event.setPayload()` with
    - `Event.setPayloadItem()`, and
    - `Event.setPayloadItems()`
- Removes `payload` argument from
    - `Event.triggerSync()`
    - `Event.broadcastSync()`
    - `Evented.triggerSync()`
    - `Evented.broadcastSync()`
    - `Evented.spawnEvent()`
    - `EventSpace.spawnEvent()`
- Replaces `EventPropertyStack` and `eventPropertyStack` with these classes and library globals:
    - `EventStack`
    - `originalEventStack`
    - `PayloadStore`
    - `nextPayloadStore`
    - `pushOriginalEvent()`
    - `setNextPayloadItem()`
    - `setNextPayloadItems()`
    - `deleteNextPayloadItem()`
    - `deleteNextPayloadItems()`
- Removes `eventSpaceRegistry`

Other changes:

- Sets `targetPath` and `currentPath` when spawning an event on an `Evented`.
- Allows `Event.broadcastSync()` to be called without argument, in which case the event will be triggered on the path stored in its `currentPath` property.
- Introduces three interfaces (documentation only) to formalize shared class behavior:
    - `evan.EventSpawner`
    - `evan.EventSource`
    - `evan.EventTarget`
- Introduces the utility classes `Link`, `ValueLink`, and `OpenChain` for dealing with original events.

### General migration notes

This version gets rid of the notion of singular event payload. Wherever you set a payload, make sure you give it a name.

Also, queued payloads, unlike original events are now specific to their respective event name.

#### Setting payload on events

Pass payload to events triggered on `Evented` instances like this. Instead of calling `evented.triggerSync(eventName)`,

    evented
        .spawnEvent(eventName)
        .setPayloadItems({
            payloadName: payloadValue
        })
        .triggerSync();

#### Setting payload on eventual events

Pass payload to events triggered eventually by the next operation (like setting a node in a [flock](https://github.com/danstocker/flock) datastore) as:

    evan.setNextPayloadItems(eventName, {
        payloadName: payloadValue
    });
    stuffThatWillTrigger();
    evan.deleteNextPayloadItems(eventName, 'payloadName');

### Migrating from 0.6.0

Replace all occurrences of:

- `evan.eventPropertyStack.pushOriginalEvent()` with `var link = evan.pushOriginalEvent()`
- `evan.eventPropertyStack.popOriginalEvent()` with `link.unLink()`
- `evan.eventPropertyStack.pushPayload()` with `evan.setNextPayloadItem()` or `evan.setNextPayloadItems()`
- `evan.eventPropertyStack.popPayload()` with `evan.deleteNextPayloadItem()` or `evan.deleteNextPayloadItems()`

### Migrating from 0.5.0

Replace all calls to:

- `EventSpawner.setNextOriginalEvent()` with `var link = evan.pushOriginalEvent()`
- `EventSpawner.clearNextOriginalEvent()` with `link.unLink()`
- `EventSpawner.setNextPayload()` with `evan.setNextPayloadItem()` or `evan.setNextPayloadItems()`
- `EventSpawner.clearNextPayload()` with `evan.deleteNextOriginalItem()` or `evan.deleteNextOriginalItems()`
- `EventSpawner.nextOriginalEvent` with `evan.originalEventStack.getLastEvent()`
- `EventSpawner.nextPayload` with `eventSpace.nextPayload`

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
- Introduces `evan.EventPropertyStack`, which now has the methods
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