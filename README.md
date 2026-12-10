# pn849222-hub.github.io

Personal page of Nguyễn Vũ Trường Phúc (Ben), a backend and data developer in Ho Chi Minh
City and co-founder of VANG LAI.

Live at https://pn849222-hub.github.io/

## What's here

- `index.html`, `styles.css`: one static page, no build step.
- `motion.js`: about 50 lines of plain JavaScript that turn scroll position into a `--p` value
  from 0 to 1 for each `[data-scroll]` section. The CSS reads it to fade the hero and pin the
  pipeline story. The projects come first and stack vertically, image left and right in turn.
  With reduced motion every section shows its finished state; without
  JavaScript the page reads top to bottom.
- `assets/`: the photo (two-tone), a chart from the job-market project, a Swagger screenshot of
  the job-market API, a screenshot of VANG LAI running locally on demo data, and the spa chatbot's
  web chat, and the spa chatbot demo clip (`spa-chatbot-zalo.mp4`, 720x1280, 42 s, Vietnamese
  captions; the 1440 master is kept outside the repo) with its poster frame.
- `spa-chatbot/`: the spa chatbot project page, with the demo clip; the live demo is offered by
  email, since it runs on a home machine.
- `cv/`: the CV as a page (`cv/index.html`, `cv/cv.css`). Its `@media print` block is the PDF's
  layout: white, one A4 page.
- `Nguyen-Vu-Truong-Phuc-CV.pdf`: the one-page CV, printed from `cv/`. Do not edit it by hand.

## Editing

Change the text in `index.html` and update the date in the footer. Images are WebP, sized for
a 2x display.

After changing the CV, print the PDF again from the page, so the two never differ:

```bash
python3 -m http.server 8791 --bind 127.0.0.1 &
google-chrome-stable --headless --no-pdf-header-footer --virtual-time-budget=10000 \
  --print-to-pdf=Nguyen-Vu-Truong-Phuc-CV.pdf http://127.0.0.1:8791/cv/
pdfinfo Nguyen-Vu-Truong-Phuc-CV.pdf | grep Pages   # must say 1
```
