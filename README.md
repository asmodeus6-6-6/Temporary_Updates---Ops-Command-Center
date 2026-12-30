CITY PULSE V3  |  DPIB
Agent board and private Command Center

Publish only public/index.html. Keep this ZIP and the private folder off the public site.

SET UP THE TEAM BOARD

1. Keep a backup of your current site. Extract this ZIP on your computer.
2. In your existing hosting project, replace the current agent homepage with public/index.html. On GitHub Pages, put this file directly in the publishing folder as index.html. Commit the file and wait for deployment. Keep your existing site URL. Remove any old copies of the manager interface from the published site.
3. Open that URL in a private browser window. Check the sync indicator and compare a known record with your current board. If all updates have expired, select Expired or All updates. Check that no sign-in, add, edit or delete controls appear.
4. On the manager computer, open private/Manager.html in Chrome or Edge with internet access. Sign in using the Supabase manager account already approved for V2. If local files are blocked, use a separate access-controlled HTTPS location for managers. Keep the manager file and credentials private. Use Manager tools → Sign out after work.
5. Confirm that the same records appear in both views. For phones, share the agent site URL. Some phone file viewers block scripts.

This is an upgrade for the existing V2 database. The two live pages already use its public project settings. No build, new database or repeat SQL setup is needed if V2 is working. Records stored only in an old browser’s local mode do not transfer automatically.

ACCESS AND DATA

The agent page has no sign-in or link to the Command Center. The existing V2 database allows anonymous reads of shared fields. Anyone with the public project settings can read them. Treat public fields as visible outside your team. Do not include personal details, order IDs, credentials, private emails or internal-only information in city descriptions or ZTP guidance. For staff-only reads, your database must also require viewer authentication.

The manager page uses Supabase Auth and checks ops_is_manager. The existing ops_change function enforces write access. A user created in Supabase Auth also needs the V2 manager assignment. Keep the service-role key out of all HTML files. If the session expires, sign in again.

USING CITY PULSE

• Choose a status tile to filter the feed and map. The initial view prioritises active updates, then upcoming updates, then history. Expiry changes the displayed status and keeps the record available for review.
• Search by city, area or tag. Use Filter for categories. Select a marker to see its updates, or use a card’s pin to locate it. Fit cities restores the filtered map. Updates opens a list view. The shield opens ZTP briefings.
• Open the palette for Midnight, Nebula, Rainforest, Daylight or Live. Live changes colours at 6 am, 11 am, 5 pm and 8 pm IST. Motion can be paused.
• The visible board checks for changes every 30 seconds. Use the refresh icon after a change. If sync fails, check your connection and verify the latest details before sharing.
• Map locations and boundaries are approximate. An unmapped city stays in the feed. Use a custom pin in the editor if needed. The optional Districts layer is loaded online from udit-001/india-maps-data on GitHub. The base map is embedded and uses Natural Earth data.

MANAGING UPDATES

• Select Add update. Paste an email or import a supported text, HTML or EML file. Choose Extract & review. Check names, dates, IST times, affected areas, SOP, tags and category before publishing. Complex emails and tables need manual review.
• Group cities with commas only when they share the same instructions and time window. Create separate records for different schedules. A blank end time leaves an update open until it is changed.
• Select View SOP to edit. For expired records, open Manager tools → Review expired. Click the bin for the relevant record and confirm Delete permanently. Deletion removes the whole shared record, including all cities grouped in it. To keep the others, edit the list instead. Existing backups and shared messages are separate.
• Use Manager tools for a JSON backup or a CSV export. Store these privately. Use ZTP tracker to manage briefings.
• If a record changed while you were editing, refresh and reopen it before saving again.

WHATSAPP

Copy places a formatted message on the clipboard. Paste it in WhatsApp and review the city, status and times before sending. Asterisks mark bold text and underscores mark italics.

Poster creates one portrait PNG per update at 2160 × 3840 pixels with an Abhijith watermark. Long text shrinks to fit. If the poster is too dense, use Copy for the full message. Choose Copy image, Save PNG or Share. If the browser blocks sharing or clipboard access, attach the downloaded file manually. To preserve the original resolution, attach the PNG as a document.

The separate preview is for training. It uses twelve sample updates and has no live project settings. Keep it separate from the agent homepage.
