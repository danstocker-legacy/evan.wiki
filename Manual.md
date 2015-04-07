Eventing with evan
==================

In a system of interacting components, inversion of control, and separation of concerns are cornerstones of scalability and clarity of design. A mechanism through which self-contained units listen to shared structures to which other units may communicate changes in their state, implements both features. In the context of *evan*, these shared structures are called *event spaces*, traversed by *events* along *paths*, in a process called *bubbling*.

The point of evan is to generalize eventing to any application component or data structure that can be expressed through or mapped to a path. Drawing on analogy with the DOM, parent-children relationships between nodes define such a path. Other examples are:

- application routes, such as `'users/JohnDoe'`, or `'articles/weather/04042015'`
- API routes, such as `'session/1234abcd'`
- internal datastore paths, such as `'user/1/fullName'`
- file paths and URIs, such as `'images/logo.png'`

Unlike DOM events, paths and events in *evan* are not tied to the structures they represent. An event may be triggered on a path even when there is nothing corresponding to it. This feature comes handy when the purpose of an event is meant to signal the absence of something, which would not be possible in the DOM for instance.

Basic structures
----------------

### Terminology

- *Event*: Signals a change in the state of a component. Events, as opposed to *messages*, which are not of covered by evan, do not have specific recipients. Events really are meant to express things that just happened, without concern as to who gets it. More about events in the next paragraphs.
- *Event space*: Shared structure traversed by events. More about event spaces in the next paragraphs.
- *Sender*: Any component of the application communicating changes in its state to an event space.
- *Listener*: Any component of the application listening to senders' events.
- *Source*: Specific components of evan or of the application on which events may be triggered.
- *Target*: Specific components of evan or of the application on which events may be listened to.
- *Event path*: Identifies an component of the application in the context of an event space.
- *Bubbling*: The process of events traversing an event space. Handlers are invoked at each stage of the path. Bubbling is optional but is switched on by default.
- *Evented*: A class or instance of a class that has the `Evented` trait. More about evented in the next paragraphs.

### Event spaces

An event space is the structure in which events are triggered and listened to. Each event is created within the confines of an event space, and cannot cross between event spaces. The event space governs the event's traversal within the space. Event spaces are usually specific to the feature the events of which they transmit: routing, back end API, datastores, etc.

Creating an event space is as simple as: `evan.EventSpace.create()`.

There is a general purpose event space implemented by evan: `evan.eventSpace`.

### Events

`Event` is the central class in evan. Each event is endowed with an *event name* and is permanently associated with an event space. Events may be created ad-hoc, as: `evan.Event.create()`, but this is in fact rarely used. Events are, by and large, spawned by a structure implementing the `EventSpawner` interface, like event spaces and evented classes. Spawning an event spares us the burden of a) having to associate the event with an event space, as well as b) preparing the event with special properties, payload, etc.

For example:

    var event = evan.eventSpace.spawnEvent();

#### Triggering events

To trigger an event, first one must be created or spawned, then have any extra information set via either its API or as a payload, and then `.triggerSync()` called on it. The example below illustrates this process on an event space instance.

    eventSpace
        .spawnEvent('event-name')
        .setPayloadItem('payload-name', payloadValue)
        .triggerSync(eventPath);

Or, on an instance of an `Evented` class:

    evented
        .spawnEvent('event-name')
        .setPayloadItem('payload-name', payloadValue)
        .triggerSync();

As the examples show, events are triggered synchronously. This means that all handlers associated with this event will be called before execution proceeds to the line after the trigger. In the second example no arguments are passed to `.triggerSync()`, as the evented instance already has that information.

#### Subscribing to events

There are multiple ways to subscribe to events. The following code samples lead to the same result: subscribing to the application route having changed to 'user/...'.

**Directly on an event space**

    milkman.routingEventSpace
        .subscribeTo('route-change', 'user'.toPath(), onRouteChange);

**On an `Evented` class or instance**

The `milkman.Route` class is endowed with the `Evented` trait, and may be instantiated by conversion from an array or string. Notice that in this case we don't need to specify the event path, as it is carried by the `Route` instance itself.

    'user'.toRoute()
        .subscribeTo(‘route-change’, onRouteChange);

#### Subclassing `Event`

It's very rare that events are not subclassed, as subclassing helps a) identify events by purpose, and b) extend the event's API with domain-specific methods and properties. For instance, [milkman](https://github.com/danstocker/milkman)'s `RoutingEvent` adds route-specific properties and methods that make processing the event in a handler much easier.

When subclassing the `Event` class, it's usually a good idea to set up surrogates based on either event space, or event name, or both. This would make sure that events spawned on specific event spaces or specific types of `Evented` classes end up being the right type. The default implementation(s) of `EventSpawner.spawnEvent()` instantiate the base event class. The other option would be to override these default `spawnEvent()` implementations in your own event space / evented classes, which would work just as well but requires more code to be maintained.

A suitable surrogate might look look this:

    evan.Event.addSurrogate(someNameSpace, 'SomeEvent', function (eventName, eventSpace) {
        return eventSpace === someEventSpace;
    });

### Evented classes

The `Evented` trait was brought to existence to formalize and simplify the implementation of classes the instances of which can each be represented by a path in a specific event space. A good example for this are [shoeshine](https://github.com/danstocker/shoeshine) widgets, where each widget can be identified with a path (widget IDs of parent widgets). Events may be triggered on evented instances without having to specify the event space or event path, because both of those are already defined and tied to the instance.

Implementing an `Evented` class goes like this:

    var eventSpace = evan.EventSpace.create(),
        EventedClass = troop.Base.extend()
            .addTrait(evan.Evented)
            .setEventSpace(eventSpace)
            .setEventPath('test'.toPath())
            .addMethods({
                init: function (path) {
                    this.setEventPath(path);
                }
            })
            .subscribeTo('event-name', function (event) {
                console.log("event triggered", event.clone());
            });

The class does not have to be instantiated with the path, but it is important for the instance to assume a path at a predefined stage in its life cycle.

Instantiating an evented class like the one above would look like.

    var myInstance = EventedClass.create('test>path>foo'.toPath());

And triggering an event on it as simple as passing the event name to `.triggerSync()`.

    myInstance.triggerSync('event-name');

#### The importance of method elevation

Event subscription methods take a handler function as one of their arguments, a function that will end up being called back by the internal mechanism of evan. In an object oriented setup, one is usually passing methods to event subscriptions, but as we know in JavaScript doing so makes the method lose its context, unless it's bound to one. Ad-hoc binding is simple, but inconvenient, especially if you need the function reference for unsubscription. [Troop](https://github.com/danstocker/troop) implements method elevation - binding methods to the instance in a reusable way - which is heavily encouraged in evented and listener classes.

For example, the class `SomeListener` elevates its `onEvent` method so that it can be used for both subscribing and un-subscribing.
 
    var SomeListener = troop.Base.extend()
        .addMethods({
            init: function () {
                this.elevateMethod('onEvent');
            },

            someMethod: function () {
                someEventSpace.subscribeTo('event-name', 'foo>bar'.toPath(), this.onEvent);
            },

            someOtherMethod: {
                someEventSpace.unsubscribeFrom('event-name', 'foo>bar'.toPath(), this.onEvent);
            }
        });

Chaining events
---------------

Very often the handling of an event depends on the causal chain that led to triggering that event. To this end, evan implements an `originalEvent` property on every event. For instance, different action may be taken when a change in (application) route was caused by user navigation, or landing on the route.

The distinction is made by looking at the chain of original events, and discerning the relevant origin. For instance, looking at the last original event:

    // ...
    onSomeEvent: function (event) {
        var originalEvent = event.originalEvent;
        if (originalEvent.isA(SomeEvent)) {
            // ...
        } else {
            // ...
        }
    }
    // ...

or, reaching down in the chain of original events to see if there was one of a specific type:

    // ...
    onSomeEvent: function (event) {
        var originalEvent = event.getOriginalEventByType(SomeEvent);
        if (originalEvent) {
            // ...
        } else {
            // ...
        }
    }
    // ...

To have original events in the first place, the code triggering the event mist make sure to set an original event. The rest will be handled by the event mechanism of evan. To set the next original event one must push the event currently processed to a global stack of original events, and when the event is handled, either synchronously or asynchronously, remove it from the stack.

Synchronously:

    // ...
    onSomeEvent: function (event) {
        var link = evan.pushOriginalEvent(event);
        handleEvent();
        link.unLink();
    }
    // ...

or asynchronously:

With Q (or jQuery) promises.

    // ...
    onSomeEvent: function (event) {
        var link = evan.pushOriginalEvent(event);
        handleEvent()
           .then(link.unLink.bind(link));
    }
    // ...

Event payload
-------------

`Event` classes usually have the means of carrying relevant extra information through instance properties. Routing events in [milkman](https://github.com/danstocker/milkman) implement `.beforeRoute` and `.afterRoute`, service events in [poodle](https://github.com/danstocker/poodle) add `.request` and `.responseNode`. In certain cases however, the application needs to hang some additional information on an event. To this end, all events have a payload property, which can be added to either on the event, or through a global payload store.

Adding payload to an ad-hoc event:

    evented
        .spawnEvent('event-name')
        .setPayloadItem('payload-name', payloadValue)
        .triggerSync();

Adding payload to an event that will be triggered eventually, by name:

    evan.setNextPayloadItem('event-name', 'payload-name', payloadValue);
    processThatWillTriggerTheEvent();
    evan.deleteNextPayloadItem('event-name', 'payload-name');

**Important**: When multiple sources set or remove the same payload item on the same event name, it might get removed prematurely. Make sure that the same payload item is not set by different sources.
