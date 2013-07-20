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