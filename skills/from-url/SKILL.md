---
name: from-url
description: Make a carousel starting from an article or blog link. Use when the user shares a URL and wants it turned into a carousel or swipe post.
---

# Story-to-Carousel: from-url

1. **Read the link** with the web fetch tool available in this session.
   - Paywalled, blocked or unreadable: say so and ask the user to paste the text. Do not guess what the article says.
2. **Note the source**: title, author or site, and link, so the caption can credit it.
3. **Remind the user** that the carousel will summarise someone else's work in original words, with credit.
4. **Continue with the full `make` flow** of this plugin (`/story-to-carousel:make`), starting at the core-message step, using the article text as the source. Keep all of its rules: checkpoints, slide limits, no posting, summary with links.
