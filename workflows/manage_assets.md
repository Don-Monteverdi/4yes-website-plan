# Workflow: Manage Assets

## Objective
Upload, organize, and apply image and file assets to the Webflow site.

## When to Use
User asks to add images, organize media, update image alt text, or manage files.

## Required Inputs
- `action`: What to do (list, organize, update, apply)
- `site_id`: The Webflow site ID

## Steps
1. **List current assets** — Use `data_assets_tool > list_assets` (and `list_asset_folders`) to see what exists; pass `folder_id` to narrow to one folder.
2. **Organize** — If needed, create folders with `data_assets_tool > create_asset_folder` (folders cannot be deleted through the API: confirm with the user first). Move assets with `data_assets_tool > update_asset` and pass `folder_id`.
3. **Update metadata** — Use `data_assets_tool > update_asset` to set alt text, rename, or reorganize assets.
4. **Apply to elements** — Use `data_element_tool > set_image_asset` on Image elements, passing a valid asset_id.
5. **Preview** — Use `get_asset_preview` (by asset ID) to check the image before applying. Image files up to 2 MB only.

## Expected Output
Organized assets with proper alt text, applied to the correct elements.

## Edge Cases
- If an image URL is provided but not yet an asset, upload it with `asset_tool > upload_image_by_url` (public URLs only); otherwise ask the user to upload it in the Webflow Dashboard.
- Always set alt text on images for accessibility and SEO.
- If listing all assets returns too much data, page with `limit`/`offset` or narrow with `folder_id`.

## Webflow MCP Tools Used
- `data_assets_tool` > `list_assets`, `list_asset_folders`, `create_asset_folder`, `update_asset`
- `asset_tool` > `upload_image_by_url`
- `data_element_tool` > `set_image_asset`
- `get_asset_preview`
