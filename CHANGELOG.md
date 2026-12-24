# Changelog

What changed in each release of **PublishKit**, the desktop app for writing,
queuing and publishing blog posts.

The public version of this page — with the download for each release — lives at
<https://mayorana.ch/en/apps/publishkit/releases>. It is generated from this
file by `scripts/changelog_to_json.py`, so this file is the only place a
release note is written.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each heading is dated on the day its tag was pushed. Releases that carried only
build or packaging work say so rather than being hidden: the version numbers a
user sees in the update prompt should all be accounted for.

## [0.1.71] - 2026-12-24

### Changed

- Build and packaging only — no user-visible change.

## [0.1.70] - 2026-12-15

### Changed

- Build and packaging only — no user-visible change.

## [0.1.69] - 2026-12-14

### Changed

- The MCP window now adds PublishKit to Cursor and Hermes too, beside ChatGPT
  (through Codex), Claude and Claude Code, and says why Grok Bot can't reach
  it: Grok Bot runs on a computer of its own in the cloud. VS Code is no
  longer listed.

## [0.1.68] - 2026-11-24

### Changed

- The MCP window now connects PublishKit for you. For Claude Desktop, Claude
  Code, Codex and VS Code it shows whether PublishKit is installed there and
  running, with Install, Update and Uninstall buttons, and a Test that starts
  the server and counts its tools. Before, you copied commands and edited
  Claude's config file yourself; those steps are still there, under By hand.
- Claude Desktop undoes a change made to its settings while it is open:
  PublishKit waits for you to quit it, then installs.

## [0.1.67] - 2026-11-17

### Changed

- Build and packaging only — no user-visible change.

## [0.1.66] - 2026-11-16

### Changed

- Build and packaging only — no user-visible change.

## [0.1.65] - 2026-11-16

### Added

- PublishKit is now also published as an .msi for IT departments, to deploy with
  Intune, Group Policy or SCCM: `msiexec /i publishkit.msi ALLUSERS=1 /qn`
  installs it for every user. Double-clicked, it installs for you alone with no
  admin prompt, and it replaces an install made with the setup .exe.
- IT departments can manage PublishKit on Windows with Group Policy or Intune:
  turn off the update check, self-update or usage statistics, and set
  the licence number for every user, under
  `HKLM\SOFTWARE\Policies\Mayorana\PublishKit`.

### Fixed

- On Windows, PublishKit no longer opens a black command window next to its
  own, and closing that window no longer quits the app.
- Installing over an existing PublishKit on Windows no longer gets stuck on
  "Setup was unable to automatically close all applications". Setup now
  closes PublishKit and its helper processes itself before replacing it.

## [0.1.64] - 2026-11-16

### Fixed

- On Windows, opening a post's picture or video from its preview works when
  the file's name holds `&`. The name used to go through the command prompt,
  which read what came after `&` as another command to run.

## [0.1.63] - 2026-11-14

### Changed

- A video or post you make for an idea planned on the calendar now remembers
  that idea, so a weekly goal in MiniCRM that pointed at the plan follows it
  to what you made.

## [0.1.62] - 2026-11-10

### Fixed

- When api0 or your model can't be reached, the error gives the full cause and
  says whether it was a timeout, a proxy, a certificate or a name that couldn't
  be resolved.

## [0.1.61] - 2026-11-10

### Fixed

- An open region no longer reads "unavailable" when its price couldn't be
  fetched. It stays selectable and says "price unknown".

## [0.1.60] - 2026-11-10

### Added

- Region buttons now have a disabled state for regions that are coming soon.
  These buttons are grayed out and unclickable, with a tooltip indicating that
  the region is not yet available.

## [0.1.59] - 2026-11-06

### Added

- On the Calendar, drag a post or a recording to another day to move it: the
  card follows the pointer and the day it will land on is outlined. Or hover
  it and click ✎ (or right-click it) to type the new date and time. A
  published post gets the new date in its file; a scheduled one is planned for
  then. A scheduled blog draft can't be moved into the past, where it would be
  published right away.

### Changed

- Deploy now asks first, in a small dialog of its own: which site folder goes
  online, the exact command it runs (once, now, on this computer) and whether
  it also runs by itself after each publish, with a switch for that right
  there. With no command set yet, the dialog asks for one, with examples such
  as git push or vercel --prod, instead of opening the whole Settings window.
  Everything else is a click away under All settings….

## [0.1.58] - 2026-11-04

### Changed

- The header has no gear any more: the flag already opens Settings, so the
  gear beside it was a second button for the same window.

### Fixed

- Esc closes Settings.

## [0.1.57] - 2026-11-03

### Fixed

- Repurpose a recording no longer stops with "the model's reply wasn't the JSON
  asked for" when the model sends a caption, slide or post in a slightly
  different shape than asked, such as a caption with its hashtags listed
  separately. The text is now read as meant and your drafts are queued as
  usual.

## [0.1.56] - 2026-11-03

### Changed

- Build and packaging only — no user-visible change.

## [0.1.55] - 2026-11-02

### Fixed

- The application now correctly handles file paths in test environments,
  ensuring compatibility across different operating systems. This fix prevents
  potential issues when running tests on Windows.

## [0.1.54] - 2026-11-02

### Changed

- Build and packaging only — no user-visible change.

## [0.1.53] - 2026-11-02

### Changed

- Build and packaging only — no user-visible change.

## [0.1.52] - 2026-11-02

### Changed

- Build and packaging only — no user-visible change.

## [0.1.51] - 2026-11-02

### Changed

- The "Use PublishKit from Claude or Codex" window now looks and reads the same
  as in the other Mayorana apps, with a copy button on every step, and Escape
  closes it.
- Add media…, Image… and Repurpose's Choose… now open a picker of what your
  other apps made instead of Finder: PolishCast clips and videos, TrackCut
  recordings, pictures you used before, the best fits first. Clips come first
  for TikTok and Instagram, and anything sharing words with the post rises to
  the top. Choosing a recording to repurpose fills in its subtitles too when
  PolishCast made them. The disk is still there, one link at the bottom, and
  hovering a file shows where it lives.

## [0.1.50] - 2026-11-02

### Changed

- Build and packaging only — no user-visible change.

## [0.1.49] - 2026-11-01

### Changed

- Build and packaging only — no user-visible change.

## [0.1.48] - 2026-11-01

### Added

- The visual appearance of the panel resizer has been enhanced, making it easier
  to interact with and more visually appealing.

## [0.1.47] - 2026-11-01

### Added

- Install & restart, on the banner that says a new version is out: one click
  downloads it, checks it, puts it in place of the version you have and opens it
  again, on macOS, Windows and Linux. No disk image to open, drag and throw
  away, no setup to click through. If an update can't finish, PublishKit says
  why the next time it opens. Where it can't replace itself (an app in a folder
  you can't change), the banner offers the download instead.

## [0.1.46] - 2026-11-01

### Changed

- PublishKit now wears the warm amber of its icon instead of violet, in both
  the dark and the light theme, so the window and the icon in your dock look
  like the same app. Buttons, the selected post and links keep text easy to
  read against the new colours.

## [0.1.45] - 2026-11-01

### Changed

- Build and packaging only — no user-visible change.

## [0.1.44] - 2026-11-01

### Changed

- Using PublishKit from Claude, Codex, or another agent now takes less of the
  agent's context on every message, including ones that have nothing to do with
  PublishKit. This makes the agent more efficient and responsive.

## [0.1.43] - 2026-11-01

### Added

- Library tab: every video, audio recording and picture from PolishCast and
  TrackCut, with your posts, in one searchable list shared by all three apps.
  Each shows where it stands (recording, polishing, ready, queued, posted or
  published), its files and the drafts it went into. Set a status or tags by
  hand, play a file, show it in its folder, or open it in the app that made
  it. Drop videos, audio or pictures on the list to add them; they stay where
  they are, nothing is copied.
- The calendar also shows PolishCast takes and TrackCut recordings on the day
  they last moved, coloured by where they stand. A click opens them in their
  app.
- A video attached to a draft shows as queued in the library, and as posted
  once its post goes out, in PolishCast and TrackCut too.
- Plan ahead in the library: Plan… puts a video, audio or post you mean to
  make on the calendar, with its outline or script. Once it is made, Claude
  can hand the idea and its notes over to the take, recording or post.
- Claude can now use the media library too: search it, read the calendar of
  any week, plan an idea, and set an item's status, tags or notes. The same
  in PolishCast, TrackCut and PublishKit.
- When Claude marks a LinkedIn, X, Instagram or TikTok post as posted, it can
  keep the post's address. The library then has an Online button for it, as
  it does for published blog posts.
- Post now, on a LinkedIn, X, Instagram or TikTok draft: copies its text,
  opens the network in your browser and shows the photo or video to drag in,
  selected in its folder. Mark as posted can keep the post's address.
- When a social draft's planned time comes, PublishKit says so, in the app and
  in a notification, since it doesn't post for you.
- Claude can post a draft for you in Chrome, in your own session: it fills in
  the text and attaches the files, then waits for your yes before posting,
  and records the post with its address.

### Changed

- Using PublishKit from Claude, Codex or another agent takes less of the agent's
  context on every message, including ones that have nothing to do with
  PublishKit: its instructions are a few lines, and what a setting every tool
  takes means is said once rather than in each tool.

## [0.1.42] - 2026-10-31

### Added

- A video sent from PolishCast opens Repurpose by itself, with the recording and
  its captions already filled in.

## [0.1.41] - 2026-10-31

### Added

- Instagram and TikTok tabs, beside LinkedIn and X. Write a caption, attach
  its photos or video, and the preview shows them first, cropped the way each
  feed shows them (4:5 on Instagram, 9:16 on TikTok). An Instagram carousel
  can mix photos and videos. PublishKit tells you when a post has no media
  yet, when a link in a caption won't be clickable, and when an Instagram
  caption has more than 5 hashtags, Instagram's limit since the end of 2025.
  As with LinkedIn and X, you post it yourself and mark it as posted.
- A post's preview says when an image isn't the size or shape its network
  recommends: a tall photo Instagram will crop, a landscape one on TikTok, a
  small one that will look soft. Only a note: nothing stops you posting it.
- No website? "Just social posts" on the first screen keeps your LinkedIn,
  X, Instagram and TikTok posts in a folder of their own (Documents/PublishKit,
  or one you pick), with no Blog or Board tab and none of a website's
  settings.
- Settings → Tabs: turn the blog on or off for a folder, and hide the
  networks you don't post on. Their posts stay in the folder.
- Claude can now queue Instagram and TikTok posts too, and knows when a
  folder holds social posts only.
- Repurpose, in the top bar: pick a finished PolishCast video or TrackCut
  recording and its transcript, and PublishKit writes 3 to 8 short clips as
  TikTok drafts, each saying where to cut it and what to put on screen, an
  Instagram carousel with its slides, a LinkedIn and an X post, and a blog
  draft or outline in your site's voice. Subtitles (.srt or .vtt) give each
  clip its start and end; a transcript beside the recording by the same name
  is picked up by itself. Every text fits its network's length and hashtag
  limits, and everything waits as a draft for you to edit or delete. A
  repurposed draft shows the recording it came from, the clip's times and
  the carousel's slides, ready to copy. Claude can repurpose a recording
  too.
- A video sent from PolishCast opens Repurpose by itself, with the recording
  and its captions already filled in.

### Changed

- When you use PublishKit from Claude, Codex or another agent, the agent now
  reads the PublishKit skill first if you have it installed, so it follows the
  skill's rules on what needs your yes and lays out its answers the way the
  skill describes.

## [0.1.40] - 2026-10-31

### Changed

- PublishKit's answers to Claude and other agents are shorter, so a long
  session spends fewer tokens: empty fields are left out and nothing is
  padded with spacing.
- Listing posts now gives every draft but only the 10 newest published
  posts per language, without their descriptions, and says how many
  older ones there are. A site with a long archive no longer fills an
  agent's whole conversation with one listing.

## [0.1.39] - 2026-10-31

### Changed

- Packaging only — no user-visible change.

## [0.1.38] - 2026-10-30

### Changed

- Packaging only — no user-visible change.

## [0.1.37] - 2026-10-30

### Changed

- Packaging only — no user-visible change.

## [0.1.36] - 2026-10-30

### Added

- An **X** tab, next to LinkedIn: X posts have a queue and a posted list of
  their own, **Mark as posted…**, images (up to 4) or a video, and a place on
  the Calendar with an 𝕏 badge. With a Bluesky or Mastodon account set up, an
  X post can go there too, as it is.
- **Share on LinkedIn…** and **Share on X…** on a blog post open that tab's
  form with the post's title and link filled in, to write about it there.
- **or write it yourself** under the blog's new-post form saves the title and
  summary as a draft and opens it in the editor, with no model involved.
- A LinkedIn or X post can be changed after saving: **Edit** in its preview.
- Claude can save X posts too, and is told that you usually write LinkedIn
  and X posts yourself, so it keeps your text as you gave it.
- Links in a LinkedIn or X post's preview are clickable and open in your
  browser. What you copy is still exactly the text of the post.
- **✨ Draft with AI** takes an optional link. It goes into the post as it is,
  on a line of its own, the way LinkedIn and X make it clickable, with no
  markdown and no shortened address. **Share on LinkedIn…** and **Share on
  X…** fill it with the blog post's address. Claude can pass a link too.
- A LinkedIn post with both a link and images or a video says that LinkedIn
  won't show a link preview card for it, though the link still works.

### Changed

- Blog, LinkedIn and X are now independent: start with whichever you like.
  A new blog post no longer writes LinkedIn and X teasers on its own; share
  it from its preview when you want to. Teasers older posts have are still
  shown.
- LinkedIn and X posts start from a text box you write in, with a character
  count. **✨ Draft with AI** is there when you want the model to write a
  first version, which lands in the same box for you to change before saving.
- PublishKit opens on the tab you used last, not always on Blog.

## [0.1.35] - 2026-10-29

### Changed

- The site format indicator in the top bar is now a folder button. Clicking it
  opens the Settings screen.

## [0.1.34] - 2026-10-29

### Added

- LinkedIn posts can carry images (one or several, up to 20) or one video.
  The files sit next to the post and are listed in its front matter
  (`media: [cover.png]`); they move with it when it is marked as posted and
  go when a draft is deleted. The LinkedIn preview shows them under the text,
  and the LinkedIn list and the Calendar show what each post carries.
- **Add media…** in the LinkedIn preview picks the images or the video to
  attach, and ✕ on one takes it off again. It works on posted posts too.
- Claude can attach them: images or a video when it saves a LinkedIn post or
  edits one, including a post already made on LinkedIn, so what you posted
  is recorded complete.

## [0.1.33] - 2026-10-28

### Added

- The Calendar now shows your LinkedIn posts too, on the day they went out,
  marked with a LinkedIn badge, next to your blog posts. Planned drafts stay
  dashed, so what went out and what is still to come are easy to tell apart.
- Posts can carry a time of day. Write it in the date (`2026-10-16T09:00`) or
  in a separate `time:` field, and the Calendar and the LinkedIn list show it.
- **Mark as posted…** on a LinkedIn draft asks when it went out, so a post you
  published on LinkedIn first and saved here afterwards gets its real date and
  time, not today's.
- Claude can do the same: publish a post or save a LinkedIn post as posted on
  a past date and time, change the date of a post that is already published,
  and plan a LinkedIn draft on the Calendar. PublishKit doesn't post to
  LinkedIn, so a planned LinkedIn draft is a reminder, never posted on its own.

### Changed

- A LinkedIn post marked as posted no longer replaces a posted one with the
  same file name.

## [0.1.32] - 2026-10-28

### Added

- PublishKit now tells you when a newer version is available, with a link to
  download it, and shows the occasional message from mayorana.ch.

### Changed

- The update banner and the occasional message from mayorana.ch now sit just
  under the bar at the top of the window instead of covering it, and look the
  same in every mayorana app. Download opens the new build in your browser and
  shows its SHA-256 when one is published, to compare with the file you
  downloaded.
- The Pro window looks and reads the same in every mayorana app. Once you're Pro
  it names your plan and email, and pressing Enter in the licence number field
  activates it.

## [0.1.31] - 2026-10-28

### Changed

- Packaging only — no user-visible change.

## [0.1.30] - 2026-10-28

### Changed

- The bar across the top of the window now looks and works the same in every
  mayorana app: the name and version on the left, and on the right Deploy, the
  model, Settings, MCP, Feedback, the light/dark switch and the Pro badge in the
  corner.
- Settings is a named button instead of a gear, and the light/dark switch is an
  icon like in the other apps.
- The light or dark look now follows your system setting while PublishKit is
  open, until you pick one with the switch.
- Messages that name the model say "🇪🇺 Europe" instead of "api0 · Europe".

## [0.1.29] - 2026-10-28

### Changed

- Packaging only — no user-visible change.

## [0.1.28] - 2026-10-27

### Added

- The MCP setup modal now includes instructions for Codex alongside Claude, with
  a dedicated command to add PublishKit to Codex.

## [0.1.27] - 2026-10-27

### Changed

- Packaging only — no user-visible change.

## [0.1.26] - 2026-10-26

### Fixed

- On Windows, PublishKit's window shows the PublishKit icon in its title bar,
  the taskbar and Alt-Tab, instead of a generic logo. The Start menu and
  desktop shortcuts use it too. On Linux, the window shows it as well.
- Switching sites starts the new-post form afresh again, instead of keeping
  what was typed for the previous site.

## [0.1.25] - 2026-10-25

### Changed

- Installing PublishKit no longer needs admin rights anywhere. On macOS and
  Linux, the setup script puts Node.js in your home folder instead of
  installing Homebrew or asking for sudo; on Linux, the launcher goes into your
  own applications menu, and only a missing WebKitGTK asks for your password.
- On Windows, the Start menu, desktop shortcut and installer say PublishKit
  instead of Blog Manager. Shortcuts left from an earlier install under the old
  name are removed when you update.
- The label beside the site switcher that said how PublishKit reads the site
  (PublishKit folders, Hugo, Jekyll…) is now a folder button the size of the
  other top-bar buttons. Hover it for the format; click it to change it in
  Settings.
- On Windows, PublishKit always installs for your user only, in
  `%LOCALAPPDATA%\Programs`, without asking. An update no longer moves it to
  Program Files because an old Blog Manager was once installed there, which
  broke the PublishKit entry you had added to Claude Code.

## [0.1.24] - 2026-10-25

### Added

- A Get Pro button in the top bar opens PublishKit Pro: the licence for
  commercial use, with AI credits each month. Paste your licence number and,
  once it is checked, a window says you're Pro, with the AI credits left and
  the renewal date below. The title bar shows Pro too. A licence typed in
  another Mayorana app counts here as well.

## [0.1.23] - 2026-10-23

### Changed

- The usage-statistics notice now looks the same as in GitAgent: a blue bar
  along the bottom of the window.
- Every action button is now 30px tall, borders included, like the
  regular buttons beside it.

### Added

- The model is now shown at the top of the window with its region's flag.
  Click it to switch between Europe, China and the United States without
  opening Settings.

## [0.1.22] - 2026-10-23

### Changed

- Dialogs now have a title bar with a × to close them, and text fields have
  the same size and typeface as in GitAgent.
- The buttons along the top of the window now all have the same height,
  borders included, and the light/dark switch matches them.

### Fixed

- On Windows, post paths in replies to Claude now use `\` throughout,
  instead of mixing it with the `/` from publishkit.yaml.

## [0.1.21] - 2026-10-23

### Changed

- Buttons now have the same size, rounded corners and typeface as in
  GitAgent, so they look alike across the Mayorana apps.

## [0.1.20] - 2026-10-23

### Added

- API requests now include a header specifying the task kind, allowing api0 to
  route writing tasks to the appropriate region-specific model. This ensures
  that the writing process is optimized for the selected region and leverages
  the AI credits shared across Mayorana apps on the same computer.

## [0.1.19] - 2026-10-22

### Removed

- DeepSeek and Claude with your own key are gone from Settings: the model is
  api0, in Europe, China or the United States. A config saved with one of
  them opens on api0 · Europe, with its sites and accounts kept.

## [0.1.18] - 2026-10-22

### Added

- Settings offers api0 as the model, in one of three places: Europe, China
  or the United States, each one click with its flag. It runs on the AI
  credits of the licence every Mayorana app on this computer shares, so a
  licence pasted in GitAgent or JobScout works here with no API key to set
  up. Each region shows about how many credits a post costs. DeepSeek and
  Claude with your own key are still one click away.

## [0.1.17] - 2026-10-22

### Added

- PublishKit now works with sites built with Hugo, Jekyll, Astro, Eleventy, Zola,
  Docusaurus or Next.js, or with any folder of markdown posts, not just the
  `content/{lang}/queue` and `content/{lang}/blog` layout. Open the site's
  folder and PublishKit finds its posts and how it marks a draft (`draft:
  true`, or Jekyll's `_drafts` folder). New posts are written the way that site
  writes them.
- Any number of languages: every language folder of the site gets its own tab,
  and the model writes in that language. A site in one language shows no tabs.
- Settings has a **This site** section: what the site is built with, its name,
  address, author, default tags, writing brief, the address of a post (used in
  the social teasers), and a command to run after each publish.
- Posts written in TOML (`+++`) front matter are read and published.
- Editing a post shows its title, description, date and tags as fields of
  their own above the text, with its word count and reading time. Only the
  fields you change are rewritten in the file.
- Posts save themselves a moment after you stop typing, and the post you were
  on is saved when you open another.
- Add images to a post with **Image…** or by dropping them on the text: they
  are copied into the site's images folder (set in Settings) and linked where
  the cursor is.
- Translate a post into the site's other languages with the **→ FR** (and so
  on) buttons in the editor: the translation is saved as a draft under the
  same file name in that language.
- Search the post list by words in the title, description, tags or text, and
  filter it by tag.
- A **Board** tab shows drafts by stage — ideas, drafts, in review — next to
  what is scheduled and what went out last. Add an idea with just a title and
  move cards along as the writing goes.
- A **Calendar** tab shows each month's published posts on their date and
  scheduled drafts on the day they go out. Click any post to edit it.
- Schedule a draft: pick its stage and a **Publish on** date and time in the
  editor, and PublishKit publishes it then while its window is open. For when
  it isn't, `publishkit publish-due` does the same from cron or launchd.
- Claude can set a draft's stage and publishing time too, and sees them when
  it lists posts.
- Checks before publishing, listed in the editor as you write. Problems — no
  title or text, a TODO or lorem ipsum left in, an image that isn't in the
  site — hold Publish back until you fix them or publish anyway, and a
  scheduled draft with problems is unscheduled rather than sent out. Warnings
  point at titles and descriptions too long for search results, missing
  descriptions or tags, headings that skip a level and images without alt
  text. **Check links** reports links to other sites that no longer work.
- A **Deploy** button runs the command that puts your site online, set in
  Settings, and can run it after each publish too.
- Send a published post to dev.to, Hashnode, a WordPress or a Ghost blog from
  its editor, with your site's address as the original so search engines
  credit it. Copies go as drafts unless you choose otherwise, and sending
  again updates the same copy. Claude can cross-post too, when you ask.
- Posts kept as page bundles — a folder per post, holding `index.md` and its
  images, as Hugo and Astro sites often do — are listed and edited like any
  other, and publishing or deleting one moves or removes its whole folder.
  On such a site new posts are bundles too, and images you add go into the
  post's own folder.
- Widen the post list by dragging its right edge; double-click the edge to
  put it back. As it widens, titles grow, the Publish buttons move beside
  them and each post shows a line or two of its description.
- The preview shows the post's own images — those in the site's images
  folder or beside the post — instead of empty boxes.
- A formatting bar above the text — bold, italic, link, headings, list,
  quote, code — with ⌘B, ⌘I and ⌘K, and images can be pasted straight from
  the clipboard.
- Post a post's short teaser on Bluesky or Mastodon from its preview, with
  your account set up in Settings.
- Hugo and Zola sites that mark the language in the file name (`post.fr.md`)
  get a tab per language, and translating a post writes its counterpart
  under the right name.
- Switch between your sites from the menu at the top left, which remembers
  every site you open; the start screen lists them as well. Scheduled posts
  go out for all of them while PublishKit is open, and
  `publishkit publish-due --all` does the same from cron or launchd.

### Changed

- Publishing only changes the lines it needs (status, draft mark, date) and
  keeps everything else in the post's front matter as it was, comments
  included.
- The command run after publishing is shown in Settings and can be changed or
  removed. If it fails, you now see its error instead of nothing; the post
  stays published.
- A site opened for the first time gets neutral settings named after its
  folder, instead of another site's name, tags and writing brief.
- Posts are listed newest first.
- The language picker in the new-post form is no longer squeezed.
- The window and top bar are now called PublishKit, and the top bar shows what
  the site is built with.
- The site menu replaces the **Change folder** button.

### Fixed

- The new-post form starts empty, instead of showing the title and summary
  of the last post you opened.
- The posts of the site you had open are listed as soon as PublishKit starts,
  instead of only after you press refresh.
- Saving a published post in the editor saves it where it is, instead of
  creating a copy among the drafts.
- A new post with the same title as an existing draft gets a file of its own
  instead of replacing it.
- Descriptions written over several lines in the front matter show correctly.

## [0.1.16] - 2026-10-20

### Added

- A Feedback button in the top bar opens the contact form with PublishKit and
  your version already filled in, so an idea or a problem reaches us in two
  clicks.
### Changed

- The Windows installer no longer asks for administrator rights. PublishKit now
  installs for your account only, in your user folder, and Node.js is set up
  the same way, so you can install on a work PC without an admin password. The
  installer still offers an install for all users, and an existing all-users
  install is updated in place.

## [0.1.15] - 2026-10-19

### Changed

- The app icon has been updated to a new design, featuring a page with a folded
  corner and text lines, along with a paper plane leaving it. The new icon gives
  a modern and cohesive look to the application.

## [0.1.14] - 2026-10-19

### Changed

- Packaging only — no user-visible change.

## [0.1.13] - 2026-10-18

### Added

- Use PublishKit from Claude. The new **MCP** button in the top bar shows what
  to paste into Claude Desktop, or the one line to run for Claude Code,
  already pointing at where PublishKit is installed. Claude can then read your
  site's posts, write and queue drafts in each language (or have PublishKit's
  own model write them), edit drafts, set their LinkedIn and X teasers, queue
  LinkedIn posts, and publish or delete drafts when you ask. The lists in the
  window follow within a couple of seconds.

## [0.1.12] - 2026-10-16

### Added

- PublishKit now includes an icon in the Linux and Windows installers, making it
  easier to identify the application in your system's application launcher and
  taskbar.

## [0.1.11] - 2026-10-14

### Changed

- Blog Toolkit is now called PublishKit. Your API keys and settings carry over.
  A project's `blog-toolkit.yaml` is still read and kept where it is; new
  projects get a `publishkit.yaml`. On macOS the update installs as
  PublishKit.app; once it runs, you can delete Blog Toolkit.app from
  Applications.

## [0.1.10] - 2026-10-07

### Changed

- The installer now includes a license agreement, ensuring users are aware of
  the terms before installing PublishKit.

## [0.1.9] - 2026-10-06

### Added

- PublishKit now shares anonymous usage statistics: whether it is installed and
  opened, its version and your operating system. It is on by default; a note at
  the bottom of the window tells you once, and nothing is sent before you have
  seen it. **Turn off** there stops it for good and deletes anything not yet
  sent. Your files, data and accounts are never part of it. It also stays off if
  `DO_NOT_TRACK`, `DISABLE_UPDATE_CHECK` or `MAYORANA_NO_TELEMETRY` is set.

## [0.1.8] - 2026-10-02

### Changed

- Packaging only — no user-visible change.

## [0.1.7] - 2026-08-28

### Changed

- The macOS download is a signed and notarized `.dmg` with a regular app
  bundle, which opens with a normal double-click. It used to be a bare program
  that macOS refused to open because the developer could not be verified. The
  disk image also carries `setup-mac.sh`, which installs Node.js for
  publishing if you need it.

## [0.1.6] - 2026-08-28

### Changed

- Packaging only — no user-visible change.

## [0.1.5] - 2026-08-27

### Added

- A LinkedIn tab: generate a LinkedIn post from a product or topic and the
  points you want to make, in French or English, keep it in a queue, and mark
  it as posted once you have published it on LinkedIn.
- Each generated blog post comes with a LinkedIn and an X teaser, shown under
  the post with a copy button.
- Per-project settings in a `blog-toolkit.yaml` file at the project root, so
  several sites can each have their own prompts and author. The content
  folders for each language are detected the first time a project is opened.
- A light and dark theme toggle, following the system theme at startup.

### Changed

- Downloads now come from mayorana.ch instead of GitHub.
- PublishKit is source-available under the PolyForm Noncommercial licence:
  free for personal, educational and noncommercial use.

## [0.1.4] - 2026-05-22

### Changed

- Packaging only — no user-visible change.

## [0.1.3] - 2026-05-22

### Changed

- Blog Manager is now called Blog Toolkit. Settings are stored under the new
  name, so API keys saved in an earlier version have to be entered again.

## [0.1.2] - 2026-05-22

### Changed

- Packaging only — no user-visible change.

## [0.1.1] - 2026-05-22

### Added

- First release. Open a blog project folder and see its queued and published
  posts per language, with a rendered preview of the selected post.
- Generate a post from a title and a short summary with DeepSeek or Claude,
  and save it to the queue as a draft.
- Edit a queued post's markdown, then publish it to the site or delete it.
