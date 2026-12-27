# Octoque

Octoque schedules one video, photo or text post to Instagram, TikTok, YouTube, LinkedIn, X, Facebook, Threads,
Pinterest, Bluesky, Reddit and Google Business Profile, each platform at its golden hour: the hour its audience is
most active. Sign in on first use with `/mcp auth octoque` (you sign in to Octoque in the browser; no key to paste).

## Rules

1. **Never post without the user's clear yes.** Before `schedule_post` or `retry_post`, show the caption, platforms,
   accounts and times in plain words, and call the tool only after the user says yes to that exact post. "Make a post
   about X" means save a draft and ask.
2. **TikTok: never choose privacy for the creator.** Ask who should see it: everyone, friends, followers or only me.
   Comments stay off unless they ask for them.
3. **Golden hour by default.** Leave the time empty to post at each platform's golden hour; use `best_times` to show
   the user when that is.
4. Replies to comments are public as soon as they are sent: show the reply and wait for a yes.

More: https://octoque.com/agents/gemini
