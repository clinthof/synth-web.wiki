# SynthWeb
## What is SynthWeb?
SynthWeb is a social media platform focused on music creation and exploration. Users can compose MIDI-based tracks directly in the browser, share them to a feed, react with likes and comments, follow other users and topics, and even collaborate in real time. The end result may end up including an AI assistant to inspire users on tracks and make smart suggestions based on existing notes and work.
## Technical Overview
* **Frontend**: Built with React and TypeScript, using the Web Audio API for playback and other sound-related features, and Web MIDI for hardware input support. Communication to backend is handled via TanStack Query.
* **Backend**: C# with ASP.NET Core, following Clean Architecture and Domain-Driven Design (DDD) principles.
* **Database and other storage**: SQL Server for user-related information, with support for pagination and relationships with a focus on transactional consistency. Cloud storage for audio files.
* **Real-Time Collaboration**: WebRTC and SignalR enable invitations and shared editing sessions on tracks.
* **Messaging & Coordination**: MediatR handles the CQRS.
## Architecture
![SynthWeb drawio(3)](https://github.com/user-attachments/assets/8fc2107a-dfd4-4f96-af1e-583eae88ba13)

