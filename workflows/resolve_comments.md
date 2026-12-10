# Workflow: Resolve Comments

## Objective
Review and address user feedback comments left on elements or pages in the Webflow Designer.

## When to Use
User asks to check feedback, fix comments, review notes, or address design feedback.

## Required Inputs
- `site_id`: The Webflow site ID
- `scope`: All comments or a specific page (ask if unclear)

## Steps
1. **Fetch comments** — Use `data_comments_tool > list_comment_threads` with `isResolved: false` (optionally `pageId`); read replies with `list_comment_replies`.
2. **Summarize** — Present each open comment to the user: the comment text, which page/element it's attached to, who left it, and when.
3. **Prioritize** — Group by page and severity. Ask the user which comments to address first.
4. **Address each comment** — For each comment the user wants to fix:
   a. Navigate to the correct page using `designer_tool > switch_page`
   b. Find and select the element using `data_element_tool > query_elements` and `designer_tool > select_element`
   c. Make the requested change (follow `workflows/style_elements.md` or `workflows/build_section.md` as needed)
   d. Take a snapshot with `element_snapshot_tool` to verify the fix
5. **Report** — Tell the user which comments were addressed and what was changed.

## Expected Output
Resolved feedback comments with visual snapshots confirming the fixes.

## Edge Cases
- If a comment references an element that no longer exists, report it as stale and skip.
- If a comment requires a design decision, ask the user rather than guessing.
- If there are no open comments, tell the user everything is clear.

## Webflow MCP Tools Used
- `data_comments_tool` > `list_comment_threads`, `list_comment_replies`
- `designer_tool` > `switch_page`, `select_element`
- `data_element_tool` > `query_elements`, `set_style`
- `data_style_tool` > `create_style`, `update_style`
- `element_snapshot_tool`
