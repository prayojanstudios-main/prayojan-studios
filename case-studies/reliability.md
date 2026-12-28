# A closed search should stay closed

[Case studies](README.md) / Mobile reliability

While a video was playing, opening search and closing it quickly could pause playback later. The viewer had already left search. From their perspective, the player had stopped for no reason.

| Step | Expected behaviour |
|---|---|
| Play a video and start a search | Search can temporarily take focus. |
| Dismiss it before a response arrives | The player regains control. |
| Deliver the delayed response | Nothing changes. The old search cannot reclaim the screen or pause the video. |

I considered hiding the returned results. That would fix the visible symptom, but not the interruption. The important rule was that a dismissed action no longer had permission to change the session.

I tied the work to the active search and added a delayed-response regression check. Deliberately controlling the order of events makes this test useful even when the network happens to be fast.

The lesson applies to any interface that accepts a second decision while the first request is still in flight.
