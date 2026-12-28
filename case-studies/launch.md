# When is a player a product?

[Case studies](README.md) / [Prayojan](../products/prayojan.md)

The first milestone was getting a video to play. The harder question was what happened after the viewer closed the app.

Imagine selecting a few guitar lessons, watching the first, skipping the second and putting the phone away. On returning, the viewer should not have to recreate the session. Nor should the app assume that everything on screen had been watched.

I chose to preserve a distinction between **shown** and **watched**. I also made the queue, saved items and viewing history distinct places a person can return to. Each answers a different question: what is next, what did I set aside, and what have I already seen?

Shipping required work that was invisible in the player: store materials, privacy disclosures, API compliance, subscriptions and release validation. A useful milestone was [publishing on Google Play](https://play.google.com/store/apps/details?id=com.prayojan.app). Later releases revisited the same basic promise: the app should still know what you were doing after an interruption.

[Follow the milestones](../MILESTONES.md)
