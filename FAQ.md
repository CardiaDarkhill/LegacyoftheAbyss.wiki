# FAQ

These are the mod author's own answers, kept in his voice.

---

### Doesn't this make the game much easier?

Yes, enormously so. With the general discourse with regards to difficulty as it is, I figured my
first implementation should probably make things easier. I have now implemented menu options to
scale the Shade's and Hornet's damage anywhere between 20% and 200%, and alternatively to change
how much the Shade and Hornet heal themselves and each other for.

### Hornet can pogo off the Shade — doesn't that make a huge number of skips possible and break progression?

Yes. If you want to use the Shade pogos to go places the game doesn't expect you to go, feel
free, but I haven't added any code to the game to balance for that or to make sure it doesn't
break your story progression. So do so at your own risk.

### How do I upgrade the Shade's damage?

The Shade's damage all scales with Hornet's needle damage.

### How do I get new spells for the Shade?

Each time Hornet unlocks one of her six silk spells, you gain a spell. Once you have all three,
it starts upgrading your spells to their abyss variants.

### I found a bug!

Unsurprising — you're in Pharloom, they live here. Jokes aside, testing the entire game for a mod
of this scale is frankly impossible for me to do by myself. I'll be relying on reports by users
and will fix things as soon as I can.

The quickest way to report one is the in-game `F8` hotkey — see [[Reporting a Bug]]. It captures
the screenshot, state, logs and the last thirty seconds automatically, so I don't have to ask
follow-up questions.

### Why create a whole new character rather than a second Hornet, or the Knight?

For local co-op that probably would have been fine, but Steam Play Together (which I first had in
mind when designing this mod) introduces an amount of lag that would make playing a character
with Hornet's moveset a very bad experience. Maybe in the future I'll think about adding a
"Knight-like" skin and moveset, but for now that's very far out of scope.

### The animations look bad! Why not just use the ones from the first game?

To a degree, I did — but Hollow Knight's sprite sheets are a total mess to use when you don't
have access to the more advanced sprite-work tools built into Unity. I'm using pure code here;
all my animations are functionally just "make X image appear at Y coordinates for Z frames",
strung together just barely well enough to look animated. The animation work I did manage to get
done was probably about 50% of the time I spent working on the mod. Trust me, if I had an easier
option that I knew about, I would have taken it.

### Why do all the assets look really low-res?

Because that's what I had access to. If the mod gets popular enough I'll try to get someone who
knows what they're doing artistically to help me with it. Outside of using AI — which is simply
not on the cards here, I refuse to intentionally be the one to turn all of Team Cherry's assets
into training data — I don't have the knowledge or resources to remake these assets myself.

### This mod is janky, it should be better!

Not a question, but even in testing I had people tease me that the mod wasn't up to the standards
of Team Cherry or even of late Hollow Knight mods. I want to be clear: I'm working with exactly
zero tools here. But yes, you are right, it could be better. I will be attempting to improve the
mod in the future, because I think it's cool and I want to use it more myself.

### Can I copy or redistribute your mod if I make my own changes?

Only if you get my permission, which I'm only likely to grant to someone with a proven track
record of modding, who will provide me credit, and who can tell me exactly what they plan to do
with my mod — which I then need to think is a cool idea.

### Did you use AI for this mod?

For the art? No, never. But I'm a rusty coder who hadn't touched C# in 10 years prior to starting
this project, and I used the crap out of ChatGPT to troubleshoot my code.
