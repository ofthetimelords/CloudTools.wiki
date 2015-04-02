Welcome to the CloudTools wiki!

CloudTools is my very first foray to GitHub (and I'm still learning my way around), a project that provides certain extra functionality for certain Cloud platforms (with hopes of increasing support in the future) in a unified way.

At the moment, the following operations are supported:
* Sending messages on a Queue with automatic entity serialisation, compression and overflow management (allowing you to send large and very large messages using a secondary store in conjunction to the queue).
* Listening on Queues using 3 different modes: Serial, Parallel and Batch, with automatic lease renewal.
* A Windows Azure implementation for the previous 2 implementations.
* A cross-machine (but not distributed) locking framework with a Windows Azure implementation.

I developed this project in my free time while working at Eirtight & ChannelSight. I've decided to put the new versions of this library on GitHub, in order to receive criticism and ideas for improvement. Feel free to ask me anything!