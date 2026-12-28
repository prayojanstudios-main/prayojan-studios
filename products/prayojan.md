# Prayojan · Make your own queue

[All products](../README.md) / [Install on Android](https://play.google.com/store/apps/details?id=com.prayojan.app) / [Web demo](https://www.prayojanstudios.org/try.html)

Say you have fifteen minutes to practise guitar. You can choose a topic, pin a channel you trust, set a maximum video length and keep the useful clips together. When you come back, your choices are still there.

![Prayojan store examples: space, guitar practice and session limits](../assets/gallery.jpg)

```mermaid
flowchart LR
    A["What do I want to learn?"] --> B["Choose a topic"]
    B --> C["Review my queue"]
    C --> D["Watch or save"]
    D --> E["Come back to my interests"]
```

## What you can do

- Start with a goal, browse topics or choose channels directly.
- Switch between regular videos and Shorts, save a playlist and return to your queue.
- Set up separate profiles and protect settings with a parental PIN.
- Use the core Android experience without signing up for a Prayojan account. Optional subscriptions use Google Play Billing.

Prayojan organises viewing around your choices. Videos remain on YouTube. Parental settings help manage the experience; they do not guarantee that every video is suitable for a child.

## Behind the experience

When you scroll past a thumbnail, should that count as watching the video? I separated those two actions. Otherwise, an afternoon of browsing can erase the very choices a viewer wanted to come back to.

That distinction is one example of what changed after the first working player. Other work included keeping playback stable through rotation, handling delayed search responses and preserving useful content during temporary service failures.

[From prototype to release](../case-studies/launch.md) · [Playback investigation](../case-studies/reliability.md) · [Watch the demo](https://www.prayojanstudios.org/clips/intro-1.mp4)
