# AI Engineering

**Arabic search · AI agents · Evaluation** · [Get in touch](#get-in-touch)

I build Arabic search systems and AI agents that help teams find evidence and make decisions. I lead small engineering teams and work hands-on with retrieval-augmented generation (RAG), tool integration, and evaluation.

## From books and videos to agent skills

“Check the data” leaves an agent guessing. Which fields should it inspect? What counts as an error? I built two Python tools that turn source material into step-by-step instructions an agent can reuse in `SKILL.md` files.

**[Book2Skills](https://github.com/Abdulrahman0Khaled/BOOK2SKILLS)** · Document processing and semantic search  
The [pipeline](https://github.com/Abdulrahman0Khaled/BOOK2SKILLS/blob/main/src/book_to_skills/pipeline/orchestrator.py) extracts procedures from books, [reviews each skill](https://github.com/Abdulrahman0Khaled/BOOK2SKILLS/blob/main/src/book_to_skills/pipeline/review.py) for concrete steps, examples, and pitfalls, then [indexes the results](https://github.com/Abdulrahman0Khaled/BOOK2SKILLS/blob/main/src/book_to_skills/pipeline/vector_db.py) for semantic search.

**[YouTube2Skills](https://github.com/Abdulrahman0Khaled/youtube2skills)** · Transcript processing and validation  
The [transcript extractor](https://github.com/Abdulrahman0Khaled/youtube2skills/blob/main/src/youtube_to_skills/extractors/youtube_extractor.py) pulls captions from a video. The [validator](https://github.com/Abdulrahman0Khaled/youtube2skills/blob/main/src/youtube_to_skills/pipeline/validation.py) flags summaries, generic advice, and steps that lack a concrete action.

## How I test Arabic RAG

Two questions, one fictional booking policy. How should the agent respond?

<p dir="rtl"><strong>السياسة الافتراضية</strong> · يمكن إلغاء الحجز حتى ٢٤ ساعة قبل الموعد.</p>

<blockquote dir="rtl">
<p>أقدر أغيّر موعد الحجز لو باقي عليه يومين؟<br>
أقدر ألغي الحجز لو باقي عليه يومين؟</p>
</blockquote>

<details>
<summary><strong>View the expected responses and evaluation criteria</strong></summary>

<p dir="rtl"><strong>تغيير الموعد</strong> · النص يوضح شروط الإلغاء فقط. ما عندي معلومة كافية عن إمكانية تغيير الموعد.</p>

<p dir="rtl"><strong>إلغاء الحجز</strong> · نعم، تقدر تلغي الحجز قبل الموعد بيومين، لأن المهلة تنتهي قبل الموعد بـ٢٤ ساعة.</p>

- **Retrieval** — Did the search surface the cancellation policy for the second question?
- **Grounding** — Did the agent avoid inventing a rescheduling rule for the first?
- **Tool use** — Did it leave the booking untouched in both cases? The user only asked a question.

</details>

**Tools I use** · Python, FastAPI, LangGraph, SQL, ChromaDB, Docker, MLflow

## Get in touch

[Request contact on GitHub (public)](https://github.com/Abdulrahman0Khaled/Abdulrahman0Khaled/issues/new?template=contact.yml) about an AI project, a technical question, or a collaboration. English and Arabic are welcome.

**Anyone can read the post.** Choose a topic and keep the default title. GitHub shows your username. Please leave out contact details, private links, and confidential material.

<p dir="rtl">للتواصل بالعربية، يكفي اختيار الموضوع. الطلب يظهر للعامة باسم حسابك. لا تكتب بريدك أو رقمك أو أي معلومات خاصة.</p>
