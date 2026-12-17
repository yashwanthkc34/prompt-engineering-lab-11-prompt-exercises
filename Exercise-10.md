# Exercise 10: Prompt Gallery & Evaluation

## 1. Summarization
* **Real-World Task:** Summarizing a long engineering lecture note on Thermodynamics.
* **Templates Tested:**
  * *Template 1:* "Summarize the following lecture note in 5 bullet points."
  * *Template 2:* "Write a 100-word summary highlighting only key concepts."
  * *Template 3:* "Summarize this text as if explaining to a 10th-grade student."
* **Recorded Outcomes & Most Effective Template:**
  * **Template 1** was most effective for exam revision because bullet points visually separate key laws and formulas for quick scanning. **Template 3** worked best when building initial intuition for a difficult topic.

---

## 2. Information Extraction
* **Real-World Task:** Extracting team member names and their assigned roles from a project report.
* **Templates Tested:**
  * *Template 1:* "List only the names of students from this project report."
  * *Template 2:* "Extract names and match them with their roles (e.g., Team Leader, Designer). Present in a table."
  * *Template 3:* "Identify key contributors from this report and categorize by responsibility."
* **Recorded Outcomes & Most Effective Template:**
  * **Template 2** was clearly the best because specifying an explicit output structure (`Present in a table`) eliminated narrative filler and mapped every student directly to their role.

---

## 3. Paraphrasing
* **Real-World Task:** Rewriting a technical abstract into spoken slides for a seminar presentation.
* **Templates Tested:**
  * *Template 1:* "Paraphrase the following paragraph in simpler language."
  * *Template 2:* "Rewrite this text in formal academic style."
  * *Template 3:* "Rephrase this paragraph for a 2-minute class presentation."
* **Recorded Outcomes & Most Effective Template:**
  * **Template 3** worked best because specifying the delivery context (`2-minute class presentation`) adjusted the pacing and sentence length so it could be spoken naturally.

---

## 4. Question Answering
* **Real-World Task:** Preparing quick conceptual answers for a viva voce exam.
* **Templates Tested:**
  * *Template 1:* "Answer this question in one line."
  * *Template 2:* "Give a detailed answer with an example."
  * *Template 3:* "Answer as if you are a teacher explaining to students."
* **Recorded Outcomes & Most Effective Template:**
  * **Template 2** was most effective for viva preparation because examiners typically ask for a clear definition followed immediately by a practical example.

---

## Reflection
Small changes in prompt phrasing—such as specifying the **output format** (table vs. bullet points), **target audience** (10th-grade student), or **usage context** (2-minute presentation)—dramatically improve the usefulness and completeness of AI responses without needing longer prompts.
