# Complete Lesson & Publish to Git

GPT1, lesson **<LESSON_NUMBER>** has been studied and reviewed.

Please complete the lesson documentation workflow:

1. Review the lesson, conversation, and actual learning outcomes.
2. Create `notes/lesson-<NN>-english-reference-answers.md`. First inspect existing English Reference Answers notes in the same subject/track (for example, `notes/lesson-*-english-reference-answers.md`) and use one as the template. If none exist, follow the lesson's structure and include only applicable sections:
   - Section 6 – In My Own Words: English Reference Answer.
   - Section 7 – Check Questions: English Reference Answers.
   - Key Vocabulary.
   - Technical Notes.
   - Clearly state that the content is AI-prepared reference material, not the learner's own answers or evidence of independent mastery.
3. Add a Related notes link at the end of the corresponding lesson.
4. Update `progress.md`:
   - Mark the lesson as **Study and review completed**.
   - Update the total number of completed lessons.
   - Set **Next gate** to the next lesson.
   - Do not add unsolicited comments or misconceptions, or change the learner's level.
5. Self-review the complete diff:
   - Change only the three files in scope.
   - Check the content, links, progress, and consistency.
   - Do not expand the scope or modify unrelated files.
6. Commit directly to branch `main`, following the convention:
   `docs(learning): publish lesson <NN> English reference notes`
7. After committing, verify HEAD, the commit SHA, the changed-file list, and the final self-review.

Do not create a PR or force-push. Do not mark the lesson complete without confirmation that the learner actually completed it.

Report the commit SHA and self-review result when finished.
