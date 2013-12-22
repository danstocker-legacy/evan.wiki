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