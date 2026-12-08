# The Paul Harley Show: website

A plain static site. No build step. Three things: `index.html`, an `images/` folder and a `CNAME` file.

```
index.html
CNAME            (tells GitHub Pages to serve thepaulharleyshow.com)
README.md
images/
```

## Put it on GitHub Pages

**1. Make a new repo.** On github.com click **New repository**. Name it `the-paul-harley-show`, set it to **Public**, and leave "Add a README" unchecked.

**2. Upload the files. This is the step that tripped us up last time.** Unzip the download, open the folder, and select everything *inside* it (`index.html`, `CNAME`, `README.md` and `images`). Drag those into the repo page (click **uploading an existing file**). Do not drag the outer folder itself. When it's right, the repo's front page lists `index.html` and `images` directly. Click **Commit changes**.

**3. Turn on Pages.** **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

**4. Add the domain.** On the same screen, type `thepaulharleyshow.com` under **Custom domain** and Save. (The `CNAME` file already says this, so it may be filled in for you.)

**5. DNS at your domain registrar.** Add these records:

- Four **A** records for `@` (the bare domain), pointing to:
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- One **CNAME** record for `www`, pointing to `YOUR-GITHUB-USERNAME.github.io`

Delete any other A or CNAME records on `@` or `www` that the registrar added by default (parked-page records).

**6. Wait, then switch on HTTPS.** DNS can take anywhere from a few minutes to a few hours. When **Settings → Pages** shows a green "DNS check successful," tick **Enforce HTTPS**.

## Turn on the forms (one-time, 2 minutes)

The three forms (the Get Show Updates popup, Be a guest, the newsletter box) send their answers to harley.liechty@gmail.com through a free service called FormSubmit.

1. After the site is live, submit any form yourself, once.
2. FormSubmit emails you an **activation** message. Click the confirm button in it.
3. From then on every submission lands in your inbox. Check spam the first time.

Notes: the first message is a test, so do it before you tell anyone. Your email address is visible in the page source, which can attract spam; once activated, FormSubmit gives you a random alias address you can paste in place of it (search `index.html` for `formsubmit.co`). The newsletter box only emails you the addresses. It doesn't build a mailing list, so when you pick an email tool (Mailchimp, Substack, Beehiiv…) you'll connect it here.

## Things deliberately left off until you have real links

Where a link didn't exist yet, the live page shows a working alternative and the original is saved in an HTML comment marked `TURN ON LATER`. Search `index.html` for `TURN ON LATER`.

- **Hero buttons**: currently "Get Show Updates" and "Be a guest". Later swap in Listen on Spotify / Apple Podcasts / YouTube.
- **Episodes section**: currently "The first episodes are on the way". Later swap in the Latest Episode section with a YouTube embed, and point **All episodes** at your YouTube channel or playlist.
- **Footer links**: currently Get Show Updates and Be a guest. Later add Spotify, Apple Podcasts, YouTube, Instagram and TikTok.

In each commented block, every `PASTE-URL-HERE` is a link that needs a real address.

## Editing words on GitHub

For wording changes: open your repo, click `index.html`, click the pencil icon, change the text, then **Commit changes**. Only change text that sits between a `>` and a `<`. Wait about a minute, then hard-refresh (Cmd+Shift+R on Mac). To swap a photo, upload a new JPEG into `images/` and change the filename in the matching `src="images/…"`.
