# Security Policy

slplayer is a single static web page (`player.html`) that plays video on
multiscreen displays in Second Life. It has no server code, accounts or logins,
and doesn't set cookies or store data itself.

## Supported versions

Only the current version on the `main` branch is supported.

## Reporting a vulnerability

Please report privately: open this repository's **Security** tab on GitHub and
choose **Report a vulnerability**. If that button isn't there, open an issue asking
for a private contact, without including any details of the problem.

Helpful things to include:

- what an attacker could do
- the player URL or steps that show it
- the browser or Second Life viewer you used

This is a personal project, so there is no guaranteed response time and no bug
bounty. Please allow time for a fix before sharing details publicly.

## In scope

- Running script or inserting HTML in the page through its URL
- Getting past the checks on the `v`, `d` or `u` parameters
- Using the page's Google API key from other websites, or for anything other than
  the Drive API

## Known and expected

- **The Google API key is visible in the page source.** A page without a server
  can't hide it. It is meant to be limited to this website and the Drive API, so
  its presence alone isn't a vulnerability.
- **Anyone can build a player link to any video.** The `u` parameter accepts any
  `https://` address. A link to this page doesn't mean its video is endorsed by
  this project.
- **Video addresses aren't secret.** Anyone who can see the player URL can see
  which video it plays. Google Drive files must be shared as "Anyone with the
  link", so don't use private files.

Problems in YouTube, Google Drive, GitHub Pages or a Second Life viewer should be
reported to those services.

## Viewer privacy

Playing a video connects the viewer's browser directly to wherever it is hosted
(YouTube, Google Drive or another site). That host can see the viewer's IP address
and may set its own cookies. YouTube playback also runs YouTube's player script in
the page. GitHub Pages serves the page itself and receives normal web requests.
