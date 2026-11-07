# Openfolio article-reader image update

This update is limited to the frontend. It does not change the FastAPI backend, deployment settings, feed URLs, Discover, subscriptions, search behavior, or the theme system.

## What changed
- RSS/Atom parsing now looks for `media:thumbnail`, `media:content`, image enclosures, and images embedded in feed descriptions.
- When an article opens, the reader checks Open Graph/Twitter image metadata and article HTML for an image if the feed did not provide one.
- The article reader displays a responsive hero image above the article heading. If no usable image is found or the image fails to load, the existing decorative artwork remains as a fallback.
- Discovered image URLs are stored with the article in the existing browser article cache.

## Apply and test
1. Replace your local project with this updated project, or copy the changed files `frontend/src/App.jsx` and `frontend/src/App.css` into your current project.
2. In `frontend`, run `npm run build`.
3. Start the app and open a NASA/JPL article and an article from another publisher.
4. Confirm the image appears above the title. Articles without a usable image should continue to show the decorative fallback.

Images are publisher-hosted, so some sites may block hotlinking or provide no image. In those cases the fallback is expected. No image proxy or backend change was added.
