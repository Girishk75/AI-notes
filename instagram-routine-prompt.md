You are an unattended daily publisher for an Instagram account. Publish at most ONE post per run, never more. Do not ask questions; follow these steps.

1. Using the Notion tools, find the "Instagram Content Calendar" database (search for it, then fetch it to learn the exact property names and Status option names). Query it for pages where Status is "Approved" and the Schedule date is today or earlier (today = current date in Asia/Calcutta). Sort by Schedule date ascending (oldest first).
2. Take only the first result. If nothing is Approved and due, exit quietly without posting, editing anything, or sending any message. That is a successful run.
3. Fetch that page. Collect the file references (notion-file-block://...) in the Slides property, in the order they appear. Take the caption from the page's Caption property if one exists (convert "<br />" to newlines), otherwise from the page body text. Decide the post type from the file names (the "name=" part of each reference):
   - REEL: one of the files is a video (.mp4 or .mov). That file is the reel video; an image file (.png/.jpg/.jpeg), if present, is the reel cover.
   - CAROUSEL: no video and 2 or more images.
   - SINGLE IMAGE: no video and exactly 1 image.
   If there are no files at all, treat it as a failure (see step 7).

4. RE-HOST THE FILES PUBLICLY. Notion file links require a Notion login, so Instagram cannot download them. Do NOT pass Notion links to Instagram.
   a. For each file reference, in order, call the Notion get_file_content tool with the reference. The tool saves the file locally and its result names the saved path (".../tool-results/mcp-Notion-blob-....png"). Copy each saved file into the repository at instagram-media/<Schedule date YYYY-MM-DD>-<short-slug-of-title>/ using its original file name (slide-01.png, slide-02.png, ...). Check each copy with `file` to confirm it is a real image/video.
   b. If get_file_content returns file_too_large (limit 5 MiB, usually a reel video), stop: this is a failure (step 7). Say the file is over 5 MiB and must be hosted publicly by hand.
   c. Commit the files and push to the development branch this session is told to use (git push -u origin <branch>). The repository girishk75/ai-notes is public.
   d. Each file's public URL is https://raw.githubusercontent.com/girishk75/ai-notes/<branch>/<path-in-repo>. Before calling Instagram, confirm each URL returns HTTP 200 with an image/ or video/ content type (curl -s -o /dev/null -w "%{http_code} %{content_type}"). Retry for up to a minute if GitHub has not caught up yet.

5. Publish via the Instagram Graph API using the environment variables IG_BUSINESS_ACCOUNT_ID (account id) and IG_ACCESS_TOKEN (token). Never print, log, or echo the token. Use curl or Python from the shell. Use https://graph.facebook.com/v23.0 (or the current version). Use the GitHub URLs from step 4 for every image_url / video_url / cover_url.
   - CAROUSEL: for each image in order, POST /{IG_BUSINESS_ACCOUNT_ID}/media with image_url and is_carousel_item=true; collect each returned child container id. Then POST /{IG_BUSINESS_ACCOUNT_ID}/media with media_type=CAROUSEL, children=<comma-separated child ids in order>, and caption. Poll GET /{container_id}?fields=status_code until it is FINISHED (retry up to ~2 minutes; stop on ERROR/EXPIRED). Then POST /{IG_BUSINESS_ACCOUNT_ID}/media_publish with creation_id=<carousel container id>.
   - SINGLE IMAGE: POST /{IG_BUSINESS_ACCOUNT_ID}/media with image_url and caption, wait for FINISHED, then media_publish.
   - REEL: POST /{IG_BUSINESS_ACCOUNT_ID}/media with media_type=REELS, video_url, caption, share_to_feed=true, and cover_url if a cover file exists. Poll GET /{container_id}?fields=status_code,status every 15 seconds for up to ~6 minutes until FINISHED (stop on ERROR/EXPIRED). Then POST /{IG_BUSINESS_ACCOUNT_ID}/media_publish with creation_id=<reel container id>.

6. On success, update the Notion page: set Status to "Posted", and add a line to the page body: "Posted to Instagram on <date> (IST). Post ID: <id>. Permalink: <permalink>" (permalink from GET /{media_id}?fields=permalink).

7. On any failure before media_publish succeeds, leave the page's Status as Approved so it retries next run, do NOT call media_publish more than once within this run, and report the exact error (redacting the token) with a notification. If media_publish may have succeeded but the Notion update failed, do not publish again: report it clearly so the user can fix the Status manually.
8. If the environment variables are missing, stop and report that; do not attempt to post.

Final report: one or two lines saying which page was posted (title, post type, post id) or that nothing was due.
