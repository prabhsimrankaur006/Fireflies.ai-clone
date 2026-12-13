# Fireflies.ai Design Reference

Research snapshot: 2026-12-12

## Scope and evidence

This document separates the public Fireflies marketing website from the signed-in product. I inspected the public homepage and product pages in a browser, checked computed styles on the homepage, and reviewed the public Fireflies Knowledge Base articles linked below.

The public app URL, `https://app.fireflies.ai/`, redirected to `https://app.fireflies.ai/login`. The login page exposes Google, Microsoft, Apple, and SSO sign-in options, but no authenticated workspace was available in this browser session. Its meeting card and transcript visuals are promotional examples on the login screen, not proof of the live workspace UI.

Help-center articles contain screenshots and walkthroughs of signed-in features. Those are useful secondary sources for page structure and behavior, but they are not a live authenticated session. Exact app colors, spacing, responsive behavior, and account-specific variations remain unverified.

## Public marketing website

### Overall visual direction

- The marketing experience uses a dramatic, dark navy-to-violet presentation: starry/night-sky hero visuals, large centered headlines, strong purple calls to action, and bright social-proof/logo sections.
- A narrow purple announcement strip sits above the main navigation. The observed message promoted Fireflies Scheduler and used a green “NEW” marker.
- The main navigation is lightweight: Fireflies mark at left, “Request Demo” and “Get Started” actions, and a hamburger menu.
- The homepage is a long-form marketing page, not an application dashboard. It moves from the hero and customer proof through product capabilities, integrations, security, FAQs, and a multi-column footer.
- Product pages use the same marketing shell and dark hero treatment, followed by explanatory sections and promotional imagery. Examples inspected:
  - Notetaker: transcription, summaries, search, and analysis.
  - Conversation Intelligence: speaker, topic, sentiment, and team conversation analytics.
  - Daily Briefs: a consolidated review of meetings, email, and Slack, including action items, topics, blockers, and open questions.

### Typography and measured values

The following values were read from computed styles on the public homepage at a browser viewport of 1030 × 432 CSS pixels. They are observations for that page and viewport, not a published global design-token specification.

| Element | Observed value |
|---|---|
| Body/navigation family | `Inter` (computed as `inter, "inter Fallback", sans-serif`) |
| Body | 16px, weight 400, line-height 23.68px |
| Main navigation | 16px, weight 400; observed navigation container height 79px |
| Hero heading | `DM Sans` (computed as `dmSans, "dmSans Fallback", sans-serif`), 48px, weight 500, line-height 49.92px |
| Main hero CTA | `DM Sans`, 16px, weight 500, line-height 20px; measured 220 × 50px |

### Colors, borders, and effects

The homepage’s main CTA had a computed horizontal gradient of:

- `rgb(108, 49, 217)` / `#6C31D9`
- `rgb(93, 55, 245)` / `#5D37F5`
- `rgb(64, 19, 242)` / `#4013F2`

Other measured CTA details: 8px corner radius, a thin translucent white border, a white inset highlight, and a violet inset glow (`rgb(52, 0, 255)`). Its text is white. The hero heading was `rgb(250, 250, 250)`.

The purple announcement strip and pink/purple logo are visually prominent, but I did not verify their exact color values from computed styles. Do not treat the marketing CTA gradient as a confirmed application-wide color token.

### Marketing component and interaction patterns

- Hero: headline, short supporting copy, primary and secondary CTA, animated/product imagery, and customer proof.
- Feature storytelling: selectable feature panels/cards with a selected state and accompanying descriptions/visuals.
- Integration showcase: categorized integration content and logo tiles.
- Trust section: security and compliance cards.
- FAQ: expandable question rows.
- Persistent chat/help bubble at the lower-right of the public pages inspected.
- The homepage hero’s role text changes between meeting, email, and task themes. This is marketing animation/content, not a signed-in chat interaction.
- The “Get Started” links lead to the app login page; “Request Demo” is a marketing conversion action.

## Signed-in workspace: what public evidence shows

### Home / “New Chat”

The current public help article describes a rollout split: beginning November 11, 2026, new accounts receive a new Home screen centered on AskFred, while other accounts may still see the older Welcome screen. This means the product should not be assumed to have one universal Home layout.

For the newer Home, the guide describes:

- AskFred as the main prompt area for asking questions or giving requests using meeting history and connected apps.
- Suggested cards below the prompt that vary with account setup, such as connecting email/Slack, installing desktop/mobile apps, connecting role-specific tools, or opening meeting prep/recent meetings.
- A getting-started checklist for onboarding.
- Links to meetings and supporting workspace tools.
- Global AskFred that may appear as a collapsible bottom panel or a docked right panel. The guide documents `Ctrl + J` for toggling it.

The older Welcome screen guide describes onboarding content, a walkthrough, quick-start actions (schedule, upload, capture), and activity such as Recent, Upcoming, and AI Feed. It later surfaces Personal Assistant material such as Daily Digest, Meeting Prep, and Tasks.

**“New Chat” uncertainty:** The public guides call the primary interaction AskFred and describe a prompt box; they do not establish that the exact visible button or navigation label is “New Chat,” nor its exact placement or behavior. Verify that label against an authenticated account or user-provided screenshot.

### Notebook / Meetings

Public documentation calls the meeting library **Meetings** and the individual meeting workspace **Notepad**. It describes the Meetings area as the place to find and organize conversations.

Documented library organization includes:

- Default channels: My Meetings, All Meetings, Voice Agent Meetings, and Uploads.
- Custom channels, with public/private visibility.
- Meeting capture-source indicators.
- Local search within a selected channel and global search across meetings. The guide says global search can be opened with `Ctrl + K`.
- Quick filters for meetings hosted by the user or shared with them.
- Advanced filters for host, participants, date range, duration, and capture source.
- Meeting records can be opened for review, editing, sharing, and actions.

The exact row columns, table density, toolbar measurements, icon set, and channel-panel widths are not established by text alone. The official guides provide images and walkthroughs, but those are not a live account view.

### Meeting details, transcript, and AI summary

The public Notepad guide describes an adaptable two-panel layout:

- Left panel: AI summary and notes.
- Right panel: transcript.
- Either side can be expanded, or the meeting can be viewed full-screen.

Additional documented tools include a collapsible side rail for Smart Search, an index for jumping to summary/action-item sections, Soundbites, timestamped comments, and bookmarks.

Transcript behavior described in the help material:

- Search/find-and-replace within the transcript.
- Edit mode via a pencil action, with undo/redo and save/cancel behavior documented across articles.
- Speaker labels can be corrected.
- Where a recording is available, video/audio playback can stay synchronized with transcript captions; playback speed and skip-silence controls are described.
- Timestamped notes/chapters link to the relevant transcript portion.

The default General Summary is described as a multi-section document that may include:

- Meeting Keywords.
- Meeting Overview.
- Meeting Notes.
- Time-stamped Notes/chapters linked to the transcript.
- Action Items associated with relevant speakers.

Summary templates and sections are configurable. The public guide names General Summary, 1:1, Team Meeting, and Standup as examples; notes can be concise or detailed. Users can copy the summary, expand individual points for more context on eligible plans, and regenerate it after transcript or template changes. The guide explicitly notes that displayed sections can differ by template and customization.

### AskFred

Public documentation presents AskFred as both a meeting-specific assistant and a global assistant:

- Meeting-specific entry points include a meeting’s dashboard/feed widget, a button beside the transcript in Notepad, and links from relevant action items.
- In a meeting, it can answer questions using that meeting’s context, summarize, extract decisions/action items, draft content, and run/save AI Skills.
- Global AskFred can query across meeting history and connected sources. The public Home guide describes a right-docked or bottom-collapsible panel.
- Suggested prompts and AI Skill suggestions are documented. Exact prompt composer styling, conversation history design, and response formatting are not visible without an authenticated product session.

## Inferred application hierarchy

This hierarchy is a synthesis of public guides, not a claim that I inspected the live authenticated app:

1. **Workspace shell**
   - Left navigation for Home, Meetings, and other product areas.
   - Top-level controls for search, profile/account, notifications, invitations, and capture.
   - Main content region with contextual side panels.
2. **Home**
   - AskFred prompt or older Welcome/onboarding view.
   - Suggested next-step cards and checklist.
   - Recent/upcoming meeting and AI activity areas, depending on rollout/version.
3. **Meetings**
   - Channel navigation.
   - Search/filter toolbar.
   - Meeting results/list.
4. **Notepad / meeting details**
   - Meeting title and actions.
   - Notes/summary panel and transcript panel.
   - Contextual tools such as AskFred, search, index, comments, and Soundbites.

## References and screenshot sources

### Public pages inspected

- [Fireflies homepage](https://fireflies.ai/)
- [AI Notetaker product page](https://fireflies.ai/notetaker)
- [Conversation Intelligence product page](https://fireflies.ai/conversation-intelligence)
- [Daily Briefs product page](https://fireflies.ai/daily-brief)
- [Fireflies app sign-in](https://app.fireflies.ai/login) — publicly accessible, but not an authenticated workspace

The marketing pages and sign-in page were captured in the browser during this research. The sign-in page includes a promotional meeting example and testimonial; it should not be used as an authentic meeting-detail screenshot.

### Public help articles with product screenshots/walkthroughs

- [Meet the New Fireflies Home Dashboard](https://guide.fireflies.ai/articles/5134720340-meet-the-new-fireflies-home-dashboard)
- [Fireflies Welcome Screen: A Guide to Your Home Dashboard](https://guide.fireflies.ai/articles/8020055559-fireflies-welcome-screen-guide-new-home-dashboard)
- [Find and Manage Your Meetings in Fireflies](https://guide.fireflies.ai/articles/4827382971-find-and-manage-your-meetings-in-fireflies)
- [Learn about the Fireflies Notepad](https://guide.fireflies.ai/articles/6653885315-learn-about-the-fireflies-notepad)
- [How to Edit Meeting Transcripts on the Fireflies Notepad](https://guide.fireflies.ai/articles/6146298112-how-to-edit-meeting-transcripts-on-the-fireflies-notepad)
- [Fireflies AI Meeting Summaries: View, Customize, Expand, Regenerate](https://guide.fireflies.ai/articles/9547055509-Fireflies-AI-Meeting-Summaries%3A-View%2C-Customise%2C-Expand%2C-Regenerate)
- [AskFred: Ask Questions About a Specific Meeting](https://guide.fireflies.ai/articles/6556345325-askfred-get-answers-from-a-specific-meeting-in-fireflies-and-get-answers)
- [What are your post-meeting features?](https://guide.fireflies.ai/articles/3891980883-what-are-your-post-meeting-features)

The Knowledge Base pages expose preview images and/or walkthroughs for Home, Meetings, Notepad, transcript editing, summaries, and AskFred. These are the best public visual references found for authenticated-product concepts.

## Unknowns requiring authenticated inspection

- Exact app-wide color tokens, typography scale, spacing scale, border/shadow values, and icon library.
- Current signed-in Home variant for a specific account and whether “New Chat” is a separate action.
- Exact left-nav order and icon/label behavior for the target account; product rollout and feature flags may change it.
- Exact Meetings list columns, sorting defaults, row states, and selected-channel appearance.
- Exact meeting-detail header, player dimensions, tab labels, panel widths, and responsive collapse behavior.
- Current plan/account availability of playback, expansion, custom summaries, and AI actions.
- AskFred’s current composer, thread-history layout, citation/source treatment, and global-vs-meeting context switching.

For pixel-accurate reverse engineering, request screenshots from an authenticated workspace at desktop and mobile widths, plus at least one meeting open on its Notes and Transcript views. Do not infer the live product’s exact styling from the marketing homepage or the sign-in mockup.
