This page shows a brief overview of the design philosophy and architectural decisions taken "behind the scenes" of _Autodrome_. It may be helpful to review these before diving into the project as these high level concepts and ideas are hard to infer directly from the source code.



## Architecture

General concept of the project is shown on the following diagram.

![Architecture](https://github.com/vojtamolda/autodrome/wiki/Architecture/Architecture.png)

The `SIMULATOR` game engine is used for physics and rendering of `IMAGE` that is provided to the `ALGORITHM` for processing. `POLICEMAN` is a piece of code that parses the game files and telemetry data to provides tool to keep the behavior of the `ALGORITHM` in check.
 Based on what the `ALGORITHM` sees it issues `CONTROLS` back to the `SIMULATOR` to steer, accelerate or brake the vehicle.
 
`POLICEMAN` has access to all objects on the game map and also the the game `TELEMETRY` data received via a [ZeroMQ](http://zeromq.org) message. The world data structure can be queried for any kind of information. For instance one can get the number and width of highway lanes where the truck is driving right now.

The `VIOLATION TICKET` is a metaphor that represents a penalty for any kind of undesirable behavior like a failed unit test or an excessive departure from the lane center. This reward information can be fed back to the algorithm to close the reward loop.



## Telemetry

This sections explains how the information about the truck from ATS/ETS2 simulator makes it to the [`Telemetry`](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/telemetry/telemetry.py) class that handles the processing. ATS/ETS2 exposes a very nice [Telemetry API](http://modding.scssoft.com/wiki/Documentation/Engine/SDK/Telemetry) that achieves it's functionality as  as a dynamically loaded plugin with predefined callbacks.

Telemetry API sends the data after every rendering frame. The communication is fully synchronous and therefore execution of the game is blocked until a response is received. The following schematics show the timeline of two subsequent telemetry packet transmissions.

![Telemetry Transmission](https://github.com/vojtamolda/autodrome/wiki/Architecture/Timeline.png)

ATS/ETS2, like most games, runs the physics engine with much higher frequency than rendering. Transmission of the telemetry data happens synchronously with rendering and uses data from the last executed physics time-step which is ahead of the rendering time-step.

The following picture shows the individual components inside of the plugin as well as how the plugin is built together into a single binary.

![Telemetry Plugin](https://github.com/vojtamolda/autodrome/wiki/Architecture/Plugin.png)

Communication with the [`Telemetry`](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/telemetry/telemetry.py) class is handled by implementing a synchronous [PUB-SUB](http://zguide.zeromq.org/page:all#Ask-and-Ye-Shall-Receive) pattern of the [ZeroMQ](http://zeromq.org) distributed messaging library. Data are serialized into a binary stream with [Cap'n'Proto](https://capnproto.org/language.html) protocol. This architecture allows for a lot of flexibility on both ends of the transmission.
 
The telemetry plugin is written in C++ and the receiving code is in Python. Thanks to the messaging and serialization there's no problem if one decides to run the ATS/ETS2 game process with the telemetry plugin and the receiving [`Telemetry`](https://github.com/vojtamolda/autodrome/blob/master/autodrome/simulator/telemetry/telemetry.py) class instance on different boxes. This flexibility is achieved thanks to the [ZeroMQ](http://zeromq.org) distributed messaging library and it's sockets. The data itself are packaged/un-packaged by [Cap'n'Proto](https://capnproto.org/) serialization library.
