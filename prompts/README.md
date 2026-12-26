# Prompts

The five candidate prompts, as used in the evaluation. For single-step prompts, the text is the system message, and the user message contains the engagement weights followed by the person’s items. Braces mark inputs.

| File | Prompt | Notes |
|---|---|---|
| [`1_short_paragraph.txt`](1_short_paragraph.txt) | Short paragraph | Single step |
| [`2_bulleted_summary.txt`](2_bulleted_summary.txt) | Bulleted summary | Single step |
| [`3_profile_rewrite.txt`](3_profile_profile.txt) | **Profile + rewrite (used)** | Two steps in one file: drafts a profile (summary and *Include* / *Exclude* entries), then rewrites it as a first-person description |
| [`4_distinguishing_interests.txt`](4_distinguishing_interests.txt) | Distinguishing interests | Single step |
| [`5_preference_claims.txt`](5_preference_claims.txt) | Preference claims | Extracts weighted claims, then writes them as a description |

Engagement weights, relative to a like: like 1, repost 2, reply, quote or own post 10.
