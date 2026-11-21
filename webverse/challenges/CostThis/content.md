---
source: WebVerse
title: CostThis
difficulty: easy
tags: Path Traversal, File Read
summary: The attacker is able to identify the site is using a php backend. Several of the endpoints query "/?page=pages/filename.php", which is vulnerable to Path Traversal.
target: https://dashboard.webverselabs-pro.com/events/costthis
platform: https://webverselabs-pro.com/
---
! CostThis built their site fast and cheap the week they launched: one little router that stitches every page together from templates sitting on disk, shipped in an afternoon and never touched again. It still runs the whole marketing site today. Somewhere on that server is a flag, and the way to reach it has been sitting in plain sight in the address bar the entire time. Read the site the way an attacker would and pull the flag off the box.

## [01] Mapping the Site

On the landing page, we see our target provides a few services such as auditing services. 
![Landing page.](./images/landing.png)

The contact form jumps out immediately, as it's seemingly the only place we can interact with the site for now. I sent some basic **Cross Site Scripting (XSS)** payloads in the form to see if anything comes back, but nothing turned up.
![Contact form.](./images/contact.png)

Looking around the site some more, we are able to find the team that provides these services. This gives us a list of potential users, and remembering from the contact form, the high level layout of their email scheme. `name@costthis.example`. This is definitely worth nothing.![Gathering user/employee information.](./images/team.png)

As far as what the site gives us, there isn't much else to go off of. Let's take a deeper look, beyond the browser. Before I started engaging with the target I added it to my scope in Burp. I let all of my traffic run through it giving me a map of the site underneath the hood. One thing immediately stands out. There are quite a few endpoints that are querying `/?page=pages/x`. This is a common pitfall for attacks such as **Path Traversal** and **Local File Inclusion (LFI)**.
![Sitemap from Burp.](./images/sitemap.png)

## [02] Finding the Path Traversal Vulnerability

We can grab any one of the requests that asks for the `?pages=pages/` and send it to the Repeater function in Burp. This will allow us to modify the request over and over with ease. Trying the classic `../../../../etc/passwd` traversal, we get a 403 error.
![403 on the initial /etc/passwd request.](./images/403.png)

We now should add back the `pages/` directory and try again.
![Loading the /etc/passwd file.](./images/passwd.png)

The backend logic diffs between the two, and we found a **Path Traversal** vulnerability, as well as a user account `costthis`. We can check for common flag locations such as `/home/user/flag.txt` and `/flag.txt` first before we start digging incase of a quick hit. One of them gives us the loot.
![Retrieving the flag.](./images/flag.png)
