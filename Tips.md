# Tips

## Tired of clickbait and low-quality content?

To summarize videos before opening them:
1. Go to `Player` > `Player buttons`, turn on `Enable Gemini button`, and enter your API key (click `About Gemini` to obtain API key). 
2. Next, navigate to `General` > `Hook buttons`, turn on `Override video download button` and `Queue manager`. 

When you click the three-dot menu and select `Download`, a custom menu will open featuring the `Summarize` button. You can summarize multiple videos simultaneously, then return to read all the summaries at once. Keep your API limits in mind.

---

## Channel search

On channel pages, tapping search asks for a query and runs native YouTube search scoped to that channel. The neutral `Search YouTube` button does normal YouTube search. Off-channel, search falls back to YouTube’s regular search UI.

There are two methods controlled with `Use WebView for channel search` setting:
1. Enabled: Channel search opens the mobile web channel search page.
2. Disabled: Channel search uses native YouTube search. This will show some irrelevant results.

## Loop video

There is a dedicated loop button in `RVX` > `Player` > `Player buttons`.

In the player:
- Tap once to set the start time.
- Tap again to set the end time and loop that segment.
- Tap a third time to clear the loop.
- Press and hold to copy the video URL with your custom start and end parameters. _This shareable link automatically loops the video segment, even if the recipient does not have the loop button enabled, provided they are using RVX version `v4.2.0-dev.1` or higher. For anyone not using RVX, the video will just play normally from the starting timestamp until the end._

## Overlay buttons

Starting from [v4.2.0-dev.1](https://github.com/anddea/revanced-patches/releases/tag/v4.2.0-dev.1), overlay buttons have adjustable `Max buttons in landscape` (default 5) and `Max buttons in portrait` (default 3) settings.

Swipe horizontally to reveal any buttons exceeding this limit.

## Slider settings

Slide to adjust. Tap and hold, or slide and hold, for precise adjustment. Tap the setting title, summary, or value to enter a value manually.

---

## Custom filters

Custom filters should be separated by newline.

### YouTube

> [!TIP]
> `live_viewer_leaderboard_chat_entry_point` - chat leaderboard (crown icon) in Shorts live (by [AkshayKanathur](https://github.com/AkshayKanathur)).
>
> <details>
> <summary>Screenshot</summary>
>
> ![1](https://github.com/user-attachments/assets/df2c0d56-1698-4541-bbad-f3db1f9c6b13)
> </details>

> [!TIP]
> `status_dot` - blue dots indicating new content in the Subscriptions tab.
>
> <details>
> <summary>Screenshot</summary>
>
> ![1](https://github.com/anddea/revanced-patches/assets/70171475/c65c107f-5a89-4abe-8b5f-7f9f1e23727c)
> </details>

More custom filters can be found in [kazimmt's wiki](https://kazimmt.github.io/troubleshoot/yt-custom-filters/) and Telegram groups: \
https://t.me/custom_filters_rvx \
https://t.me/custom_filters 