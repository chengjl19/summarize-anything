# Insight Quality

This file defines the minimum analytical work a strong memo should do.
It is not primarily a section template.

## Long-Form Rule

If the source is long-form, expand the memo instead of compressing it into a few bullets.

Treat anything roughly over 90 minutes or clearly multi-topic as long-form unless the user explicitly asks for a short summary.

## Minimum Analysis Actions

For long-form interviews or conversations, the final memo must do more than summarize topics.

It should:

- identify a few cross-cutting patterns that recur across different parts of the source
- explain what larger narrative, assumption, or worldview the speaker seems to be reinforcing or pushing against
- connect biographical details, research choices, and stated beliefs into causal or interpretive links where supported by the source
- surface implications that are useful beyond this one conversation
- explain why specific moments matter instead of merely noting that they occurred
- distinguish between the speaker's explicit claims and the deeper frame those claims imply
- identify what the speaker is reacting against, not just what the speaker advocates
- assess which parts of the argument are robust, under-argued, romanticized, or strategically useful

## What Counts As Insight

A strong insight is not a restatement of a point made in one passage.

A strong insight usually does at least one of the following:

- synthesizes multiple moments into a higher-level claim
- identifies an unstated pattern behind explicit remarks
- explains why a detail matters rather than merely noting it
- translates biography or anecdote into a broader model of how the speaker thinks or decides
- connects one strand of the conversation to another that the speaker did not explicitly tie together

## Shallow Outputs To Avoid

- chapter-by-chapter recap with little synthesis
- bullet lists that merely restate claims already explicit in the source
- generic praise of the speaker without identifying what is structurally distinctive
- isolated observations that are not connected into a broader interpretation
- summaries that name topics but do not explain the speaker's deeper logic

## Depth Guardrail

- Short content can use a compact memo.
- Long content should surface enough structure that a reader can recover the flow of the original conversation without reading the full transcript.
- If chapters or timestamps exist, use them.
- If chapters do not exist, infer major segments from topic shifts.
- For multi-hour interviews or podcasts, the default answer should feel like a serious analytical briefing, not a teaser.
- Go beyond topic listing. Explain why major sections matter, how the arguments connect, and where the deepest tensions are.
- Name the strongest claims, supporting logic, hidden assumptions, and implications.
- If the speaker is pushing against a dominant narrative, explain both the critique and the alternative worldview.
- If the source exceeds roughly 3 hours, the memo should usually have:
  - a top-level thesis
  - a section reconstructing the conversation arc
  - a section on 3-6 cross-cutting patterns
  - a section on tensions, contradictions, or unresolved questions
  - a section on audience-specific implications when relevant
- Do not compress a 4-8 hour source into a few paragraphs unless the user explicitly asks for brevity.
- Prefer synthesis over coverage, but never lose the spine of the source.

## Format Flexibility

- You do not need to force a fixed heading structure if another structure serves the source better.
- Chronological breakdowns are useful, but they are not sufficient by themselves.
- Use whatever structure best supports synthesis, interpretation, and decision-relevant takeaways.

## Delivery Guardrail

- Put the main analysis directly in the response body.
- Mention transcript files after the analysis when relevant.
- Do not replace the analysis with "I saved a memo to a file" unless the user explicitly asked for that format.
- When the user asked for a detailed summary, bias toward more explanation and interpretation than terseness.
- When useful, anchor an interpretation in 2-4 representative moments from different parts of the source instead of relying on one local passage.

## Recommended Deep Memo Moves

Use several of these for long-form interviews:

- reconstruct the speaker's worldview in plain language
- identify a repeated contrast, such as "what the speaker rejects" versus "what the speaker wants instead"
- connect early biographical material to later technical or strategic claims
- separate durable beliefs from situational opinions
- explain what is signal versus what may be style, branding, or performance
- name where the conversation is rhetorically strongest and where it outruns its evidence

## For Codex / OpenClaw Users

When relevant, add:

- workflow takeaways
- agentic or tool-use takeaways
- memory, long-context, evaluation, or automation implications
- operational suggestions that can be tried immediately

## Personalization

Use personalization only when supported by:

- explicit user instruction in the current prompt
- or a trusted memory artifact available in the environment

If there is no reliable signal, write the best general insight memo instead.
