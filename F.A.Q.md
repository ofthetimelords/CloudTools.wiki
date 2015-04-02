# Frequently Asked Questions
Last Updated for version 4.0.0

## Where's support for Amazon AWS?
I haven't gotten to it yet; I'm currently focused in providing the best functionality possible for Windows Azure which is my primary development platform at Eirtight & ChannelSight. We have plans to expand to AWS so necessity will bring a new version unfortunately.

## Why the (lame) abstractions? Why do I have to wrap everything?
The abstractions were a hard decision to make and I am not entirely happy with it. As it is, we have the following problems with it:

1. No (Azure) Table Storage support. This would be a bit harder to do (query expressions anyone?) with minimal benefit.

1. No API-completeness for Windows Azure - none for AWS. This will probably cause issues in the future, since we don't want to go around and violate Liskov's principle for no reason. I'm unsure as how to solve this cleanly at the moment.

1. API is currently mostly based on Windows Azure's nomenclature. This is unfortunate but makes sense, considering where this library came from.


Dealing with the above would be difficult and ambitious; perhaps way so. Despite the difficulties however, I need to provide a way to the developers at ChannelSight to interact with (ExtendeD) Queues and operate platform-wide locks (mutexes) in the cleanest way possible, which will certainly require the same from Amazon in the future.

## Why do I have to deal with factories and stuff?
The very first implementation of both the GlobalMutex and Extended Queue components was as simple as possible - it even included a static factory (which I am not a fan of) for the GlobalMutex that returned an *IDisposable* and a simple set of extension methods for Extended Queues.

This was very handy, indeed but had a very very very serious flaw that bugged me ever since. Testability was *abysmal*. I then introduced the storage object abstractions in order to improve testability a bit without hurting usability. 

Then I thought about coupling a blob dependency (even if abstracted) to the GlobalMutex wasn't the best idea I had, since I had no guarantees that Amazon or any other platform would support this.

Then I decided to kill the static factories and helper methods yet introduce abstract factories that are to be set up once then be reused throughout a consuming application (I try to minimise unneeded state retention in my libraries allowing for Thread safety and sharing of the factory, making singleton lifetimes feasible) and will be fully unit testable.


I don't want to sound presumptuous and I would never claim to know the one right way to rule them all. I also don't like overly complex solutions.

However, I always try to make a point in regards to best practices, which is why there're no one-liner methods and/or automatic ways to set up the extended queues and the global mutex frameworks - if that kills your project's testability out of the box then it has no place here. *If you have any ideas for improvement to that purpose I'm always interested to hear from you.*