# SynthWeb
## What is SynthWeb?
SynthWeb is a social media platform focused on music creation and exploration. Users can compose MIDI-based tracks directly in the browser, share them to a feed, react with likes and comments, follow other users and topics, and even collaborate in real time. The end result may end up including an AI assistant to inspire users on tracks and make smart suggestions based on existing notes and work.
## What's the Problem?
I've been making music for a while now, and one of my favorite parts of it has always been collaborating with friends. After college though, I found myself and many of these musician friends that I liked jamming with moved to other corners of the world. We still pass the occasional song back and forth over text, but that's often slow, clunky, and doesn't inspire a lot of back and forth (maybe that says more about us than the channel of communication). Either way, I thought it'd be nice to have a platform that we could make and share bits and pieces of what we were working on, and even collaborate like we used to.
## Technical Overview
* **Frontend**: Built with React and TypeScript, using the Web Audio API for playback and other sound-related features, and Web MIDI for hardware input support. Communication to backend is handled via TanStack Query.
* **Backend**: C# with ASP.NET Core/Entity Framework, following Clean Architecture and Domain-Driven Design (DDD) principles.
* **Database and other storage**: SQL Server for user-related information, with support for pagination and relationships with a focus on transactional consistency. Cloud storage for audio files.
* **Real-Time Collaboration**: WebRTC and SignalR enable invitations and shared editing sessions on tracks.
* **Messaging & Coordination**: MediatR handles the CQRS.
* **Auth**: Duende IdentityServer and BFF security framework
## Goals
This application will have some required functionality and some "nice-to-have"s. I totally get the irony of just blabbering about missing jamming with my friends only to put collaborating in my stretch goals, but this is still in its infancy and I want to make sure it's all done right in a minimum viable product before that.
### Functional
* Create, update, and delete tracks with playback functionality.
* Follow others and interact with their profiles and tracks (like, comment, save(?))
* Follow topics/tags and discover new posts outside of their network via a basic search
### Non-functional
* Collaborate on tracks
* Invite others to edit specific parts of their tracks via "assignments"
* Ability to remix others' tracks
* A more advanced search feature using more complex caching techniques for large amounts of varying data
* Leverage an AI assistant to inspire melodies and other patterns
## Architecture
Goals are cool (some might even say they're necessary). But how are we going to achieve them (and do it well)?

![SynthWeb drawio(4)](https://github.com/user-attachments/assets/7846e4c5-be78-4335-9bb1-b413cd88eaf9)

"Alright hotshot, nice drawing. That's just a bunch of poorly-defined relationships between some shapes". I hear you, now please hear me:

### Frontend Breakdown and Justification
First of all, this architecture is incomplete. For example, the aforementioned "assignments" component is nowhere to be found. Nevertheless, it defines the meat and potatoes and is constantly being updated as I change my mind.
* I've been using [React](https://react.dev/) for 7 years now and I've always loved it. It's declarative, flexible, and has a tried-and-true engine under the hood. Its massive support system is a huge plus.
* [TypeScript](https://www.typescriptlang.org/) is non-negotiable on any new project for me. I started on it shortly after JS and I've never looked back (unless I have to with legacy code). Sure, its type system could use some improvements and adding deployment steps isn't always attractive, but it eliminates an entire class of errors from the language and makes it much easier to trap it in the schema.
* A central controller is useful for acting as a middleman between the store, the UI components, and how they all interface with one another and the backend. This helps define contracts between all the relationships.
* The store itself is useful for managing the state of the entire app. Given how data will be shared among the components in this case, a store is a no-brainer. I chose [Redux](https://redux.js.org/) because, despite its initial setup overhead, it matches nicely with React's unidirectional data flow and has a well-supported and tested ecosystem. I also know it well after using it in several large-scale proprietary applications and will be implementing a few things in this project that I _don't_ know so well, so I wanted to make this piece easy on my brain.
  * I actually initially went with [Zustand](https://zustand.docs.pmnd.rs/getting-started/introduction) on this to move quickly in the setup phase and because it's tiny, but after some more research I didn't feel that it was worth sacrificing the scalability and handling of complexity that Redux offers.
* The composer and playback components will take advantage of [ToneJS](https://tonejs.github.io/). I'd like to build the audio components from scratch with the Web Audio API at some point, but for now this serves the purpose well and I enjoyed it in a much smaller project.
* Realistically I won't have issues with [WebRTC](https://webrtc.org/) handling load unless I'm planning on going bigger than Google Meet and it's a great and well-documented tool for what I'll need. It'll also pair nicely for the Operational Transformation techniques I'll need to enable collaboration.
### Backend Breakdown and Justification
* I've been using C#/.NET with Entity Framework professionally for several years now and I enjoy how it works with large projects. EF Core makes mapping objects super easy and even though an ORM isn't required, I don't have to deal with object–relational impedance mismatch myself. I really like how simple the entire .NET ecosystem is to use and it has a lot of greats tools (aside from Automapper, which I have a hate/hate relationship with. In reality, I misuse it like 95% of others, but I still find myself manually mapping entities most of the time anyway)
* A good ol' REST API will handle most communications to and from the frontend, managing loading and updating feeds, posts, user info, and profiles as well as interactions like likes and comments via a mediator (I may also tie these in with SignalR for real-time updates, we'll see).
* Onto the data storage itself, I'm going with a relational database because despite the fact that a graph storage system is highly advantageous for many-to-many relationships, I want to prioritize a relational model with a "schema-on-write" setup out of the gate. I also feel that the relationships are already well-defined in this current model and a lot of the many-to-many relations are pretty basic (for now), so unless the application really demands it, there isn't a need to add the complexity.
  * On the note of "not adding it until I need it", I've sheepishly added a Master-Slave replica(s) to the diagram to sync with the main store and offload reads if needed. Will this be needed? I doubt it, and this probably won't come into play initially because the cost of syncing them will far outweigh the benefit of having somewhere else to read from. Time will tell.
* Audio files of completed tracks will be store in the cloud, likely E3. Here's the thing: I love SQL databases for a lot of reasons. I _hate_ them for storing audio files. I don't want to end up with a lock on the DB because some transaction trying to read/write some large blob of data that's already taking up too much space with all of its companions. It's not structured like the rest of the data and is better handled elsewhere.