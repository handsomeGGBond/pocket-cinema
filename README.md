# Pocket Cinema

A personal, noncommercial, browser-based player for an original animated series. It runs as a static site and supports mobile playback, chapter selection, sequential playback, and local resumption.

The site includes its encrypted media and program notes. The player retrieves only the selected episode and, near the end, the next episode when continuous playback is enabled. Media is protected using the browser's Web Crypto API. The viewing code is never sent to the server. The player stores only an episode number and playback position locally. The repository contains no viewing code.

The source for the website is in index.html. No build step, analytics, external playback service, or remote library is used. Viewing requires a separate invitation from the owner.
