---
title: "Free Exam Marks Tracker With Google Sheets and Gemini"
slug: "exam-marks-tracker-google-sheets"
description: "How I built a free exam marks tracker: scan a marks sheet, let Gemini read the roll number and marks, check every value, and write it to Google Sheets."
date: 2026-11-29T22:25:23+05:30
lastmod: 2026-11-29T22:25:23+05:30
draft: false
categories: ["What I Built"]
clusters: []
tags: ["app-dev-log", "google-apps-script", "google-sheets", "gemini-api", "edtech"]
images: ["/images/exam-marks-tracker-hero.png"]
thumbnail: "/images/exam-marks-tracker-hero.png"
references:
  - title: "Google Apps Script: Web apps"
    url: "https://developers.google.com/apps-script/guides/web"
  - title: "Google Apps Script: Quotas and limitations"
    url: "https://developers.google.com/apps-script/guides/services/quotas"
  - title: "Gemini API: Image understanding"
    url: "https://ai.google.dev/gemini-api/docs/image-understanding"
faq:
  - q: "Does the Exam Marks Tracker need a login?"
    a: "Students do not need a login. Creating exams and viewing the submissions list need a shared faculty key. The trade-offs are explained in the post."
  - q: "How accurate is the handwriting reading?"
    a: "It is best effort. Gemini pre-fills the roll number and marks, every field stays editable, and the Submit button only unlocks after you confirm that you checked the values against the physical sheet."
  - q: "What if the scanner cannot read my marks sheet?"
    a: "Use Enter Marks Manually. The same marks grid opens with empty fields, and the totals are computed the same way."
  - q: "What happens if the same roll number is submitted twice?"
    a: "The existing row is updated instead of duplicated. A field you leave blank is not sent, so a correction never overwrites marks that someone else already entered."
  - q: "Are half marks supported?"
    a: "Yes. Every mark must be a multiple of 0.5 and no more than that field's maximum. The final total is rounded up only if the raw total is not already a whole number."
  - q: "Does the Gemini API key reach the browser?"
    a: "No. The key is stored in Apps Script Script Properties, and the browser only talks to my Apps Script backend, which calls Gemini on its behalf."
---

After an exam is evaluated, every student's per-question marks are already written on their answer sheet by hand. Getting those numbers from paper into the spreadsheet that calculates attainment is the slow, error-prone step: 23 small numbers per student, half-marks included, for a whole class.

The **Exam Marks Tracker** shortens that step. It is a free app at [marks.chandrashaker.in](https://marks.chandrashaker.in), part of my [apps portal](https://apps.chandrashaker.in), and it writes each student's marks straight into the Google Sheet that already does the calculation. It reuses the architecture of my earlier [Student Achievement Tracker](/posts/student-achievement-tracker-google-sheets-backend/): a static installable PWA, an Apps Script backend, Google Sheets for storage and Gemini's vision model for reading photos.

## What the app does

You pick an exam, then scan or upload a photo of the marks sheet, or skip the photo and enter marks manually. A review screen lets you rotate the photo and crop it to the marks area. Gemini reads the boxed roll number and, as a best effort, every question's marks. You check each value against the physical sheet, tick a confirmation box, and submit. One row lands in that exam's tab in the Sheet.

{{< img-row >}}
![Exam Marks Tracker home screen in Student mode with a sample exam selected and the Scan, Upload and Enter Marks Manually buttons](/images/exam-marks-tracker/student-home-sample-exam.png "Student mode home screen") | Screenshots use sample data, not real students.
{{< /img-row >}}

The pieces fit together like this. The app talks only to my Apps Script web app, and Apps Script is the one place that holds secrets and does the checking.

![Architecture diagram: the Exam Marks Tracker app sends photos and marks as JSON to a Google Apps Script web app, which checks the faculty key, validates marks, holds the Gemini API key, calls the Gemini API to read the photo and writes rows to a Google Sheet](/images/exam-marks-tracker/architecture.svg "How the app, Apps Script, Gemini and the Sheet connect")

Faculty mode needs a shared faculty key. It adds creating an exam, scanning a student's sheet on their behalf, and a list of submissions that can be opened and edited.

{{< img-row >}}
![Exam Marks Tracker Create Exam screen with a sample exam name, subject and a maximum mark for every sub-question](/images/exam-marks-tracker/faculty-create-exam.png "Creating an exam with a maximum for every sub-question") | 1. Create an exam
![Exam Marks Tracker faculty submissions list showing five sample roll numbers with final totals and status](/images/exam-marks-tracker/faculty-submissions-list.png "The faculty submissions list") | 2. Review submissions
{{< /img-row >}}

## The marks sheet it understands

The format is the internal-exam pattern I work with, and the app encodes it directly. Only the maximums are configurable:

- **Q1** has ten sub-questions, a to j, and every one is worth the same maximum.
- **Q2 to Q7** each have an a and a b part, and each part has its own configurable maximum. A maximum of 0 means that part is not used in this exam.
- Only the **best 4 of the 6** subjective question totals count.
- **Assignment** is one extra mark.

Here is the arithmetic for the sample sheet used in the screenshots (sample data, not a real student):

| Part | Marks |
|---|---|
| Q1 a to j (objective total) | 8 |
| Question totals Q2 to Q7 (a + b) | 4.5, 4.5, 4, 3, 4, 2.5 |
| Best four of those six | 4.5 + 4.5 + 4 + 4 = 17 |
| Assignment | 4.5 |
| Raw total | 8 + 17 + 4.5 = 29.5 |
| Final total | 30 |

The rounding happens only at the very end: a whole number stays as it is, anything else rounds up, so 29.5 becomes 30. The app shows the photo beside the fields so you can check as you go, and the totals update live while you enter marks. Here are both halves of the marks entry screen for the sample sheet:

{{< img-row >}}
![Exam Marks Tracker marks entry screen with the sheet photo, the roll number and the Q1 marks pre-filled by Gemini](/images/exam-marks-tracker/marks-entry-photo-roll-number-q1.png "Roll number and Q1 marks pre-filled from the photo") | 1. Photo, roll number and Q1 as read by Gemini
![Exam Marks Tracker marks entry screen showing Q2 to Q7 totals, the final total of 30 and the confirmation checkbox](/images/exam-marks-tracker/marks-entry-totals-and-confirmation.png "Live totals and the confirmation checkbox") | 2. Q2 to Q7, live totals and the confirmation box
{{< /img-row >}}

## The roll number comes first

The roll number is the priority field, because a wrong roll number puts marks on the wrong student's row. It is printed in a boxed grid, one character per box, so the prompt tells Gemini to read it character by character, left to right. If it is illegible, the instruction is to return nothing rather than invent a plausible-looking number. There is no roster to validate against, so the field stays an editable text box that the person entering marks must check, as in the first marks entry screenshot above.

The handwritten marks come second. The prompt treats them as lower confidence and gives Gemini some firm rules:

- Return an empty value for anything blank, crossed out or illegible. An empty answer is correct and expected most of the time.
- Read Q1 a to j independently. Never fill all ten with one repeated value unless each is actually written.
- Look carefully for half marks such as 0.5 or 1.5 before assuming a whole number.
- Never infer a mark because an answer looks complete. Report only what is written.
- If the photo is not a legible marks sheet at all, return empty for every field.

## The model change that mattered

My first version used a lightweight Gemini model. It was fast, but on handwriting it tended to fabricate: it filled the ten Q1 fields with one repeated value and read half marks as whole numbers. Several other model names I tried were unavailable, overloaded or had no free quota at the time. I settled on a stronger Flash model that works on the free tier, and in my tests on sample sheets, it respected blank fields and read more half marks correctly.

The app also helps the model. Gemini reports whether the photo is rotated by 0, 90, 180 or 270 degrees, and the review screen straightens the preview to match, with manual rotate buttons as a backup. A **Crop / Zoom** step lets you draw a box around just the roll number and the marks, and the crop is enlarged before it is sent, because small handwriting reads far better when it fills more of the image. The backend also retries briefly when Gemini returns a temporary overload error.

{{< img-row >}}
![Exam Marks Tracker review screen showing a photographed sample marks sheet with Rotate 90, 180 and 270 buttons and a Crop / Zoom button](/images/exam-marks-tracker/preview-rotate-and-crop-buttons.png "Rotate and crop before reading") | 1. Review and rotate
![Exam Marks Tracker crop screen with a box drawn around the roll number and the marks on a sample sheet](/images/exam-marks-tracker/crop-to-marks-area.png "Drawing a tight box around the roll number and marks") | 2. Crop to the marks
{{< /img-row >}}

## Rules the app never breaks

- **The backend recomputes everything.** The confirmation checkbox in the UI is a review step, not the real guard. On submit the server validates every mark and recalculates every total itself.
- **Marks are multiples of 0.5 and capped.** A value above that field's maximum is rejected.
- **A blank field is not zero.** It is simply not sent, so correcting one mark never overwrites the others. Only a brand-new row starts its empty cells at zero.
- **Rows are keyed by roll number.** Submitting the same roll number again updates that row in place.

![Exam Marks Tracker showing the error messages Must be a multiple of 0.5 and Exceeds max of 2 on two mark fields](/images/exam-marks-tracker/validation-error-half-marks-and-max.png "Field errors appear as you type")

## Students and faculty can both enter marks

My first version let only faculty enter the subjective marks Q2 to Q7, on the assumption that students would only know the objective ones. That was wrong. The evaluator has already written every mark on the sheet before anyone scans it, so a student transcribing their own sheet can read all of them. I removed the restriction. The only faculty-only field is Status.

I also changed my mind about Q1. I first collapsed it into a single field, then reversed that, because students do not score the same on all ten sub-questions.

## Privacy, in plain words

- **Stored:** the roll number, per-question marks, totals and status.
- **Where:** that exam's tab in a Google Sheet owned by the faculty member.
- **Who can see the submissions list:** only faculty with the key.
- **The Gemini API key** never reaches the browser.
- **Meant for use within a class.**
- **Photos:** the marks-page photo is sent to Google's Gemini API to be read and is not saved by the app. This app uses the free tier of the Gemini API, and Google's terms for the free tier allow Google to use submitted content to improve its products, and human reviewers may read it. So crop to the marks area and avoid capturing anything else on the page.

## What I gave up

The app is open by design, for a trusted class. Students submit without a login, which is the same trade-off I explained in [why the certificate tracker has no login system](/posts/student-achievement-tracker-google-sheets-backend/#why-no-login-system). Creating exams and viewing the submissions list need a shared faculty key. Someone who knows a roll number could still resubmit it, so faculty review the Sheet after submission. It is not suitable for private or high-stakes data.

Two smaller limits: with no roster, a mistyped roll number creates a new row instead of an error, which is why the review step matters, and a Sheet plus Apps Script has [quota limits](https://developers.google.com/apps-script/guides/services/quotas) that a single class will not come close to.

## Try it

<!-- optional: Sheet screenshot by Chandra -->

The app is live at [marks.chandrashaker.in](https://marks.chandrashaker.in), and the [apps portal](https://apps.chandrashaker.in) lists my other tools. I'm [Chandra Shaker](/about/), an engineering teacher, and I write these build notes so other teachers can borrow what works.
