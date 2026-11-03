> [!NOTE]
> I've scrapped the project. Please don't ask me to build another bridge bot because I will just not unless I need one myself.

<h1 align="center">
  <img width="120" height="120" src="./images/icon.webp">
  <br>
  Shinobu
</h1>

<p align="center">
  Converse from anywhere, anytime.
</p>

## Why build Shinobu?
I was the lead developer behind Unifier, another open-source bridge bot. I discontinued it a while
back because of burnout and didn't really intend to build another bridge after that.

But right after discontinuing Unifier, people suddenly needed reliable bridges from Discord more
than ever due to recent events. While I didn't want to get back into working on bridges at first,
it quickly became clear to me that this was too big of an issue to keep ignoring.

But I didn't want to revive Unifier. Its codebase is a mess. Trying to re-engineer it would be
more of a hassle, and all previous attempts just further contributed to burnout. Working on it was
simply unsustainable for me, even if it would've been best in the long run once I got the rewrite
done and over with.

So I'm starting from a clean state and building a new bridge that better adapts to today's needs,
that's also flexible and ready for the demands of tomorrow.

## Is Shinobu production-ready?
No (with an asterisk).

Shinobu is still in early alpha and many features are missing or incomplete. However, it has been
tested in some communities and it has shown to be reliable enough for day-to-day bridging.

You can use Shinobu if you want, but please note support may be limited. Use at your own risk.

## Todo
- [X] Shinobu Runtime (core, secrets manager, debug tools, etc)
- [X] Basic Discord cross-server bridge (v0.1)
- [X] Fluxer support (v0.2)
- [X] Stoat (formerly Revolt) support (v0.2)
- [X] Bridge cache backup and restore (v0.2)
- [X] Moderation & customization tools (v0.3/v1)
- [ ] Move development to bugfix and dev branches (v1)

### And the stuff reserved for later
- [ ] Spacebar support
- [ ] Matrix support (maybe?)

## Attribution
This is just a rough list of attributions, I'll do a proper one as I work on the project.
- Stole code from https://github.com/UnifierHQ/unifier (mainly my own code)
