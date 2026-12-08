# Story-to-Carousel

An article, link or idea in; a swipeable carousel, caption and hashtags out.

**For:** creators, students, marketers, consultants and teachers.

## What it does
- Reads a link, pasted text or just an idea and finds the one core message.
- Plans the slides: a hook, 5 to 8 content slides and a call to action.
- Writes tight slide copy (hook under 10 words, about 25 words per slide).
- Builds the design in Canva, in your brand colours if you give them.
- Writes the caption and hashtags.
- Saves it to a Notion content tracker and can add a posting reminder to your Calendar.

It never posts for you. It only prepares the content.

## Skills
| Skill | What it does |
|---|---|
| `/story-to-carousel:make` | Full flow from text or an idea |
| `/story-to-carousel:from-url` | Start from an article link |
| `/story-to-carousel:caption-only` | Caption and hashtags, no design |
| `/story-to-carousel:repurpose` | Turn a carousel into a text post |

## Apps it uses
| App | Needed? | Used for |
|---|---|---|
| Canva | Needed for the design | Carousel slides |
| Notion | Optional | Content tracker |
| Google Calendar | Optional | Posting reminder |

You sign in to each app yourself. This plugin never sees your passwords. Without Canva, you still get the slide copy, caption and a design brief.

## Connecting Google Calendar
Google Calendar is not bundled in this plugin, because Google's calendar server only accepts sign-ins through apps it already knows. Use Claude's own Google Calendar connector instead:
- **claude.ai or Cowork:** Settings → Connectors → Google Calendar → Connect, and allow it to see and edit your events.
- **Claude Code:** connectors added in your claude.ai account appear automatically (run `/mcp` to check).

Without a Calendar connection, the plugin gives you an `.ics` file to import into any calendar app.

## Install
**Claude Code**
```
/plugin marketplace add Manshi-12/story-to-carousel
/plugin install story-to-carousel@manshi-story-to-carousel
```

**claude.ai, Claude desktop or Cowork:** open **Customize → Plugins → Add → Add marketplace**, enter `Manshi-12/story-to-carousel`, then add **story-to-carousel**.

Then connect the apps listed above when Claude asks.

**Local testing (developers)**
```
claude --plugin-dir ./story-to-carousel
```

## Example
`/story-to-carousel:make 5 lessons from my first hackathon, for LinkedIn`. You approve the core message, outline and copy, then get a Canva carousel, a caption with hashtags, and a tracker row.

## Limits
- Platform sizes live in `skills/make/platforms.md`. Check them against each platform's current guidance.
- Some Canva features depend on your Canva plan.
- When you summarise someone else's article, credit them and keep the wording original.

## Support
Open an issue in this repository: https://github.com/Manshi-12/story-to-carousel/issues

## Privacy
See [PRIVACY.md](PRIVACY.md).
