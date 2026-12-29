# Patterns to scan for

Scan a finished draft for these patterns and rewrite each match. A match prompts a check, not an automatic deletion. Keep the wording when it is literal, accurate, and needed.

## Words and phrases

- **AI vocabulary.** additionally, crucial, delve, enduring, enhance, foster, garner, interplay, intricate, landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore, vibrant. Use the plain word or delete it.
- **Inflated words.** "utilize" and "leverage" become "use", "facilitate" becomes "help", "numerous" becomes "many".
- **Business jargon.** "navigate" (a problem) becomes "handle", "circle back" becomes "return to", "deep dive" becomes "review", "unpack" becomes "explain", "align on" becomes "agree on", "low-hanging fruit" becomes "easy fixes". Delete "moving forward" and "at the end of the day". Replace "move the needle" with the metric that changes and "game-changer" with the specific effect.
- **Fancy ways to say "is" or "has".** "serves as", "stands as", "boasts", "features". Use "is" or "has".
- **Filler phrases.** "in order to" becomes "to", "due to the fact that" becomes "because", "in the event that" becomes "if". Delete "it is important to note that".
- **Throat-clearing openers.** Phrases that announce a point before making it, such as "Here's the thing", "The short answer is", "To be clear", "It turns out", and "So," or "Look," at the start of a paragraph. Delete the opener and start with the point.
- **Emphasis crutches.** Tags that insist a point is strong, such as "Seriously.", "Read that again.", "Make no mistake", or "and that's the whole story". Delete them. If the reader needs to know why something matters, state the reason.
- **Meta-commentary.** Sentences about the text instead of the subject, such as "Let me break this down", "Below, we'll look at", "More on that later", or "This section covers". Delete them and present the content. Headings already show the structure.
- **Performative sincerity.** Claims of honesty, difficulty, or importance that replace evidence, such as "Trust me", "I'll be honest", "This is hard, and that's the point", or "This really matters". Show the difficulty or importance with a fact, or delete the sentence.
- **Metaphor nouns.** wedge, wedge in (add), vector (way, method), locus, vantage, nexus, harness as a metaphor, bedrock, scaffolding as a metaphor, modality, paradigm, gold-plating (more than the job needs), ratchet as a metaphor (a limit that only tightens), evacuate for moving code (move out), endgame (the last phase), north star, flywheel. Use the concrete word. Keep a word when it is the literal technical name, such as a test harness or a vector of numbers.
- **Trailing -ing phrases.** ", highlighting the need for...", ", ensuring reliability", ", reflecting a broader shift". Delete the phrase, or state the claim in its own sentence with its evidence.
- **Vague attributions.** "Experts believe", "industry reports suggest", "some critics argue". Name the source or delete the claim.
- **Adverbs that prop up weak verbs.** "runs quickly" and "significantly improves" need a stronger verb or the number: "is fast", "cuts p95 latency from 800 ms to 200 ms".
- **Intensifiers and softeners.** Words such as very, really, basically, truly, simply, actually, and just add emphasis or modesty without information. Delete them. Keep one when removing it changes the meaning, as in "the job just finished" (a moment ago).
- **Lazy extremes.** "Always", "never", "everyone", and "nobody" used as emphasis rather than as a measured scope. Replace the sweeping claim with its actual scope or a number: "Everyone hits this bug" becomes "Three of the last five deploys hit this bug." Keep the word when it is literally true, as in "The function always returns a promise" or "Never commit secrets."

## Sentences

- **Dense sentences.** If the reader has to reread a sentence to parse it, split it or drop clauses. Keep one idea per sentence.
- **Passive voice.** "is/are/was/were + past participle" often hides the actor. "Queries are validated" becomes "The compiler validates queries." Keep the passive only when the actor is unknown or does not matter.
- **Stacked hedges.** "could potentially possibly be argued that it might" becomes "may". Hedge once, where the uncertainty is real. Keep any qualification the claim needs.
- **Forced groups of three.** Do not group items in threes for rhythm. Use the number of items that exist.
- **Synonym cycling.** Pick one term for each concept and repeat it. Do not alternate "the service", "the backend", and "the API" for the same thing.
- **Vague declaratives.** Sentences that call something significant, serious, or structural without naming it, such as "The impact is significant" or "This raises serious concerns". Name the impact or concern, or delete the sentence.
- **Contrast formulas.** A negation followed by the real point, such as "The issue isn't speed, it's correctness", "This is less about X and more about Y", or "X stops being a tool and becomes a habit". State the point directly. Keep a contrast when both sides convey information the reader needs. "Not only X but also Y" usually adds two facts rather than contrasting them: drop the formula and keep both facts, so "The migration needs not only a schema change but also a backfill" becomes "The migration needs a schema change and a backfill."
- **Dramatic fragments and negative listing.** A run of short fragments for effect ("Fast. Cheap. Done.") or a list of what something is not before what it is ("No migration. No downtime. Just a flag flip."). State the point in one complete sentence.
- **Rhetorical setups.** A question that the next sentence answers ("So why does this matter? Because..."), a prompt such as "Consider this:" or "Picture this:", and reassurance such as "And that's fine." Make the statement instead.
- **Punchy paragraph endings.** Do not end paragraphs with a short summary line or zinger. End a paragraph when its last fact is stated.

## Chat replies

- **Chatbot phrases.** "I hope this helps!", "Let me know if you have questions", "Of course!", "Certainly!", "Found the smoking gun!". Delete them.
- **Sycophancy.** "Great question!", "You're absolutely right!". Respond to the content directly.

## Formatting

- **Bold overuse.** Bold only what the reader must not miss. Do not bold every proper noun, product name, or acronym.
- **Inline-header lists.** A bold label and colon that restates the line is a tell: "**Performance:** Performance improved by 20%." Rewrite it as a plain sentence. A bold lead-in that ends in a period, names the item, and is followed by new detail is fine: "**Schema in TypeScript.** Tables live in one file."
- **Title case headings.** Use sentence case: "Rate limits and retries", not "Rate Limits and Retries".
- **Decorative emoji.** Remove emoji from headings and bullets.
- **Em dashes.** Do not use em dashes. End the sentence, or use a comma, colon, or parentheses.
- **Curly quotes.** Use straight quotes (`"` and `'`), not curly quotes.
