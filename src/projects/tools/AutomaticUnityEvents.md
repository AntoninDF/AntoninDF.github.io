# Automatic UnityEvent binding

[```UnityEvents```](https://docs.unity3d.com/6000.1/Documentation/ScriptReference/Events.UnityEvent.html) are great. They allow binding things (such as feedback) directly in the inspector. They let programmers delegate the integration work to artists, making this workflow simpler for everyone, as artists are now autonomous with integration (kinda).
But something even better, is if programmers don't even have to display UnityEvents to the inspector for it to work ! Here's how I did it.

![UnityEvent in the inspector](../../images/UnityEventBinding/EmptyUnityEvent.png)

## About UnityEvents

In short, UnityEvents are, as indicated, events provided by Unity that can be invoked in code and serialized to be shown in the inspector. They are extremely useful for prototyping, as they allow triggering method calls from the inspector with up to one static argument. They are also useful for artists, since artists often don't code, but still want to see animations, VFX and other visual (or audio) feedbacks happening.

![UnityEvent used for feedback integration](../../images/UnityEventBinding/UnityEventExample.png)

## Implementing feedbacks

The most simple process is for the artist to notify a programmer, asking for _this specific feedback_ to be played at _this specific moment_. It works, but is very cumbersome and time consuming. It means that programmers have to respond to every specific request without anticipating anything, and that the implementations are probably so specific that any change in the feedback (like adding a VFX to an animation trigger) might mean rewriting the code.

_Example of naive implementation :_
```cs
public bool IsLiving {get; set;}
[SerializeField] ParticleSystem _effectUponDeath;
[SerializeField] Animator _animUponDeath;

void Die()
{
	IsLiving = false;
	_effectUponDeath?.Play();
	_animUponDeath?.SetTrigger("Die");
}
```

Now if we want to be zealous, we can rewrite a whole feedback integration system. But it can be costly, at least in time, and not suited to small game productions.

This is where UnityEvents come into play, and are great. They allow programmers to say "Hey, I want feedbacks to trigger here, I just don't know which ones yet" and artists to find these events in Unity and bind VFX, animation triggers, or custom methods prepared by the programmers to enable more complex feedbacks (like material switch, property animations and such).
The only thing missing is figuring out how artists know what goes where, which can be simply solved by descriptive namings, tooltips, documentation or good communication.

So why bother any further ?

## The caveats of UnityEvents

Using UnityEvents inevitably means… well, using them. Programmers still have to decide where and when to implement these feedbacks.
So one way to stop wondering where or when to put them, is to have a code architecture making use of events and leveraging dependency inversion so that the implementation feels smooth and natural, without adding steps to the workflow. It also ensures that programmers keep in mind every different case where artists or designers might want feedbacks, helping them define and separate logic in a tidy manner. 

→ Suddenly, grabbing an object isn't just parenting it to the hand's pivot. It means checking if the action is possible (triggering a feedback if not, like a grunt SFX), attempting to do it (triggering a feedback, like hand movement) and resolving the action (triggering another feedback, like a validating SFX). And this implies a code architecture that allows this behaviour.

We could use UnityEvents wherever we want to use events, but this means that every class using events must be serialized in the inspector one way or another, otherwise it won't be shown in the inspector.
Also, and ironically, UnityEvents don't work with the [```event```](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event) keyword, since they are not a [```Delegate type```](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/). This constrains the architecture, and makes way for looser code independency.

![Image of UnityEvents triggering compilation errors when declared as events](../../images/UnityEventBinding/UnityEventsCannotBeEvents.png)

## The solution

The solution I found lies in a system that reads events from classes (serializable or not), and generates matching UnityEvents. It then binds them upon initialization.

So every class can use [```System.Action```](https://learn.microsoft.com/fr-fr/dotnet/api/system.action-1?view=net-10.0) without minding about inspector serialization.

There is a component named EventDisplay that can be added to any object, and that will use ```System.Reflection``` to scan every component on the GameObject, and every member, and their members, etc. until recursion depth limit is found.

![Image of an empty EventDisplay component](../../images/UnityEventBinding/EmptyEventDisplay.png)


It then detects every ```System.Action``` (which could be extended to detect any ```Delegate``` type) and stores their access path.
This search is done in editor, and only when the user tries to display a new event. The user can choose from a nested dropdown list which events to use, and it will add a UnityEvent to the inspector, store the events' access path in memory for runtime binding.

![Image of the EventDisplay's dropdown event selector](../../images/UnityEventBinding/EventDisplaySelection.png)

Then, upon initialization, the ```EventDisplay``` scans the components and adds ```UnityEvent.Invoke``` to the corresponding event's callback list.

Now of course, this means that the event's callback list must not be reset at runtime, but that would also be true for UnityEvents. It's technically possible, in both cases, to account for runtime reset, either by storing a backup of the callbacks for a basic UnityEvent, or by reassigning ```UnityEvent.Invoke``` to the corresponding ```Action``` if we use event binding. But it has a non-negligeable overhead on architecture, since it requires fine handling of events.

## Extending the solution

A way to extend this system for broader use-cases is to allow static, global events.
Since static events are not instance members, they are not detected by the system as is. But it would be convenient to bind feedbacks to static game system's events (upon entering a new level, at certain times of day, or such). Evidently, every game system isn't executed from a MonoBehaviour, and thus cannot be found be the ```EventDisplay``` component.

What we can do is add a [```member attribute```](https://learn.microsoft.com/fr-fr/dotnet/csharp/advanced-topics/reflection-and-attributes/attribute-tutorial) to static events, named ```GlobalEventAttribute```, and have the ```EventDisplay``` component use ```System.Reflection``` to scan the assembly (or assemblies) for such attributes, and try to bind to their target member statically at runtime.

```cs
[GlobalEvent("Category/EventName")]
public static Action OnStaticEvent {get; set;}
```

And there we have deep access to the game's events to provide feedback wherever is needed

## The limits of this system

First, such a system means that every engine user can see (although not directly modify) the code's events. Some events might not be relevant for artists and designer, so good communication is needed to know which events should or should not be used. This can still simply be fixed by adding an ```Attribute``` to events that we don't want to display and watching out for it during assembly scanning. Or do the inverse and add an attribute to the ones which we do want to show, maybe even specifying a tooltip that will be applied to the generated UnityEvent.

_Providing many events also means that finding the one we want gets harder :_
![Image of how complex the event list can get](../../images/UnityEventBinding/EventDisplaySelection.png)

Renaming members can break the links between the serialized UnityEvents and Actions. This is why the system should implement a validation check (upon inspector redraw, for example) to warn the user about deprecated bindings.

![Image of a deprecated event binding](../../images/UnityEventBinding/InvalidBinding.png)

Using this system heavily can cause the first frame to be slower, since it uses reflection to bind everything at once. This can be dealt with by offloading initialization to multiple frames, at the condition that events are not invoked directly after the first frame.

_Typical example of disastrous execution time caused by concurrent bindings without frame offloading :_
![Image of a criminally high execution time for event binding](../../images/UnityEventBinding/ProfilerDisaster.png)

UnityEvents, with or without this system, suffer from some limits themselves. The main one I see in this case is that they are designed for rapid prototyping, but do not scale well. In the inspector, first, since heavy feedback implementation can lead to cluttered  and hardly readable inspectors. I believe the layout of UnityEvents could be more lightweight and responsive, because it currently takes two lines by default where they could only take one.

_Example of an inspector cluttered by the UnityEvent :_
![Image of a cluttered UnityEvent inspector](../../images/UnityEventBinding/EventDisplayExample.png)

Then, and by design, UnityEvents trigger logic but do not track anything. So durable feedbacks that should get stopped or reversed are hard to handle.
For example, say we have a simple fan, which the player can turn on or off. An artist might use UnityEvents to start an animation upon a player's interaction, then use another UnityEvent to stop the animation upon some other player interaction.
But what if the level is reset ? Or if there should be a power outtage in the room ? We have to tell the fan to stop in all these places too. And if we forget one, it will go on forever...
So UnityEvents don't track anything because they are not meant to, but we, as programmers, might want to use a system that has more control over what runs and what doesn't.
This is where we observe the interest of making a fully custom feedback interaction system. But that's for another time :)

## Final word

This tool was used during the production of [Cooking Carnage](https://store.steampowered.com/app/4887440/Cooking_Carnage/) and has been really useful overall. It offered a streamlined way of integrating feedbacks, and artists testified that it was a convenient way to find autonomy, once they understood how it works. This is especially telling because they were also using UnityEvents for the first time, which added to the adaptation curve.

[**You can find the script here**](https://github.com/AntoninDF/Cooking-Carnage/blob/main/MGSC/Assets/Project/Scripts/GameSystems/Gameplay/Components/Other/EventDisplay/EventDisplay.cs).

Even though we were satisfied with this tool, I would probably make a better one now if I could. The goal would be to improve performance, inspector readability, feedback tracking and control, and to get rid of UnityEvents to replace them by a similar but more suited system.

**Thanks for reading ! I hope it was interesting :)**