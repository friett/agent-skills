# Applications

Business apps, internal tools, admin panels and dashboards. Intended result: a quiet tool for daily use. Fast for experts, clear at first use.

## Principles

1. **Task first.** One task per screen, main action always in the same place.
2. **Speed.** Every action within a few keystrokes, immediate response.
3. **Calm.** White space between groups, details on request.
4. **Predictability.** Same pattern for the same action on every screen.

## Interaction

- **Command palette** (`⌘K`, `Ctrl+K`): navigation, search and actions in one place. Recent items first
- **Shortcuts:** one key for frequent actions, visible in menus and tooltips, full list under `?`
- **Inline editing:** click on a value, change, automatic save. No separate edit page
- **Creation in context:** new item in the list itself
- **Undo over confirmation.** Confirmation only for permanent or external actions
- **Details:** side panel next to the list, context preserved
- **Feedback:** short message near the action, no blocking popups

## Look

| Element | Result |
|---|---|
| Colour | Black, white, grey. One brand colour for the main action and the active item |
| Status | Short word plus icon, readable without colour |
| Titles | Small, tight sans serif. No display type |
| Navigation | Narrow sidebar with icons and names, collapsible |
| Lists | One line per item, aligned columns, key fields only, filters above |
| Explanation | Tooltip behind an info icon, no help paragraphs |
| Motion | Almost none. Short transitions for cause and effect, no scroll effects |

## States

- **Empty:** name of the missing item and one action
- **Loading:** outline of the content, no jumps
- **Error:** cause, solution, input preserved

## AI-native

Default for a new application: usable by a person and by an agent.

- **Headless core:** every action of a button as an API, the interface as one client of it
- **MCP server:** same actions, data and permissions as the interface, no gaps
- **Few tools, rich parameters:** one `read` with type, filter and fields, one `change` with a list of operations, over one tool per button
- **Clear answers:** short results with IDs, errors with the solution
- **Safety:** preview or confirmation for permanent and external actions, `Undo` where possible

## Phone

- Bottom bar with the main sections
- Search button in place of `⌘K`, visible actions in place of hover
- List and detail as separate screens, same data and actions

## Final check

- Main task possible without mouse
- Main task possible on a phone
- Main task possible for an agent through MCP
- No dead ends, no unexplained icon
- Nothing on the screen without use for the task
