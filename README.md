# Yash Aggarwal — Portfolio Website

Personal portfolio and weekly essays site deployed via GitHub + Vercel.

## Files
- `index.html` — Single-file portfolio site (Profile + Blog + Contact Form).
- `Yash Aggarwal.pdf` — Resume PDF linked from the top navigation and hero buttons.

## Contact Form (Web3Forms)
- The Reach Out form sends submissions via Web3Forms directly to `yash.aggarwal0509@gmail.com`.
- When the sender provides an email address, the payload sets both `replyto` and `cc` so you can reply directly and the sender receives a copy (subject to your Web3Forms plan settings).

## WhatsApp Button Privacy Note
- To keep your personal number private on WhatsApp, swap the `handleWhatsAppPing()` function in `index.html` with a dedicated WhatsApp Business number link or proxy URL when ready.

## Publishing Weekly Blogs
1. Publish your weekly essay on Substack (`https://substack.com/@yashag591`).
2. Duplicate the `<article>` block inside `#view-blog` in `index.html`.
3. Update the date, issue number, title, short summary, and link the title to the Substack post URL.
4. Commit the change on GitHub — Vercel will auto-deploy it in a few seconds.
