# Check generated media before you deliver it

## Label every reference by its role

- List every reference file you will use and write one role for each, such as face only or environment only or outfit only or product only or motion only.

- Pass only that role into the prompt for that reference and keep a face reference from setting the environment and an environment reference from setting the face.

- When the user corrects a role, rewrite the role list before you generate again and read the list back in your reply so the correction is visible.

- When two references conflict, ask the user which one governs that element instead of blending them silently.

## Describe the start frame and the end frame

- Write the start frame and the end frame in plain words before you generate, including framing, camera distance and subject position for each.

- State the camera move as a change from the start frame to the end frame, such as from ultra wide to close up for a push in.

- Keep skin tone separate from the environment in both descriptions by naming the skin tone and the environment palette as different values.

- Keep the figure, the outfit and the product identical to the last version the user accepted unless the user asked for a change, and name the accepted version you are matching.

## Check the file and its frames before you claim delivery

- Open the output file with `muse.read` before you tell the user it is delivered and confirm the path, the size and the duration are real.

- If the file does not exist, say it does not exist and rebuild it instead of claiming delivery.

- Extract the first frame and the last frame and compare them with the start frame and the end frame you wrote, and check the camera direction, the figure, the skin tone and the orientation of any phone or object the user named.

- Compare the skin tone in the frames with the locked reference and regenerate or fix the result before delivery when the skin has taken on the colour of the environment.

- Check the actual duration against the requested duration and state the real duration and the single clip limit when they differ, and offer the stitching route for a longer result.

- Measure the ending of the clip when the user raised the ending sound, and report what you measured instead of asking the user to check it.

## Present only what you verified

- Report only the checks you actually ran and name the frames or measurements behind each claim.

- List the items you could not verify, such as audio, lip sync or motion continuity, and leave them for the user to judge.

- When a check fails, describe the failure and the fix you will try instead of delivering the failed version as if it were right.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build a still or a few seconds preview for the user to confirm before you render a full video when the product, the face or the framing must stay exact.

- Use the previous accepted version as the starting point for the next iteration instead of generating from scratch when only one element needs to change.

- Offer a code built version from the user photo when generation keeps redrawing the product differently from the photo.
