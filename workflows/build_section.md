# Workflow: Build Section

## Objective
Build a complete section (hero, features, testimonials, CTA, footer, etc.) on the current page using Webflow elements and styles.

## When to Use
User asks to add a section, build a layout, create a component group, or add content blocks to a page.

## Required Inputs
- `section_type`: What kind of section (hero, features, pricing, CTA, footer, etc.)
- `content`: Text, images, or data to populate the section (ask if not provided)
- `site_id`: The Webflow site ID

## Steps
1. **Plan the element tree** — Before calling any tools, plan the full element hierarchy on paper. `data_element_builder` accepts nested `children` at any depth, but build big sections in a few calls (outer structure, then each block) so a failure is easy to localise. Plan which elements are parents and which are children.
2. **Create styles first** — Use `data_style_tool > create_style` for every class you'll need BEFORE building elements. Webflow requires styles to exist before they can be applied. Always use longhand CSS properties (margin-top, not margin). See the Style Rules section for details.
3. **Build the outer structure** — Use `data_element_builder` to create the Section > Container > content wrapper. Capture the returned element IDs.
4. **Build inner content** — Use `data_element_builder` again to add children inside the elements you just created. Reference parent elements by ID. Repeat until the full tree is built.
5. **Apply styles** — If styles weren't applied during creation, use `data_element_tool > set_style` on each element. For combo classes, pass multiple style names.
6. **Set content** — For text elements, set the text during creation (`set_text`). For images, use `set_image_asset` (in the builder schema or `data_element_tool > set_image_asset`) with a valid asset ID from `data_assets_tool > list_assets`. For links, use `data_element_tool > set_link`.
7. **Snapshot and verify** — Use `element_snapshot_tool` on the section to visually confirm. Show the user. Fix any issues.

## Expected Output
A fully styled, content-populated section visible on the current page.

## Edge Cases
- For very large trees, split into several `data_element_builder` calls: outer layers first, then nest children into the returned IDs.
- If a style already exists, reuse it instead of creating a duplicate. Check with `data_style_tool > get_styles` first.
- If an image asset doesn't exist, ask the user to upload it or provide a URL. Use `get_asset_preview` (by asset ID) to verify the image before applying.
- After creating elements, they are NOT automatically selected. Use `designer_tool > select_element`, or address them by the returned ID in `data_element_tool`.

## Webflow MCP Tools Used
- `data_style_tool` > `create_style`, `get_styles`, `update_style`
- `data_element_builder`
- `data_element_tool` > `set_style`, `set_image_asset`, `set_link`
- `designer_tool` > `select_element`
- `element_snapshot_tool`
- `data_assets_tool` > `list_assets`
- `get_asset_preview`
