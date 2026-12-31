# Mobile web apps

Small apps for a few people, on the home screen, for one thumb. Intended result: the needed thing at once, photos and icons instead of explanation.

## Principles

1. **One main thing.** First screen: one large element for the reason to open the app. Everything else one tap away.
2. **Icon plus word** for main actions, destinations and sheets. Icon alone for common meanings, such as back, search and add.
3. **Content as the colour.** Neutral page, white surfaces, near-black action, red for delete.
4. **Immediate response.** Change visible at once, save in the background, message and restored state after a failure.
5. **Context preserved.** Details as a card over the page, same scroll position after closing.

## Look

| Element | Result |
|---|---|
| Column | About 440 px, 20 px side padding, 24 px between groups, safe areas |
| Type | System sans serif. Page title 34 px bold, section 20 px bold, body 17 px, input at least 16 px |
| Corners | Hero photo 24 px, tiles and rows 16 to 18 px, main action round |
| Light | Page `#f7f7f7`, surface `#ffffff`, text and action `#171717`, quiet text `#6b6b6b` |
| Dark | Page `#121212`, surface `#212121`, text and action `#f3f3f3`, quiet text `#a1a1a1` |
| More content | Soft fade at the edge, next item partly visible |

## Layout

- **Header:** title on the left, up to three icon buttons on the right
- **Bottom bar:** up to four destinations with one short word each, hidden on scroll down
- **Lists:** rows of 44 px, few cards, ticked item in its place
- **New item:** empty row at the end of the list, within thumb reach, keyboard open for the next one
- **Search and filters:** fixed at the top, chips for categories with content, same component on every screen
- **Tablet, from 768 px:** same app, wider column, reference next to action

## Touch

- **Direct:** page, card and sheet under the finger, next page visible during the swipe, resistance at the end
- **Familiar:** pull down to close, swipe left to delete, hold to drag, left edge free for the back gesture
- **Visible alternative** for every gesture, such as a button or a menu item
- **Reversible:** `Undo` in the message after a delete, question before the loss of many items
- **Confirmed choice:** short check, then the item in its new place with a brief highlight
- **Smooth:** movement through `transform` and `opacity`, about 200 to 400 ms, reduced motion respected
- **Keyboard** after a tap on a field, not on opening a sheet

## Words

- Result on the button: `Save recipe` over `Save`
- Neutral messages with the fact: `Friday filled in`, no cheering
- Empty screen: content to expect and first step
- `aria-label` with the exact action on icon buttons

## Platform

- **Home screen:** manifest with `display: standalone`, icons of 192 and 512 px, `apple-touch-icon` of 180 px
- **Login on iPhone:** separate storage for the installed app, so a 6-digit code next to the link in the email
- **Notifications on iPhone:** after installation, over HTTPS and after a tap
- **AI-native:** every action also through an API and MCP, see [app.md](app.md)
- **Also useful:** Wake Lock for long tasks, small images from the server, live synchronisation, filters in the address

## Signs of AI or weak design

- Row of unexplained icon buttons
- Hard cut at the edge of a scroll area
- Abrupt jump to a new page for a small choice
- Success message for something already visible
- Empty filter, tab or category

## Final check

- Every screen at 375 x 812 and 1180 x 820, light and dark, with long names
- Main action within thumb reach
- One more element removed
- Test with copied data
