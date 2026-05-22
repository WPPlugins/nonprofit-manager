=== Nonprofit Manager ===
Contributors: eric1985
Tags: nonprofit, donations, membership, email, events
Requires at least: 6.0
Tested up to: 6.8.3
Stable tag: 2026.05.11
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Comprehensive nonprofit management solution for memberships, donations, newsletters, and events.

== Description ==

Nonprofit Manager is an all-in-one solution designed to help nonprofit organizations manage their operations directly from WordPress. Whether you're running a small community organization or a larger nonprofit, this plugin provides the essential tools you need to succeed.

**Core Features:**

* **Membership Management** - Track members, manage membership levels, and keep your community organized
* **Donation Processing** - Accept one-time donations with PayPal, Venmo, and Stripe
* **Email Newsletters** - Create and send beautiful email campaigns with Gutenberg block editor
* **Event Calendar** - Manage and promote nonprofit events with an integrated calendar
* **Social Sharing** - Auto-share new posts and events to Facebook and X (Twitter)
* **Subscriber Preferences** - Let subscribers choose instant notifications or weekly digests
* **Contact Forms** - Customizable membership signup and donation forms
* **CAPTCHA Protection** - Support for Cloudflare Turnstile and Google reCAPTCHA

**Email Newsletter Features:**

* Gutenberg-powered email template builder
* Reusable email headers and footers
* Newsletter templates with [email_content] placeholder
* Send test emails before publishing
* Email tracking (opens and clicks)
* Rate limiting to prevent server overload
* CAN-SPAM compliance footer

**Payment Gateways:**

* PayPal (Email Link & Smart Button SDK)
* Venmo
* Stripe (one-time donations)
* Recurring donations (Pro)

**Social Sharing (New in 2.0):**

* Auto-share new posts and events to connected social networks
* Free: Facebook Pages and X (Twitter)
* Pro: adds Reddit, Bluesky, Mastodon, Threads, and Nextdoor
* Customizable share format with {title}, {url}, {excerpt} placeholders

**Subscriber Notification Preferences (New in 2.0):**

* New post email notifications (instant or weekly digest)
* New event email notifications (instant or weekly digest)
* Subscriber self-service preference management page
* Automatic weekly digest emails with recent posts and events

**Pro Features:**

Upgrade to [Nonprofit Manager Pro](https://nonprofitmanager.ericrosenberg.com/pricing) for advanced capabilities:

* 5 email providers: AWS SES (Free + Pro) + Brevo, SendGrid, Mailgun, Postmark (Pro)
* Recurring donation management with Stripe subscriptions
* Custom member fields (text, dropdown, checkbox, date, etc.)
* Email automation workflows (welcome emails, donation receipts, expiry reminders)
* Advanced member segmentation with AND/OR condition builder
* Import members from Mailchimp, Constant Contact, CSV, XLSX, or Google Sheets
* Social sharing to Reddit, Bluesky, Mastodon, Threads, and Nextdoor
* Guided email provider setup wizard
* Priority support

== Installation ==

1. Upload the `nonprofit-manager` folder to `/wp-content/plugins/` or install via the WordPress Plugin Directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Follow the setup wizard to choose which features to enable.
4. Configure your payment gateways, email settings, and membership levels.

== Frequently Asked Questions ==

= What payment gateways are supported? =

The free version supports PayPal, Venmo, and Stripe for one-time donations. Recurring donations via Stripe are available with Nonprofit Manager Pro.

= Can I send email newsletters? =

Yes. The built-in newsletter system uses the Gutenberg editor for composing emails, supports reusable templates, and includes open and click tracking.

= Does it work with my theme? =

Nonprofit Manager is designed to work with any properly coded WordPress theme. Forms and shortcodes adapt to your theme's styling.

= Can I convert existing posts into events? =

Yes. Version 2.0 adds a "Convert to Event" action on any post or page. It creates an event with the same content and lets you set the date, time, and location.

= How do I import my existing email list? =

With Nonprofit Manager Pro, go to Nonprofit Manager > Import. You can import from CSV, XLSX, Google Sheets, Mailchimp, or Constant Contact with smart column auto-detection.

= Where can I get support? =

Free support is available through the WordPress.org support forums. Pro customers receive priority support via email at support@ericrosenberg.com.

== Screenshots ==

1. Dashboard overview showing membership and donation statistics
2. Member management interface with filtering and bulk actions
3. Email newsletter editor with Gutenberg blocks
4. Newsletter template builder with header/footer support
5. Donation form with PayPal, Venmo, and Stripe options
6. Event calendar management interface
7. Social sharing settings with connected accounts
8. Subscriber notification preference management

== Changelog ==

= 2026.05.11 =
* Fix (Pro): Recurring donations from Stripe now persist locally on the first paid invoice. The handler used to silently bail when no local row existed for an incoming Stripe subscription, so donations from new recurring customers were not being recorded at all. The new path auto-creates the local recurring_donations row from the invoice's amount + billing interval + customer email, looking up or creating the supporter as needed (Codex Pro H10). Zero-amount (trial) invoices still skip auto-creation; we catch the next non-zero invoice when the trial converts.
* Free version bump only (no Free code change) to keep version lockstep.

= 2026.05.10 =
* Added (Pro): Guided product tour now appends 7 Pro-specific steps after the Free orientation — license activation, Custom Fields, Recurring Donations, Email Automation, and Segments. Pro hooks the npmp_tour_steps filter that the Free tour engine already exposes; no Free changes needed for the integration. On Pro+Free fresh installs the combined tour is 17 steps with one final "you're set" celebration. End-tour available at every step.
* Free version bump only (no Free code change) to keep the Free + Pro version-lockstep policy.

= 2026.05.9 =
* Changed: AWS SES is now a Free-tier email provider, not Pro. Free already ships the SMTP transport bridge that resolves the regional SES SMTP host automatically; this release just relaxes the Pro-only gate so Free users can select it. Most nonprofits qualify for SES free tier — TechSoup AWS credit plus 62,000 free EC2-originated messages per month makes SES the most generous deliverable provider for new orgs.
* Removed: SparkPost provider dropped from both Free and Pro (low nonprofit adoption + maintenance cost). Existing installs with SparkPost selected fall back to WordPress Default on next read; their stored API key option remains in the DB but is no longer referenced. Manual removal: delete the npmp_sparkpost_api_key option if you want a clean DB.
* Changed: Pro email-provider dispatcher now handles four providers (Brevo, SendGrid, Mailgun, Postmark). The unused AWS SES SigV4 HTTP path was removed from Pro — the SMTP transport in Free covers it and the duplicate code path was a maintenance burden.
* Net result: 5 supported providers (down from 6). Free tier provides WordPress Default + Custom SMTP + AWS SES; Pro adds Brevo + Mailgun + Postmark + SendGrid.

= 2026.05.8 =
* Added: Guided product tour for first-time setup. A welcome modal pops up on the first visit after activation, a dismissible admin banner stays visible until the tour completes, and a "Re-run setup tour" link in the Overview header lets admins replay it any time. The tour walks new users through organization identity, email delivery, member import, donation gateway setup, and an orientation of where each feature lives in the admin. Users can leave the tour at any step; progress persists per-user so closing the browser mid-tour resumes correctly.
* Added: New organization identity data model (npmp_org_settings option). Captures org name, type, EIN, mailing address, contact email, phone — used for donation receipts, email signatures, and the public About widget. Form embedded in General Settings.
* Added: Tour engine is a self-contained micro-library (~350 lines vanilla JS + 200 lines CSS, zero external dependencies). Same palette and visual treatment as the front-end calendar so the admin and front-end feel like one product.

= 2026.05.7 =
* Fix: Calendar and events list now render as self-contained white cards instead of inheriting the surrounding page background. On themes that paint a colored background on .entry-content (with a matching light foreground color) the old version produced unreadable white-on-light text; explicit dark text + white backgrounds with !important on the critical visual properties defeat that pattern.
* Fix: Calendar wrapper now has max-width 1100px (centered) — it was stretching the full content area on wide pages. Events list capped at 760px in one column, 1100px in a two-column grid above 900px viewport width.
* Polish: New palette — #2563eb accent (true brand blue, reads on white and dark theme cards), #dbeafe event chips with #1d4ed8 link text, #fef3c7 warm yellow "today" highlight. Replaced the inheriting-from-theme defaults that were producing low-contrast mush on themes with colored content backgrounds.
* Polish: Event cards on the [npmp_events] list now show subtle box-shadow + accent left border. On wide screens they auto-arrange into a 2-column grid.

= 2026.05.6 =
* Fix: Calendar styles now win the CSS cascade against theme rules — every selector is scoped under .npmp-calendar-wrapper / .npmp-events-list / .npmp-event-details, so themes like Astra that ship .entry-content table rules can no longer override the grid layout.
* Fix: Calendar no longer renders twice on the configured calendar page. The auto-inject filter now checks the original stored post_content for the [npmp_calendar] shortcode (not the post-shortcode-processing content) so it correctly recognises that the calendar is already present.
* Change: [npmp_events] no longer dumps full event excerpts into the list by default. Opt in with show_excerpt="true" and optionally cap the length with excerpt_chars="N". The default list is title + date + location only, so the page is scannable.
* Polish: Refined default calendar palette — softer borders, neutral mid-blue accent that reads on light and dark themes, distinct "today" highlight in a warm yellow instead of competing with the link color.

= 2026.05.5 =
* Security: Public unsubscribe and signup forms now require email-owned confirmation links before changing subscription state. Closes a vector where any visitor could unsubscribe or resubscribe anyone by typing their email.
* Security: PayPal donations are now verified server-side via PayPal's Orders v2 API before a donation is logged. Removes a trust-the-client vector where an attacker with a page nonce could fabricate donations.
* Security: Stripe donations are no longer logged when the Checkout Session is created — only after Stripe confirms `payment_status === 'paid'` via a verification endpoint called from the success page.
* Security: Donation idempotency on PayPal order id and Stripe session id stops duplicate logging on webhook retries.
* Security: Stripe donation-session endpoint now refuses to run when Stripe is not in the enabled-gateways list.
* Security: General-settings handler now enforces `manage_options` capability before mutating options.
* Security: Newsletter "Send Now" now requires `manage_options` (in addition to `edit_post`) so lower-privileged editors cannot blast the CRM list.
* Correctness: log_donation() returns WP_Error on failure instead of false — callers that check `is_wp_error()` now actually catch the failure paths (no more thank-you emails for un-logged donations).
* Cleanup: Removed dead `includes/payments/npmp-paypal.php` (legacy unused gateway file).
* Cleanup: Default membership level on form signup now reads `npmp_default_membership_level` instead of hardcoding "member".
* Extension: Added `npmp_member_edit_fields` action inside the member edit form so Pro custom fields can render. Added `npmp_member_saved` action after create/update so Pro custom fields can persist their values. Added `npmp_email_settings_before_form` action above the Email Settings form so the Pro email-provider wizard renders. (Previously Pro hooks pointed at actions that nothing fired — three Pro features were silently broken.)

= 2026.05.4 =
* Added: Calendar and events list now ship a proper stylesheet — themed table grid, responsive day-stack layout on mobile, accessible focus states, and a print stylesheet for paper handouts.
* Added: Calendar Settings → Appearance section with theme-integration mode (auto / full / theme-only), density (compact / comfortable / spacious), accent color picker, and show-event-times toggle.
* Added: Stylesheet only loads on pages that render the calendar — no front-end bloat on the rest of the site.
* Added: Three extension filters for theme/Pro integration — npmp_calendar_inline_css, npmp_calendar_settings_fields, npmp_calendar_data_attrs.
* Accessibility: Calendar nav links got descriptive aria-labels; today's cell now carries aria-current="date"; nav arrows are aria-hidden so screen readers don't read "left arrow Previous".

= 2026.05.3 =
* Fixed: "View Members" link on the import success screen now lands on the actual members list (was hitting a permission-denied page).
* Fixed: Constant Contact access-token field now respects autocomplete="off" / spellcheck="false", matching the Mailchimp key field.
* Accessibility: Added keyboard focus indicator to import-source picker cards.
* Accessibility: Import progress bar now exposes ARIA progressbar role + live region for screen readers.
* Accessibility: Wizard error notices now announce via role="alert".
* Accessibility: "Auto-detected" column-mapping indicator darkened and bumped to WCAG AA contrast.
* Accessibility: Mailchimp / Constant Contact list-selector labels are now properly associated with their selects.
* Changed: Import upgrade CTA now routes through the npmp_get_upgrade_url() helper.

= 2026.05.2 =
* Added: Import members from Mailchimp, Constant Contact, CSV, XLSX, and Google Sheets (up to 50 per import; Pro removes the cap)
* Added: Mailchimp custom merge-field mapping — see every merge tag your audience has, not just FNAME/LNAME/PHONE
* Added: Chunked async Mailchimp import — large audiences no longer hit PHP timeouts
* Added: Import menu now lives under Members → Import

= 2026.05.1 =
* Changed: Versioning scheme moved to date-based (yyyy.mm.primary.minor) so Free and Pro stay in lockstep
* Performance: Bulk-load post meta on member admin list (explicit update_post_meta_cache)
* Performance: Cache donation summary statistics for the dashboard (1-hour transient, version-keyed)
* Filter: Added npmp_recaptcha_score_threshold filter for tuning v3 score per action

= 2.0.1 =
* Changed: Pro features now work when Pro plugin is installed (license required for updates only)
* Fixed: Class declaration conflict when upgrading Pro plugin

= 2.0.0 =
* Added: Stripe payment gateway for free users (one-time donations)
* Added: Social sharing module - auto-share posts and events to Facebook and X (Twitter)
* Added: Subscriber notification preferences (instant or weekly digest for new posts/events)
* Added: Convert any post or page to a calendar event with one click
* Added: Click tracking for newsletter links (previously "coming soon")
* Added: Manage preferences page with HMAC-secured subscriber links
* Added: Weekly digest cron for automatic summary emails
* Improved: Newsletter tracking now uses HMAC tokens instead of expiring nonces (links work indefinitely)
* Improved: Stripe checkout now includes security nonce in multi-gateway form
* Improved: Upgrade URL now points to nonprofitmanager.ericrosenberg.com
* Security: Fixed missing nonce in multi-gateway Stripe AJAX call
* Pro: License key system with activation, deactivation, and auto-updates
* Pro: Recurring donations with Stripe subscription management
* Pro: Custom member fields (8 field types, drag-and-drop ordering)
* Pro: Email automation engine with 5 trigger types
* Pro: Advanced member segmentation with AND/OR condition builder
* Pro: Import from Mailchimp, Constant Contact, CSV, XLSX, Google Sheets
* Pro: 5 additional social networks (Reddit, Bluesky, Mastodon, Threads, Nextdoor)
* Pro: Guided email provider setup wizard with connection testing
* Pro: Email validation before sending to external provider APIs

= 1.1.3 =
* Added: Plugin action links (Overview, Developer, Support) for easy access
* Added: Membership and Donations summary tables on main overview page
* Improved: Main page layout - feature activation box now auto-sizes to content
* Improved: Membership Settings page now includes membership levels management
* Changed: "Membership Forms" renamed to "Membership Settings" for clarity
* Updated: Tested up to WordPress 6.8.3

= 1.1.2 =
* Fixed: Dashboard widget member count now displays accurate data using correct meta key

= 1.1.1 =
* Fixed: Venmo payment button now uses proper deep link protocol with fallback to profile page

= 1.1 =
* Added: Newsletter template system with Gutenberg editor
* Added: "Send to All Members" option for newsletters
* Added: Version mismatch warning for Pro users
* Added: Admin helper functions for consistent UI
* Improved: Security - verified all nonce checks and sanitization
* Improved: Performance - optimized member counting queries
* Improved: UI consistency across all admin pages
* Fixed: Newsletter audience selection and tracking
* Fixed: PayPal button rendering issues

= 1.0.2 =
* Fixed: AWS SES validation for email delivery
* Fixed: PayPal/Venmo button display issues
* Fixed: Dashboard widget member counts
* Improved: Email delivery error handling

= 1.0.1 =
* Fixed: Activation hooks for better compatibility
* Improved: Setup wizard flow
* Added: Better error messages for payment processing

= 1.0.0 =
* Initial release
* Membership management system
* Donation processing (PayPal, Venmo)
* Basic email newsletter functionality
* Event calendar
* Setup wizard

== Upgrade Notice ==

= 2.0.0 =
Major update: Stripe payments for free users, social sharing, subscriber preferences, convert-to-event, and newsletter click tracking. Pro adds license system, recurring donations, custom fields, automation, segmentation, and import tools.

= 1.1.3 =
Feature update with improved UI, membership summary tables, and better navigation. Recommended for all users.
