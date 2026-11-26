# Isaac Teng’s personal site

[IsaacTeng.com](https://isaacteng.com) · [Curriculum vitae (PDF)](isaac-teng-cv.pdf)

I study Mathematics and Physics at UCL and founded IREducation Ltd., a Hong Kong company that develops textbooks and learning software. I write the books and lead development of IRMaths and TeacherSearch.

## Books

*Advanced Statistics for Edexcel A-Level* covers the full standalone Edexcel A-Level Statistics specification (9ST0), with supplementary material for A-Level Mathematics, Further Mathematics, and STEP.

My seven-volume *Further Mathematics for CCEA A-Level* series covers the full Pure Mathematics course and every optional pathway. IREducation Inc. publishes the books. Find editions, evaluation copies, and release updates in the [IREducation textbook catalogue](https://ireducation.org/#textbooks).

## Writing

I write about Hong Kong’s economy and markets for *HKEJ Monthly* and contribute op-eds to *The Standard*. The Civil Service College licensed my column on Hong Kong’s role in the WTO and APEC for staff development. I publish English technical notes for selected columns on [Substack](https://substack.isaacteng.com).

## Projects

- [IRMaths](https://irmaths.ireducation.org/) provides lessons, practice, and assessments for Edexcel A-Level Mathematics. Its built-in [IR-Tutor](https://irmaths.ireducation.org/chatbot/) explains concepts, gives hints, and checks students’ working.
- [TeacherSearch](https://teachersearch.uk/) lets teachers use one profile to apply to schools and helps schools find candidates.
- The [Other Projects page](website-demos.html) brings together product demos and client websites, and links to my [mathematics blog archive](https://maths.isaacteng.com/).

Get in touch at [isaacteng@ireducation.org](mailto:isaacteng@ireducation.org).

## Repository and local preview

This is a static GitHub Pages site with no build step.

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Homepage with the books, commentary, and IREducation sections |
| [`website-demos.html`](website-demos.html) | Other Projects page |
| [`assets/styles.css`](assets/styles.css) | Shared stylesheet |
| [`isaac-teng-cv.pdf`](isaac-teng-cv.pdf) | Public CV linked from the homepage |
| [`CNAME`](CNAME) | Custom domain configuration |

Start the preview server from the repository root.

```sh
python3 -m http.server --bind 127.0.0.1 8000
```

Use the direct links to [the homepage](http://127.0.0.1:8000/) and [Other Projects](http://127.0.0.1:8000/website-demos.html) when previewing locally. Navigation between the pages uses extensionless URLs that Python’s server returns as 404s.
