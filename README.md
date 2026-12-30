<img src="./profile-header.svg" width="100%" alt="Kritika Bhanaria — Software Engineering and Applied AI" />

<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1600&amp;color=448FD4&amp;center=true&amp;vCenter=true&amp;width=600&amp;lines=Building+ExamForge+for+IGDTUW;Exploring+Hinglish+summarization;Building+ProToolsDirectory" alt="Building ExamForge and ProToolsDirectory, exploring Hinglish summarization"></p>
<p align="center"><a href="https://kritika89898.github.io/Kritika_Portfolio/"><img src="https://img.shields.io/badge/Portfolio-11685F?style=for-the-badge" alt="Portfolio"></a> <a href="https://www.linkedin.com/in/kritika-bhanaria-434242285/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a> <a href="https://leetcode.com/u/maIEphSvuk/"><img src="https://img.shields.io/badge/LeetCode-94530B?style=for-the-badge" alt="LeetCode"></a> <a href="https://medium.com/@kritikabhanaria"><img src="https://img.shields.io/badge/Medium-222538?style=for-the-badge" alt="Medium"></a> <a href="mailto:kritikabhanariya101@gmail.com"><img src="https://img.shields.io/badge/Email-904059?style=for-the-badge" alt="Email"></a></p>

## Selected projects

### [ExamForge](https://github.com/kritika89898/ExamForge) &nbsp; · &nbsp; [Live demo](https://kritika89898.github.io/ExamForge/)

*Which topics keep showing up on exams?* I built ExamForge so IGDTUW students can find past papers by subject and use AI Studio to spot recurring topics across up to three years of questions.

<details>
<summary>How does ExamForge handle new papers?</summary>

The Express API accepts PDFs up to 10 MB and checks each file’s SHA-256 hash for duplicates. PDF.js displays the paper in the browser. The server validates Gemini’s structured response before showing suggested topics and practice questions.

</details>

### [ProToolsDirectory](https://github.com/kritika89898/protoolsdirectory) &nbsp; · &nbsp; Web development

Describe a task to search **100 browser tools** and find a step-by-step guide. I built the search interface and a review queue for community submissions.

### [FaithHinglish](https://github.com/kritika89898/FaithHinglish) &nbsp; · &nbsp; Language models

I fine-tuned Qwen to summarize Hinglish conversations in English. On **500 held-out dialogues**, preference optimization improved ROUGE-L from **30.48 to 31.75** over the LoRA baseline.

<details>
<summary>What changed after preference optimization?</summary>

| Training method | ROUGE-L |
| --- | ---: |
| LoRA baseline | 30.48 |
| With preference optimization | 31.75 |

The 1.27-point gain measures overlap with reference summaries. Checking whether each summary preserves who said what takes a separate evaluation.

</details>

## Technologies

<img src="./assets/stack.svg" width="100%" alt="C++, Python, JavaScript, TypeScript, React, Next.js, Node.js, Express, FastAPI, SQL, PyTorch and Git">

[Explore my C++ solutions →](https://github.com/kritika89898/DSA)

## Technical writing

- [Design a University Event Booking System](https://medium.com/@kritikabhanaria/design-a-university-event-booking-system-c7de4bd9970d)
- [20 Most Asked SQL Interview Questions](https://medium.com/@kritikabhanaria/20-most-asked-sql-interview-questions-f6563c5d86d5)

<details>
<summary>Which events did student 101 register for? View the SQL query</summary>

```sql
SELECT s.name, e.event_name
FROM Students AS s
JOIN Registrations AS r ON s.enrollment_no = r.enrollment_no
JOIN Events AS e ON r.event_id = e.event_id
WHERE s.enrollment_no = '101';
```

</details>

## GitHub activity

<a href="https://github.com/kritika89898?tab=repositories"><img src="./assets/stats.svg" width="100%" alt="Public repository statistics and primary languages"></a>

### Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/snake-dark.svg">
  <img src="./assets/snake-light.svg" width="100%" alt="Snake moving through my GitHub contributions">
</picture>
