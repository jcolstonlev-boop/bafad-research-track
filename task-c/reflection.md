# Task C — Research Reflection

> **BAFAD Accelerated Research Track · Fall 2026**
> Complete **after** finishing Tasks A and B.

---

## Instructions

Write your responses directly in this file (replace the placeholder text).
Aim for **150–200 words total** across both questions.
Be specific — reference your actual experience with the data and code.

---

## Question 1 — Connecting the Work to Research

*After completing Tasks A and B, how does hands-on data exploration relate to the research problem described in **Anomaly Detection in Tactical Sensor Streams** (the document you read before the Canvas quiz)?*

Consider: What patterns did you observe in the SMAP data? How might those patterns complicate or inform the design of an autoencoder-based anomaly detector?

**Your response (75–100 words):**

> In Task A, I examined 500 SMAP observations across 25 telemetry channels and found that only 4.8% were classified as anomalies. I also noticed that normal and abnormal readings sometimes overlapped, making it difficult to identify anomalies using a single channel. In Task B, I learned how statistical summaries and visualizations help identify patterns and distributions. These experiences relate to tactical sensor streams because an autoencoder must learn normal patterns across multiple channels to detect unusual behavior without incorrectly classifying normal variations as anomalies. 

---

## Question 2 — Self-Assessment of Readiness

*What specific gaps in your current knowledge — Python skills, statistics concepts, or ML background — do you expect to encounter if you join the research group? What is your plan for addressing them?*

Be honest. There are no wrong answers — this helps us plan the onboarding schedule.

**Your response (75–100 words):**

> My biggest knowledge gap is my experience with Python programming, particularly understanding syntax, debugging errors, and translating R code into Python. I also need to strengthen my understanding of statistical concepts and machine learning, especially how autoencoders work. During Task B, I found the pandas groupby function useful for organizing and analyzing data. My plan is to improve through regular Python practice, reviewing statistical concepts, studying machine learning fundamentals, and working with real datasets. I am willing to learn and develop the skills necessary to contribute to the research group.

---

*Submission: commit this file to your fork and include it in the GitHub repo URL you submit on Canvas.*
