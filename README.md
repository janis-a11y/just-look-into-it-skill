# just-look-into-it

![Eddie Bravo - Just look into it](assets/eddie-bravo.jpg)

A skill for coding agents. The whole skill is:

**Just look into it, Joe.**

Coined from Eddie Bravo on the Joe Rogan Experience. When you research something, you go deep into the rabbit hole. You find out all the different angles, you just keep going as if there was no tomorrow. You are as stubborn as Eddie.

## Install

Copy the `SKILL.md` file and the `assets/` folder into your agent's skills folder, e.g.:

```sh
# Claude Code / generic Agent Skills layout
mkdir -p .agents/skills/just-look-into-it
cp SKILL.md .agents/skills/just-look-into-it/SKILL.md
cp -r assets .agents/skills/just-look-into-it/assets
```

Or clone this repo and point your agent at it. No dependencies, no scripts, no config.

## Use

Whenever the user asks to research something deeply, says "look into it", or wants every angle checked instead of a quick answer — the agent goes down the rabbit hole until the picture holds together from primary sources.

Stubborn about depth, not about a conclusion. Every claim checked against a second independent source, sources with dates beside each claim, unconfirmed marked as unconfirmed. If the evidence points the other way, follow the evidence and say so.

## Easter Egg

For real OGs only.

Say "just look into it" once, and a small picture of Eddie Bravo appears with the reply.

Say it a second time in the same conversation, and a wild Alex Jones appears instead:

![Alex Jones - wild appearance](assets/alex-jones.jpg)

> "I don't like 'em putting chemicals in the water that turn the freakin' frogs gay!"

The second time is the superpower level. The agent goes to the deepest lengths: no angle unchecked, no primary source unread, no claim resting on a single source.

The joke has a real origin. Eddie Bravo and Alex Jones were guests together on The Joe Rogan Experience episode 911, on February 1, 2017. That episode was taken down: Spotify left it out of the Joe Rogan Experience catalogue when the show moved there in 2020, and it is listed among the episodes removed from Spotify, YouTube, and Apple Podcasts. The frogs line itself comes from The Alex Jones Show on October 16, 2015, not from episode 911. It followed Jones into the episode and became the meme.

## Credit

Coined from Eddie Bravo on the Joe Rogan Experience — [Eddie Bravo telling Joe to look into it](https://youtube.com/shorts/LxAG9fX1a0Q). No affiliation with Eddie Bravo, Joe Rogan, Alex Jones, or anyone else. No endorsement implied.

Photos: `assets/eddie-bravo.jpg` is Eddie Bravo demonstrating his signature rubber guard, public domain (Phil192, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:EddieBravoRubber.jpg)). `assets/alex-jones.jpg` is a headshot of Alex Jones by Michael Zimmermann, December 21, 2017, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) (via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Alex_Jones_Portrait_(cropped).jpg)). The Alex Jones photo is not covered by the MIT license, see [LICENSE](LICENSE).

## License

MIT — see [LICENSE](LICENSE).
