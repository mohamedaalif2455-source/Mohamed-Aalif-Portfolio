Portfolio performance optimization

Changes made without redesigning the page:
- Extracted embedded Base64 media (project images, logos, and fonts) into cacheable files under assets/.
- Moved the large inline project-data/interaction script into app.js so the browser can cache it separately.
- Added decoding="async" hints to static images. Existing project-grid lazy loading is preserved.

Deployment: upload the contents of this folder to the same hosting location, keeping index.html, app.js, and assets/ together. Do not upload only index.html.

Please test the deployed site on desktop and mobile, especially the project filters, project modal, and contact form. Keep the original ZIP as a backup.
