# Mama Knows Bots comment finder

Every morning this finds fresh posts in your niche, drafts two comments for each with Claude, and
publishes a phone-friendly review page. **It never likes, comments or posts anything.** On the page
you tap **Copy**, tap **Open post**, paste into Instagram, edit if you like, and post it yourself.

## What you need

- Your Instagram professional account, linked to a Facebook Page (done).
- A free Meta developer account and app.
- An Anthropic API key (console.anthropic.com). Ten posts a day costs a few cents.
- A GitHub account.

## 1. Set up the Meta app (about 20 minutes)

1. Go to developers.facebook.com, choose **My Apps → Create app**, and pick the **Business** type.
2. Add the **Instagram Graph API** product (it may be listed as "Instagram API with Facebook Login").
3. Under **App Review → Permissions and Features**, request **Instagram Public Content Access**.
   Hashtag search needs this feature. Try the script in development mode first, since you're the
   app's admin; if hashtag search returns a permissions error, submit the feature for review.
4. Open the **Graph API Explorer**, select your app, and generate a User token with
   `instagram_basic`, `pages_show_list` and `pages_read_engagement`.
5. Find your Instagram user ID: in the Explorer run `me/accounts?fields=instagram_business_account`
   and copy the `instagram_business_account.id`.
6. Swap the short token for a long-lived one (about 60 days) with the **Access Token Debugger →
   Extend Access Token** button. Put a reminder on your calendar to renew it every 50 days.

## 2. Set up GitHub (about 10 minutes)

1. Create a new repository and upload everything in this folder, including the hidden
   `.github` folder.
2. **Settings → Secrets and variables → Actions → New repository secret.** Add:
   - `IG_USER_ID`: the Instagram user ID from step 1.5
   - `IG_ACCESS_TOKEN`: the long-lived token
   - `ANTHROPIC_API_KEY`: your Anthropic key
   - `MY_FACTS`: the text of `facts.md`, edited to what's true for you. Keeping it in a secret
     means it isn't visible in the repository.
3. **Settings → Pages → Source: GitHub Actions.**
4. **Actions → Daily comment list → Run workflow** to test it now. When it finishes, the run shows
   your page link.
5. On your iPhone, open the link in Safari, tap **Share → Add to Home Screen**.

It runs twice a day, at about 6:41 am and 7:37 pm Eastern (an hour later in summer). Change the time in
`.github/workflows/daily.yml`.

## Privacy

GitHub Pages on a free account is public: anyone with the link can see the page. It only holds
public post captions and the drafts you'd post publicly anyway, and there's no link to it anywhere.
Your API keys and facts stay in secrets. Make the repository private if you'd like the code hidden
too (Pages from a private repository needs a paid GitHub plan).

## Tuning (config.json)

- `hashtags`: up to about 25. Instagram allows 30 different hashtags per 7 days.
- `max_comments`: skip posts that already have more comments than this (default 30).
- `max_age_hours`: Instagram only returns the last 24 hours anyway.
- `max_posts`: how many drafted posts to show (default 10).
- `skip_words`: captions containing these are skipped.
- `claude_model`: the Claude model to draft with.

Claude also skips off-niche posts (skincare, health, ads, grief and so on). They're listed at the
bottom of the page so you can see what was left out.

## Limits to know

- Instagram's hashtag search doesn't return the account name, so cards show the caption and a link.
- It can't follow specific accounts. Keep post notifications on for your favorite creators.
- Posts shown once aren't shown again for 7 days (`state/seen.json`).

## Try it without any keys

```
DEMO=1 python finder.py
```
Then open `site/index.html` to see the page with sample data.
