# Living Word Baptist Church

A single-file church website for Greater Lagro, Quezon City. Double-click `index.html` to open it. Its styles, scripts, church seal, and illustrated Bible photograph are embedded. No installation, build command, or paid service is required.

## Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | The complete website and its editable church settings. |
| `assets/media/` | Optional church video and future photos. |
| `.nojekyll` | Tells GitHub Pages to serve the uploaded files directly. |
| `README.md` | Editing and publishing instructions. |

## Fill in church details

1. Open `index.html` in VS Code or a plain-text editor. Search for **CHURCH SETTINGS** near the top.
2. Replace each quoted value beginning with `[PLACEHOLDER]` with the real information. For example, once Sunday School is confirmed, change the value of `school` to its actual time. Preserve the surrounding quotation marks and commas. Leave unknown values in place to keep the public-facing fallback.
3. Confirm the address from the banner. Update `address` and the matching fallback in the HTML address element for visitors with scripts disabled. The Google Maps button searches for that address. To direct visitors to an exact pin, paste the church’s Google Maps share link into `mapsPin`.
4. Enter the in-person worship, Sunday School, and prayer meeting schedules. The banner labels its Sunday 9 AM and Wednesday 6 PM times as **online services**. Confirm current times with the church before listing them. Each schedule setting updates both the service card and the footer.
5. Fill in the pastor, history, missionary churches, dress, parking, children’s arrangements, public phone, and public email as details become available. The phone and email become clickable automatically. The form prepares a draft the visitor can copy to Facebook or open in an email app. The visitor sends it there.
6. To change a headline or paragraph, find its current wording in the file, edit the words between the HTML tags, save, and refresh your browser. The long embedded image lines can be left alone.

## Add the church video later

1. Choose a short, compressed landscape MP4 clip that the church has permission to share.
2. Put it in `assets/media/welcome.mp4` alongside the existing media README. On GitHub, open the `assets/media` folder, choose **Add file → Upload files**, upload the MP4, and commit.
3. Set the `video` value in the settings to `assets/media/welcome.mp4`. An HTTPS URL to a playable MP4 works too. A Facebook post link opens a page and cannot be used as an MP4 source.
4. Save and preview. The clip plays muted behind the welcome text and includes a pause button. The embedded still appears while the clip loads or if playback fails. Visitors with reduced-motion or supported data-saving preferences can choose to start the clip themselves.
