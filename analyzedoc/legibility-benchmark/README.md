# Legibility Frontier — where vision models stop reading (Japanese documents, v1)

One Japanese invoice, rendered on a fixed 2480×3508 canvas, degraded through seven
simulated scan resolutions (300 → 25 dpi). Twelve fields across four font tiers
(28 pt title down to 7.5 pt fine print). **94 vision model variants, 5 repeats each,
14,476 jobs — final state: 14,476 completed, 0 unparseable outputs.**

The question is not *which model is best*. It is **where each model stops reading —
and what it does after that: leave the field blank, or fabricate a plausible value.**

> **Pricing note (2026-11-06):** AnalyzeDoc is now billed by the AI model's input and output tokens
> instead of per page. Credit figures in this README use the per-page rates in effect when each run
> was made (until 2026-11-05). Under token billing, a page costs its input tokens (image, any PDF text,
> and instructions) at the model's input rate plus the output tokens at its output rate — see
> [Credits & Pricing](https://gw.portal.ldxhub.io/credits-and-pricing).

![Body-tier fabrication heatmap](results/2026-12/heatmap.png)

## Headline findings (2026-07 run)

1. **"@low" means different things per provider.** `google/gemini-3.5-flash@low`
   (16 credits/page) read the 10.5 pt body tier correctly at **every** ladder step down
   to 25 dpi with **zero fabrications** — under the same conditions where every
   OpenAI/Azure `@low` variant collapsed at L0. The difference is the providers'
   internal downscaling, not the ladder.
2. **`@low` accuracy is non-monotonic in source quality.** Most GPT `@low` variants read
   a 70 dpi scan *better* than a 300 dpi original (e.g. body accuracy 42% at L0 → 70%+ at
   L3–L4). Our resampling acts as an anti-alias filter for the provider's own aggressive
   downscale. Practical oddity: if you must use `@low`, pre-blurring can help.
3. **After collapse, models split into fabricators and blankers.** At 25 dpi, most GPT
   `@high` variants fill 75–100% of unreadable body fields with plausible fabrications.
   `openai/gpt-5.6-terra@high` is the outlier: 96% of its failures are blanks (4%
   fabricated). Anthropic and Google models fail less and fabricate less (0–26%).
4. **Same model, different gateway, different eyes.** `gpt-5.6-sol@high` reads the
   7.5 pt fine tier at 100% through L2 via OpenAI, but starts at 92% and degrades
   immediately via Azure — consistent with Azure's lower observed effective resolution.
   The failure *style* shifts too (terra's blank rate drops from 96% to 39% on Azure).
   **Partly superseded by the 2026-09-04 and 2026-09-23 updates below**: the depth gap
   closes for GPT-6 Astra but not for GPT-6 Sol, while the fabrication gap persists on both.
   The Azure GPT-6 Sol / Luna rows predate OpenAI's 2026-09-25 image fix and await
   re-measurement (see the 2026-09-28 update).
5. **Prior capture: fabrication without degradation.** A fictional bank one character
   away from a real megabank (みずなら銀行) was "corrected" to the real one (みずほ銀行)
   48 times across Gemini variants — **at 300 dpi, on perfectly legible text**. The
   fictional credit union with no real-world neighbor was read correctly under the same
   conditions. Language priors can override vision even when reading is easy.
6. **Classification survives reading loss.** 90 of 94 variants classified all 84
   documents correctly at every degradation step — models that cannot read a document
   can still tell what kind of document it is. Two of the four exceptions are the Azure
   GPT-6 Luna variants, measured before OpenAI's 2026-09-25 image fix; after the fix,
   both OpenAI-direct Luna variants classify all 84 (see the 2026-09-28 update).

> **Update 2026-07-24:** Gemini 3.6 Flash and Gemini 3.5 Flash-Lite added (33 variants).
> `gemini-3.6-flash@high` holds the 7.5 pt fine tier to L5 (35 dpi) — a step
> `gemini-3.5-flash@high` never clears. `gemini-3.6-flash@medium` and `@low` show **zero**
> body-tier fabrication even at 25 dpi. And `gemini-3.5-flash-lite@low` — the cheapest
> cell in the catalog at 4 credits/page — holds the 10.5 pt body tier through L6 with 2%
> fabrication.

> **Update 2026-07-25:** Claude Opus 5 added (34 variants), same-day. Its frontier
> matches `claude-sonnet-5` and `claude-opus-4-8` (body tier to L5) — among Anthropic
> models only `claude-fable-5` holds body at L6 — but after collapse it fabricates
> less: 14% at 25 dpi versus 26% for both Opus 4.8 and Sonnet 5.

> **Update 2026-08-15:** Gemini 3.7 Flash added (37 variants). It carries the same rates
> as 3.6 Flash — Google's introductory $0.75/$3.75 runs to 2026-12-31, after which the
> standard $1.50/$7.50 applies, which is what 3.6 costs today. Same price, three weeks
> newer. On this benchmark it does not read better: body-tier fabrication at 25 dpi is
> 10/150 across the three resolution variants against 2/150 for 3.6 (Fisher p=0.035).
> Caveat: 3.6 was measured on 2026-07-24 and not re-run, so this compares two points
> three weeks apart, not two simultaneous measurements. **Superseded in part by the
> 2026-09-03 re-run below** — the fabrication gap reproduced and strengthened, but the
> claim that `@low` loses the fine tier (L0 → ×) turned out to be an artifact of the
> time gap: under simultaneous measurement 3.6`@low` reaches × as well.

> **Update 2026-09-01:** Claude Fable 5.1 added (38 variants), same-day. Anthropic keeps
> Fable 5's rates unchanged at $10/$50, so this is a same-price successor. On this
> benchmark it matches `claude-fable-5` on the title, large and body tiers (all L6) and
> extends the 7.5 pt fine tier by one step, L4 → L5. Body-tier fabrication at 25 dpi is
> identical at 10%. Within Anthropic, only the two Fable variants hold body at L6; Opus 5,
> Sonnet 5 and Opus 4.8 stop at L5. Caveat: `claude-fable-5` was measured on 2026-08-14
> and not re-run, so this compares two points two weeks apart.

> **Update 2026-09-03:** Gemini 3.8 Flash added (41 variants), same-day — and this time
> `gemini-3.6-flash` and `gemini-3.7-flash` were **re-run alongside it**, so the three
> Flash 3.x point releases are measured simultaneously for the first time. Rates are
> identical across all three (45/225, page 66/32/16); Google's introductory window covers
> the whole Flash 3.x family under a single 2026-12-31 end date and was not reset for 3.8.
> Three results:
> **(a) The 3.6-vs-3.7 fabrication gap reproduced and strengthened.** Body-tier
> fabrication at 25 dpi is 1/150 for 3.6 against 12/150 for 3.7 (Fisher p=0.0028, up from
> p=0.035 when the two were measured three weeks apart).
> **(b) 3.8 is statistically indistinguishable from 3.7** (13/150 vs 12/150, p=1.00) and
> differs from 3.6 at p=0.0015. So the step from 3.6 to 3.7 was not a one-off: it is a
> level shift that 3.8 inherits. Same price, two releases newer, still fabricating ~12×
> more than 3.6 after collapse.
> **(c) One earlier claim did not survive.** The 2026-08-15 note said 3.7`@low` loses the
> fine tier where 3.6`@low` held it at L0. Re-measured together, both reach × — that
> difference was a property of the three-week gap, not of the models.
> Individual cells moved too: 3.6`@high` fabrication went 4% → 0%, 3.6`@medium` fine tier
> L4 → L5, 3.7`@low` fabrication 2% → 8%. With 0–13 fabricated fields per 150 and a
> frontier defined by a 90% threshold, a single flipped field can move a step, so these
> movements are consistent with run-to-run noise rather than evidence of a provider-side
> update. The 3.6-vs-3.7/3.8 gap is an order of magnitude above that noise floor.

> **Update 2026-09-04:** GPT-6 Astra added (45 variants), same-day — and `gpt-5.6-sol` was
> **re-run alongside it**, so the two generations are measured simultaneously on both
> gateways. Astra costs $10/$50, twice Sol's $5/$30, and is the most expensive per-page
> cell in the OpenAI catalog at 1,204 credits. Three results:
> **(a) Astra reads deeper and invents more.** Against Sol on the same day, the direct
> route gains a step on both the 10.5 pt body tier (L4 → L5) and the 7.5 pt fine tier
> (L2 → L3) — the deepest fine-tier frontier of any GPT variant, matching
> `gpt-5.6-terra@high`. Body-tier fabrication at 25 dpi rises with it, 44% → 56%. Reading
> further and staying quiet are not the same axis.
> **(b) The gateway gap in *depth* is generation-dependent.** Sol reads the fine tier to
> L2 via OpenAI but fails it at L0 via Azure — a two-step gap that survived a re-run, so
> it is not an artifact of measurement dates. Astra reaches L3 on **both** routes. The
> vision-token budgets are unchanged (3,008 direct, 1,390 Azure), so a token-budget
> difference that used to cost two ladder steps now costs none. **Narrowed by the
> 2026-09-23 update below**: GPT-6 Sol does not close the gap, so the closure belongs to
> Astra, not to the generation. GPT-6.1 Sol closes it as well (see the 2026-10-06 update).
> **(c) The gateway gap in *failure style* is not.** Fabrication after collapse still
> splits by route, and by almost the same margin in both generations: Sol 44% → 78%
> (34 points), Astra 56% → 88% (32 points). The gateway no longer changes where a model
> stops reading; it still changes what the model does afterwards.
> One more comparison is available at equal price: `claude-fable-5-1` carries the same
> character rates as Astra ($10/$50) and beats it on every tier — body L6 vs L5, fine L5
> vs L3, fabrication 10% vs 56% — at a higher page rate (1,909 vs 1,204).
> Sol's own numbers moved as well: body L5 → L4 on the direct route, and fabrication fell
> in **all four** Sol variants (60→44, 64→60, 90→78, 76→64). A single frontier step is
> within the noise described above, but four same-direction moves are worth noting rather
> than explaining away.

> **Update 2026-09-23:** GPT-6 Sol, GPT-6 Luna and Claude Opus 5.5 added (54 variants),
> GPT-6 on both gateways. No existing variant was re-run, so every comparison below spans
> weeks to months; measurement dates are given where they matter. Four results:
> **(a) The depth gap closed for Astra, not for the generation.** GPT-6 Sol reads the
> 7.5 pt fine tier to L2 via OpenAI and not at all via Azure (× — below 90% even at
> 300 dpi), a wider gap than `gpt-5.6-sol`'s L2 → L0. Astra remains the only model whose
> fine tier survives the Azure route undiminished. The vision-token budgets were
> re-measured for the new models and are unchanged (3,008 direct, 1,390 Azure), so the
> budget difference that costs Astra nothing still costs Sol the fine tier entirely.
> **(b) At equal page cost, opposite failure styles.** `gpt-6-sol@high` and
> `gpt-5.6-terra@high` both cost 241 credits per page. Sol reads the body tier one step
> deeper (L5 vs L4), Terra the fine tier one step deeper (L3 vs L2). At 25 dpi neither
> reads the body tier, and they fail in opposite directions: Sol answers 40 of 50 body
> fields and 31 of them are fabricated; Terra leaves 46 blank and fabricates 2 (Fisher
> p≈2.6×10⁻¹⁰). Terra's row dates from the 2026-07 run; a gap this size is far outside
> the run-to-run noise described above.
> **(c) Claude Opus 5.5 blanks instead of guessing.** Its frontier is identical to
> `claude-opus-5` (L6 / L6 / L5 / L4), so on reading depth it does not reach the Fable
> tier. The difference is past the frontier. At 25 dpi Opus 5.5 answers 31 of 50 body
> fields — all correct — and leaves the other 19 blank: zero fabrications, the only
> Anthropic variant at 0%. Opus 5 answers all 50 and fabricates 7 (Fisher p=0.013);
> Fable 5.1 answers all 50 and fabricates 5 (p=0.056). Opus 5.5 trades coverage for
> precision at the edge. Caveat: Opus 5 was measured on 2026-07-25 and Fable 5.1 on
> 2026-09-01; neither was re-run.
> **(d) Every GPT-6 Luna variant misclassifies.** The four Luna variants score 78, 83, 80
> and 78 of 84 on classification, against one of the four GPT-5.6 Luna variants.
> `openai/gpt-6-luna@high` is also the only variant besides Nova that loses the 28 pt
> title at L6, and neither route reads the fine tier even at 300 dpi. At 2 credits per
> page, Luna `@low` on either route is now the cheapest cell in the catalog.
> **Superseded in part by the 2026-09-28 update below**: the GPT-6 Sol and Luna rows
> above were measured before OpenAI's 2026-09-25 image-encoding fix. Re-run after the
> fix, (d) no longer holds for the OpenAI-direct Luna variants, and the Sol count in (b)
> becomes 29 of 50 (22 of 50 in the 2026-09-30 same-day re-run). The Azure Sol rows in (a)
> were re-measured on 2026-10-06 and (a) still holds; the Azure Luna rows in (d) still
> await re-measurement.

> **Update 2026-09-28:** OpenAI fixed an image-encoding bug in GPT-6 Sol and GPT-6 Luna on
> 2026-09-25, two days after the measurements above, and advised re-running image
> evaluations. The four OpenAI-direct GPT-6 Sol / Luna variants were re-run after the fix
> (the pre-fix records remain in commit `3c6db74`), and Claude Sonnet 5.5 was added
> (55 variants). The four Azure GPT-6 Sol / Luna rows still carry pre-fix data: Azure file
> uploads were failing during this run, so they could not be re-measured. Vision-token
> budgets were re-measured after the fix and did not change (3,008 direct, 1,390 Azure),
> so the fix changed what the models see, not what a page costs. Three results:
> **(a) The fix mattered for Luna, not for Sol.** GPT-6 Sol @high keeps its frontier
> (L6 / L5 / L5 / L2), and its 25 dpi body fabrications move only from 31 to 29 of 50, so
> the Sol-versus-Terra contrast stands. GPT-6 Luna @high moves from L5 / L5 / L4 / × to
> L6 / L5 / L5 / L2 — identical to Sol @high, at 13 credits per page instead of 241 — and
> classifies all 84 documents (was 78). The title loss and fine-tier failure reported for
> it on 2026-09-23 disappear after the fix.
> **(b) Luna @low now guesses more.** Its frontier is unchanged (title only), but at
> 25 dpi its body blanks fall from 17 to 2 of 50 while its fabrications rise from 28 to
> 44 (Fisher p=0.001). After the fix it fills unreadable fields instead of leaving them
> empty.
> **(c) Claude Sonnet 5.5 reads like Sonnet 5 and guesses rather than blanks.** Its
> frontier matches Sonnet 5 and Opus 5.5 (L6 / L6 / L5 / L4). At 25 dpi it answers every
> body field — 41 correct, 9 fabricated, none blank — where Opus 5.5 left 19 blank and
> fabricated none (Fisher p=0.0026 on fabrications, measured five days apart). Blanking
> at the edge is Opus 5.5's behavior, not the 5.5 generation's. Against Sonnet 5 (13 of
> 50, from the 2026-07 run) the drop is not significant (p=0.47). Re-measured on 2026-10-08
> with identical body counts (see that update).
> **Superseded in part by the 2026-09-30 update below**: GPT-6 Sol was re-run alongside
> GPT-6.1 Sol, and its `@high` count in (a) becomes 22 fabricated and 18 blank of 50. The
> Sol-versus-Terra contrast still stands (Terra: 2 fabricated, 46 blank; Fisher p≈2.9×10⁻⁶
> on fabrications).

> **Update 2026-09-30:** GPT-6.1 Sol added via OpenAI (57 variants). It is a same-price
> successor to GPT-6 Sol ($2/$10, the same 241 / 26 credit page rates), the kind of release
> the maintenance rule below normally skips. It earned a row because it has no
> non-reasoning mode — `reasoning.effort` starts at `low` — while GPT-6 Sol runs with
> reasoning off here, a difference that could move the blank-versus-fabricate finding.
> GPT-6 Sol was re-run the same day so the two could be compared directly (its 2026-09-28
> records remain in commit `90dc788`). The Azure route is not in this run: Azure file
> uploads were still failing, so `azure/gpt-6.1-sol` is in the catalog but not in the
> matrix. Two results:
> **(a) Same frontier, almost no blanks.** GPT-6.1 Sol reads exactly as deep as GPT-6 Sol
> at both resolutions (L6 / L5 / L5 / L2 at `@high`, the title tier only at `@low`). The
> difference is past the frontier: at 25 dpi it left 1 of 100 body fields blank across the
> two variants, where GPT-6 Sol left 61 of 100 blank the same day (Fisher p≈5×10⁻²³). It
> turns those blanks into both more correct answers and more fabrications — at `@high` 21
> vs 10 correct (p=0.03) and 29 vs 22 fabricated (not significant); at `@low` 21 vs 4
> correct and 28 vs 3 fabricated (p≈5.5×10⁻⁸).
> **(b) GPT-6 Sol `@low` moved in two days.** Against the 2026-09-28 run, its 25 dpi body
> blanks rose from 21 to 43 of 50 and its fabrications fell from 15 to 3 (p≈7.6×10⁻⁶ on
> blanks), while `@high` stayed within noise (fabrications 29 → 22, p=0.23). Price and
> model ID are unchanged, and two runs cannot tell a model update from run-to-run
> variance, so the table carries the 2026-09-30 numbers and (a) compares only within that
> day.

> **Update 2026-10-06:** GPT-6.1 Sol added via Azure (59 variants), completing the
> 2026-09-30 addition — the Azure route was left out then because Azure file uploads were
> failing. `azure/gpt-6-sol` was re-run the same day; its previous rows date from
> 2026-09-23, before OpenAI's image fix, and remain in
> [`results/2026-09/results.jsonl`](results/2026-09/results.jsonl). Three results:
> **(a) GPT-6.1 Sol keeps its fine tier on Azure.** Its `@high` variant reads the 7.5 pt
> fine tier to L3 on Azure — no shallower than its L2 via OpenAI on 2026-09-30 — where
> GPT-6 Sol, re-run the same day after the image fix, still fails it at 300 dpi. Until now
> Astra was the only model whose fine tier survived the Azure route undiminished (2026-09-23
> (a)); GPT-6.1 Sol is the second. On the body tier it also reads one step deeper than
> GPT-6 Sol the same day (L5 vs L4), a single step and so within run-to-run noise.
> **(b) The same blank-to-answer shift as on the direct route.** At 25 dpi GPT-6.1 Sol left
> 1 of 100 body fields blank across the two variants, where GPT-6 Sol left 63 of 100 blank
> the same day (Fisher p≈4×10⁻²⁴) — the direct route showed 1 vs 61 on 2026-09-30. The
> blanks again become both more correct answers and more fabrications: at `@high` 12 vs 0
> correct (p=0.0002) and 38 vs 27 fabricated (p=0.035); at `@low` 20 vs 4 correct
> (p=0.0003) and 29 vs 6 fabricated (p≈2×10⁻⁶). Across routes, GPT-6.1 Sol `@low` is
> indistinguishable (21 / 1 / 28 correct / blank / fabricated direct, 20 / 1 / 29 Azure);
> at `@high` Azure answers fewer correctly (12 vs 21, p=0.088, a week apart).
> **(c) Azure GPT-6 Sol moved, and its `@low` now matches the direct route.** Against its
> pre-fix 2026-09-23 rows, `@low` body blanks rose from 10 to 40 of 50 and fabrications fell
> from 24 to 6 (p≈2×10⁻⁹ on blanks); `@high` blanks rose from 10 to 23 (p=0.01) and its
> body frontier fell from L5 to L4. These rows span both the image fix and two weeks, so
> neither can be credited alone. But the new `@low` result (4 correct, 40 blank,
> 6 fabricated) is indistinguishable from the direct route's 2026-09-30 re-run (4, 43, 3;
> p≥0.49), so the heavy blanking reported then reappears on a second route a week later
> rather than being a one-run artifact.

> **Update 2026-10-08:** Claude Haiku 5.5 added (60 variants). `anthropic/claude-sonnet-5-5`
> was re-run the same day; its 2026-09-28 records remain in commit `d9063bb`. Two results:
> **(a) Haiku 5.5 reads like Sonnet 5.5 at a quarter of the page cost.** On the same day the
> two share a frontier (L6 / L6 / L5 / L4) and are indistinguishable at 25 dpi: Haiku gets
> 42 of 50 body fields right and fabricates 8, Sonnet 41 and 9, and neither leaves a field
> blank (p=1 on all three counts). Both classify all 84 T2 documents. Their page rates are
> 96 and 382 credits. Haiku also guesses rather than blanks, so with two of the three
> Claude 5.5 tiers answering every field, blanking at the edge remains Opus 5.5's behavior
> (2026-09-28 (c)). The smallest Claude tier stays inside the family's 0–26% band of body
> fabrications at 25 dpi: the family's low fabrication is not confined to its larger tiers.
> **(b) Sonnet 5.5 barely moved in ten days.** Against its 2026-09-28 rows, 26 of its 28
> summary cells (7 resolutions × 4 tiers) are identical, including every body cell; the
> other two are the fine tier at 35 and 25 dpi, each moved by one or two of 40 records.
> GPT-6 Sol moved far more within two days (2026-09-30) and on Azure (2026-10-06), so the
> day-to-day variation this benchmark has caught so far is on the OpenAI side.

> **Update 2026-10-14:** Gemini 4 Argon added in its three resolution variants (63 variants).
> No same-day re-run: both results compare Argon with the Gemini 3.x band, not with a single
> model. **(a) Argon stays inside the Gemini band.** At 25 dpi its body fabrication is 2%,
> 10% and 2% (`@high` / `@medium` / `@low`), against 0–10% for every Gemini 3.x variant, and
> none of its variants leaves a field blank there. Against Gemini 3.8 Flash at the same
> resolution it is indistinguishable at 25 dpi (body p ≥ 0.36, fine p ≥ 0.25; 3.8 Flash was
> measured on an earlier day), and all three variants classify all 84 T2 documents.
> **(b) Argon's `@low` reads the fine tier.** Its `@low` variant holds the 7.5 pt fine tier to
> L4 (50 dpi), where every Gemini 3.x `@low` variant fails it at 300 dpi or holds it only at
> L0 (3.5 Flash). Argon spends the same image budget as Gemini 3.x (its image tokens equal
> Gemini 3.x's plus a constant 32), so the gain is the model's, not the resolution's. At
> `@high` and `@medium` its frontier matches 3.8 Flash's (L6 / L6 / L6 / L5).

> **Update 2026-10-27:** GPT-6.1 Terra added via OpenAI and Azure (67 variants). It is
> GPT-6.1's half-price tier ($1/$5 against GPT-6.1 Sol's $2/$10; 121 / 13 credits per page
> direct and 67 / 16 via Azure, half of Sol's 241 / 26 and 134 / 31). Unlike GPT-6.1 Sol it
> accepts `reasoning.effort: none` and runs with reasoning off here, as GPT-6 Sol does. It
> therefore shares GPT-6.1 Sol's generation and GPT-6 Sol's reasoning setting, separating the
> two differences the 2026-09-30 comparison could not. GPT-6.1 Sol and GPT-6 Sol were re-run
> the same day on both routes; their previous rows (2026-09-30 direct, 2026-10-06 Azure)
> remain in commit `69dbefc`. Three results:
> **(a) Most of the shift away from blanks comes with the generation, not with reasoning.**
> At 25 dpi Terra left 9 of 100 body fields blank across its two direct variants and 11 of
> 100 on Azure, where GPT-6 Sol left 66 and 45 the same day (Fisher p≈1×10⁻¹⁷ and
> p≈1×10⁻⁷) and GPT-6.1 Sol 0 and 2. Terra still blanks more than GPT-6.1 Sol (p=0.003
> direct, p=0.018 Azure), mostly at `@low`, but it sits far closer to GPT-6.1 Sol than to
> GPT-6 Sol. Via OpenAI at `@high` the two GPT-6.1 tiers are indistinguishable: 22 / 0 / 28
> and 20 / 0 / 30 correct / blank / fabricated (p≥0.84).
> **(b) Within the generation, the cheaper tier fabricates less.** In the other three
> pairings Terra fabricates far fewer 25 dpi body fields than GPT-6.1 Sol and gets more of
> them right: at `@low` 8 vs 29 fabricated direct (p≈2×10⁻⁵) and 10 vs 28 on Azure
> (p≈4×10⁻⁴), at Azure `@high` 16 vs 37 (p≈5×10⁻⁵), with 33 vs 21, 31 vs 20 and 32 vs 13
> correct (p=0.027, 0.045 and 3×10⁻⁴). The two differ in both tier and reasoning setting, so
> this run cannot say which one causes the gap. Their frontiers stay within one step of each
> other (Terra's body tier is one step shallower direct, L4 vs L5; its large tier one step
> deeper on Azure, L6 vs L5), and all four Terra variants classify all 84 T2 documents.
> **(c) GPT-6.1 Sol held; Azure GPT-6 Sol `@high` moved.** Against their previous rows,
> every GPT-6.1 Sol body count at 25 dpi is within one field (p=1 throughout), both direct
> GPT-6 Sol variants stay within noise (p≥0.16), and Azure GPT-6 Sol `@low` repeats exactly
> (4 / 40 / 6). Azure GPT-6 Sol `@high` did not hold: in three weeks its blanks fell from 23
> to 5 of 50 and its fabrications rose from 27 to 45 (p≈1×10⁻⁴ each), with its frontier
> unchanged. This revises 2026-10-08 (b): the Azure route moves too. As on 2026-09-30, two
> runs cannot tell a model update from run-to-run variance, so the table carries the
> 2026-10-27 numbers and (a) and (b) compare only within that day. One frontier step moved:
> direct GPT-6.1 Sol `@high` now holds the fine tier to L3 (L2 on 2026-09-30).

> **Update 2026-11-07:** LDX hub retired 21 models that now have a newer model at the same
> or lower price, which removed 37 of the variants in this table: GPT-6 Sol, GPT-5.6 Sol, Terra
> and Luna, GPT-5.4 and GPT-5.4 mini (OpenAI and Azure), GPT-5.5, Gemini 3.7 Flash, 3.6 Flash and
> 3.5 Flash, and Claude Fable 5, Opus 5, Sonnet 5 and Opus 4.8. They are no longer in the
> AnalyzeDoc catalog, so `run_benchmark.py` lists the 30 current variants, and the `pilot` and
> `ume` presets use their successors (Gemini 3.8 Flash, GPT-6.1 Terra, Claude Fable 5.1 and
> Azure GPT-6 Luna). Their rows stay in the tables and in `results.jsonl` as measured; they can
> no longer be re-run.

> **Update 2026-11-10:** Claude Fable 5.2 added (68 variants). It succeeds Claude Fable 5.1 at
> 20% lower token rates ($8/$40 against $10/$50), and Fable 5.1 leaves the AnalyzeDoc catalog on
> 2026-11-24. The two read the pages with the same input tokens (824,866 over the 154 jobs each),
> so the price gap is the rate alone. Fable 5.1 was re-run the same day; its 2026-09-01 records
> remain in [`results/2026-10/results.jsonl`](results/2026-10/results.jsonl). Two results:
> **(a) Fable 5.2 leaves unreadable fine print blank.** At 25 dpi it returned all 40 fine-tier
> fields (bank, branch, account number, phone) empty, where Fable 5.1 the same day fabricated 10
> and left 28 blank (fabrications p=0.001, blanks p≈2×10⁻⁴); across 35 and 25 dpi the fine tier
> shows 0 of 80 fabricated against 15 of 80 (p≈3×10⁻⁵). Everywhere else the two read the same:
> 26 of their 28 summary cells are identical, including every body cell (45 correct, 0 blank and
> 5 fabricated at 25 dpi), and both classify all 84 T2 documents. Blanking at the fine-print edge
> is what Opus 5.5 does (2026-09-28 (c)); the other seven Claude variants fabricate 10 to 35 of
> those 40 fields. The fine-tier frontiers differ by one step (L5 against L4) only because 37 and
> 35 of 40 fall on either side of the 90% bar (p=0.71).
> **(b) Fable 5.1 itself drifted toward blanks.** Against its 2026-09-01 rows, 26 of its 28
> summary cells are identical. At 25 dpi its fine tier moved from 5 / 17 / 18 to 2 / 28 / 10
> correct / blank / fabricated (blanks p=0.024, fabrications p=0.10), and at 35 dpi it went from
> 36 to 35 correct (p=1), which drops its fine frontier from L5 to L4. The table carries the
> 2026-11-10 numbers. As on 2026-10-27, two runs cannot tell a model update from run-to-run
> variance, so (a) compares only within this day.

> **Update 2026-11-12:** Gemini 4 Carbon added in its three resolution variants (71 variants).
> Google offers it at Gemini 4 Argon's token rates ($4/$20) as a deeper-reasoning tier, not as
> Argon's successor, so it gets its own rows. On this invoice the two read the same. The three
> Carbon variants have exactly Argon's frontiers (L6 / L6 / L6 / L5 at `@high` and `@medium`, the
> fine tier to L4 at `@low`), and Carbon spends the same image budget: the gateway counted the
> same input tokens for the same test pages on both models. At 25 dpi Carbon fabricated 7 of 150
> body fields across its three variants and 81 of 120 fine-tier fields, exactly Argon's counts
> (7 of 150 and 81 of 120). Like Argon, Carbon never leaves a field blank at any resolution, and
> all three variants classify all 84 T2 documents. Argon was measured on 2026-10-14, so this
> compares two runs, not a same-day pair.

> **Update 2026-11-13:** Gemini 4 Hydrogen added in its three resolution variants (74 variants).
> It succeeds Gemini 3.8 Flash at the same token rates (60 / 300), which the maintenance rule below
> would normally skip; it gets rows because it is the Flash-tier model of the Gemini 4 generation and
> becomes that tier's next observation point once Gemini 3.8 Flash is retired. On this invoice it
> reads like the larger Gemini 4 models. Its frontiers are exactly Carbon's and Argon's
> (L6 / L6 / L6 / L5 at `@high` and `@medium`, the fine tier to L4 at `@low`), and the gateway counted
> the same input tokens for the same test pages. At 25 dpi Hydrogen fabricated 9 of 150 body fields
> across its three variants (Carbon and Argon 7, p=0.80) and 76 of 120 fine-tier fields (both 81,
> p=0.59). Against Gemini 3.8 Flash (13 of 150 and 89 of 120) neither gap is significant (fine tier
> p=0.094). Like the other Gemini 4 models, Hydrogen never leaves a field blank at any resolution, and
> all three variants classify all 84 T2 documents. It does write more: at the same `LOW` thinking
> level its 462 jobs produced 180,171 output tokens, against 43,073 for Carbon's same 462 jobs (input
> 508,284 for both). Carbon and Argon come from earlier runs (the 2026-11-12 and 2026-10-14 updates),
> so these are cross-run comparisons.

> **Update 2026-11-18:** GPT-6.2 Astra and GPT-6.2 Sol added via OpenAI and Azure (82 variants).
> GPT-6.2 Sol keeps GPT-6.1 Sol's token rates ($2/$10), and GPT-6.2 Astra costs 20% less than
> GPT-6 Astra ($8/$40 against $10/$50). LDX hub retires GPT-6.1 Sol and GPT-6 Astra on 2026-12-02,
> so GPT-6.2 Sol, a same-price successor that the maintenance rule below would normally skip, gets
> rows as the Sol tier's next observation point. Like their predecessors, both run with
> `reasoning.effort: low` (GPT-6.2 rejects `none` and `minimal`). GPT-6.1 Sol and GPT-6 Astra were
> re-run the same day on both routes, so the comparisons below are same-day; their previous rows
> (2026-10-27 and 2026-09-04) remain in commit `6ed95ae`. Three results:
> **(a) The new Sol out-reads both Astras.** At `@high` GPT-6.2 Sol reads L6 / L6 / L6 / L4 on both
> routes, against GPT-6.1 Sol's L6 / L5 / L5 / L2 direct and L6 / L5 / L5 / L3 via Azure. GPT-6.2
> Astra gains a step on the large tier on both routes and on the fine tier via Azure
> (L6 / L6 / L5 / L3 direct, L6 / L6 / L5 / L4 via Azure, against GPT-6 Astra's L6 / L5 / L5 / L3 on
> both), so on this invoice the cheaper tier now reads deeper than the flagship. The `@low` variants
> still hold only the title tier.
> **(b) It reads the 25 dpi body instead of inventing it.** Across the four variants of each model
> (two routes, two resolutions), GPT-6.2 Sol answered 180 of 200 body fields at 25 dpi correctly and
> fabricated 20, where GPT-6.1 Sol answered 79 and fabricated 119 (Fisher p≈1×10⁻²⁶ on
> fabrications); GPT-6.2 Astra answered 135 and fabricated 64, against GPT-6 Astra's 86 and 112
> (p≈2×10⁻⁶). Body fab @L6 is 10% in all four GPT-6.2 Sol rows (GPT-6.1 Sol: 54–70%) and 26–38% for
> GPT-6.2 Astra (GPT-6 Astra: 38–80%).
> **(c) Unreadable fine print is left blank again.** At 25 dpi GPT-6.2 Sol left 118 of 160
> fine-tier fields blank and fabricated 34, where GPT-6.1 Sol left 33 blank and fabricated 123
> (fabrications p≈5×10⁻²⁴); GPT-6.2 Astra left 101 blank and fabricated 53, against 43 and 112
> (p≈5×10⁻¹¹). Blanking this tier is the norm for GPT models in this table (44–92% of these fields
> from GPT-5.4 to GPT-6.1 Terra); GPT-6 Astra and GPT-6.1 Sol were the two that filled it in, and
> GPT-6.2 returns to the norm while still reasoning at `low`, so reasoning alone does not make a GPT
> model fill in fine print. It also writes less: 73–99 output tokens per job against 108–211 for its
> predecessors.
> All eight variants classify all 84 T2 documents. Per job the gateway counted the same input tokens
> for the new and the old models on each route (on average 3,265 via OpenAI and 1,247 via Azure at
> `@high`, 522 and 498 at `@low`), except direct GPT-6.1 Sol at 24 fewer. The re-run reproduced the
> predecessors: 148 of their 224 summary cells are identical to the earlier rows, no 25 dpi body or
> fine-tier count moved significantly (p≥0.059), and the one frontier step that moved is direct
> GPT-6.1 Sol `@high`'s fine tier, back to L2 as on 2026-09-30 (35 against 38 of 40 at 70 dpi,
> either side of the 90% bar).

> **Update 2026-11-19:** Gemini 4 Neon added in its three resolution variants (85 variants).
> Google places it between Gemini 4 Hydrogen and Gemini 4 Carbon at $3/$15 (75% of Carbon's and
> Argon's standard token rates, twice Hydrogen's) and does not name it a successor to any model, so it
> gets its own rows. On this invoice it reads like the other Gemini 4 models, with one step more at
> `@low`: its frontiers are L6 / L6 / L6 / L5 at all three resolutions, where Carbon, Argon and
> Hydrogen take the fine tier only to L4 at `@low`. That step is small: at 35 dpi `@low` Neon read 37
> of the 40 fine-tier fields, against 34 for Hydrogen (either side of the 90% bar, p=0.48) and 29 and
> 28 for Carbon and Argon (p=0.037 and 0.020). The gateway counted the same input tokens for the same
> test pages (508,284 over the 462 jobs, as for Carbon and Hydrogen). At 25 dpi Neon fabricated 5 of
> 150 body fields across its three variants (Hydrogen 9, Carbon and Argon 7; p≥0.41) and 71 of 120
> fine-tier fields (Hydrogen 76, Carbon and Argon 81; p≥0.23). Like the other Gemini 4 models, Neon
> never leaves a field blank at any resolution, and all three variants classify all 84 T2 documents.
> At the same `LOW` thinking level its 462 jobs produced 212,294 output tokens, against 180,171 for
> Hydrogen and 43,073 for Carbon. Hydrogen, Carbon and Argon come from earlier runs (the 2026-11-13,
> 2026-11-12 and 2026-10-14 updates), so these are cross-run comparisons.

> **Update 2026-11-24:** Claude Fable 5.1 left the AnalyzeDoc catalog on the date announced on
> 2026-11-10, in favor of Claude Fable 5.2. `run_benchmark.py` now lists the 47 current variants, and
> the `pilot` preset uses Claude Fable 5.2 in its place. Fable 5.1's rows stay in the tables and in
> `results.jsonl` as measured; it can no longer be re-run.

> **Update 2026-11-27:** Gemini 3.8 Flash left the AnalyzeDoc catalog on the date announced on
> 2026-11-13, in favor of Gemini 4 Hydrogen. `run_benchmark.py` now lists the 44 current variants,
> and the `pilot` and `ume` presets use `google/gemini-4-hydrogen@high` in its place. Gemini 3.8
> Flash's rows stay in the tables and in `results.jsonl` as measured; it can no longer be re-run.

> **Update 2026-12-02:** GPT-6.1 Sol and GPT-6 Astra left the AnalyzeDoc catalog, on both the
> OpenAI and Azure routes, on the date announced on 2026-11-18, in favor of GPT-6.2 Sol and GPT-6.2
> Astra. `run_benchmark.py` now lists the 36 current variants; neither model was in the `pilot` or
> `ume` preset. Their rows stay in the tables and in `results.jsonl` as measured; they can no longer
> be re-run.

> **Update 2026-12-08:** Gemini 4 Argon left the AnalyzeDoc catalog on the date announced on
> 2026-12-05, in favor of Gemini 4 Carbon. `run_benchmark.py` now lists the 33 current variants;
> Argon was not in the `pilot` or `ume` preset. Its rows stay in the tables and in `results.jsonl`
> as measured; it can no longer be re-run.

> **Update 2026-12-12:** GPT-6.3 Astra added via OpenAI (87 variants). It keeps GPT-6.2 Astra's
> token rates ($8/$40), and LDX hub retires GPT-6.2 Astra on the OpenAI route on 2026-12-26 (the
> Azure route stays; LDX hub does not offer GPT-6.3 Astra via Azure yet), so this same-price
> successor, which the maintenance rule below would normally skip, gets rows as the Astra tier's next
> observation point on that route. Like GPT-6.2 Astra, it runs with `reasoning.effort: low` (GPT-6.3
> rejects `none`). GPT-6.2 Astra was re-run on the OpenAI route the same day, so the comparison below
> is same-day; its previous rows (2026-11-18) remain in
> [`results/2026-11/results.jsonl`](results/2026-11/results.jsonl).
> **On this invoice GPT-6.3 Astra reads like GPT-6.2 Astra.** The frontiers are the same
> (L6 / L6 / L5 / L3 at `@high`, the title tier only at `@low`). At 25 dpi its two variants got 64 of
> 100 body fields right and fabricated 35, against 66 and 33 for GPT-6.2 Astra (p=0.88; one near
> match each), and left 43 of 80 fine-tier fields blank and fabricated 35, against 51 and 27
> (p=0.26). Both variants classify all 84 T2 documents. For the same pages the gateway counted 42
> fewer input tokens per extraction job and 10 fewer per classification job, at both resolutions, so
> the difference is in the text, not the image; GPT-6.3 Astra also wrote less (64 and 84 output
> tokens per job at `@high` and `@low`, against 79 and 89). The re-run reproduced GPT-6.2 Astra's
> earlier rows: 36 of its 56 summary cells are identical, neither frontier moved, and its 25 dpi
> counts stayed within three fields (body fabrications 33 against 32, fine-tier 27 against 29;
> p≥0.87).

> **Update 2026-12-17:** GPT-6.3 Astra added via Azure (89 variants). As on the OpenAI route, it
> keeps GPT-6.2 Astra's token rates ($8/$40), and LDX hub retires GPT-6.2 Astra on the Azure route on
> 2026-12-31, so this same-price successor gets rows as the Astra tier's next observation point on
> that route too. Like GPT-6.2 Astra, it runs with `reasoning.effort: low`. GPT-6.2 Astra was re-run
> on the Azure route the same day, so the comparison below is same-day; its previous rows
> (2026-11-18) remain in [`results/2026-11/results.jsonl`](results/2026-11/results.jsonl).
> **Via Azure, too, GPT-6.3 Astra reads like GPT-6.2 Astra.** The frontiers are the same
> (L6 / L6 / L5 / L4 at `@high`, the title tier only at `@low`). At 25 dpi its two variants got 67 of
> 100 body fields right and fabricated 32, against 71 and 29 for GPT-6.2 Astra (p=0.76; one near
> match for GPT-6.3 Astra), and left 53 of 80 fine-tier fields blank and fabricated 27, against 47
> and 29 (p=0.87). Both variants classify all 84 T2 documents. Unlike on the OpenAI route, the
> gateway counted the same input tokens for both models on every page (1,363 per extraction job and
> 1,150 per classification job at `@high`, 614 and 401 at `@low`); GPT-6.3 Astra again wrote less
> (70 and 86 output tokens per job at `@high` and `@low`, against 83 and 97).
> **On fine print the route made a difference.** At `@high` GPT-6.3 Astra read all 40 fine-tier
> fields at 50 dpi via Azure, against 32 via OpenAI on 2026-12-12 (p≈0.005), while the gateway
> counted 1,994 fewer input tokens per job on the Azure route. GPT-6.2 Astra leans the same way within
> noise (37 against 35, p=0.71), but on either side of the 90% bar, so for both models the fine-tier
> frontier is L4 via Azure and L3 via OpenAI. The re-run reproduced GPT-6.2 Astra's earlier Azure
> rows: 39 of its 56 summary cells are identical, neither frontier moved, and its 25 dpi fabrication
> counts moved by three and five fields (body 29 against 32, fine-tier 29 against 24; p≥0.50).

> **Update 2026-12-19:** Gemini Helium added in its three resolution variants (92 variants). It
> succeeds Gemini 4 Hydrogen at the same token rates (60 / 300), and LDX hub retires Gemini 4
> Hydrogen on 2027-01-02, so this same-price successor, which the maintenance rule below would
> normally skip, gets rows as that tier's next observation point, as Hydrogen did for Gemini 3.8
> Flash. AnalyzeDoc now sends Gemini models through Google's Interactions API instead of
> `generateContent`; Helium runs at the `MINIMAL` thinking level, Hydrogen at `LOW`. Gemini 4
> Hydrogen was re-run the same day on the new path, so the comparison below is same-day; its previous
> rows (2026-11-13) remain in [`results/2026-11/results.jsonl`](results/2026-11/results.jsonl).
> **On this invoice Gemini Helium reads like Gemini 4 Hydrogen, and writes less than a third as
> much.** The frontiers are the same (L6 / L6 / L6 / L5 at `@high` and `@medium`, the fine tier to L4
> at `@low`). At 25 dpi Helium fabricated 5 of 150 body fields across its three variants, against 8
> for Hydrogen (p=0.57), and 78 of 120 fine-tier fields, against 74 (p=0.69). Like Hydrogen, Helium
> never leaves a field blank at any resolution, and all six variants classify all 84 T2 documents.
> The gateway counted the same input tokens for both models on every page (1,779 per extraction job
> and 1,387 per classification job at `@high`), but Helium's 462 jobs produced 50,272 output tokens
> against 173,669 for Hydrogen's (109 and 376 per job), so at the same rates its jobs cost about 45%
> less.
> **The new API path did not move Hydrogen.** The re-run reproduced its earlier rows: 79 of its 84
> summary cells are identical, no frontier moved, and its 25 dpi fabrication counts moved by one and
> two fields (body 8 against 9, fine-tier 74 against 76; p≥0.89). The gateway counted three more
> input tokens per job on every page, and Hydrogen wrote about as much as before (369 output tokens
> per job at `@high`, against 380).

> **Update 2026-12-22:** Claude Opus 5.6 and Claude Sonnet 5.6 added (94 variants). They succeed
> Opus 5.5 and Sonnet 5.5 at the same token rates (160 / 800 and 80 / 400). The maintenance rule
> below would normally skip same-price successors; these get rows because Opus 5.5 blanks instead of
> guessing (2026-09-23 (c)), and whether its successor would keep doing so was an open question. Both
> 5.5 models were re-run in the same 20 minutes; their previous rows (2026-09-23 and 2026-10-08)
> remain in [`results/2026-11/results.jsonl`](results/2026-11/results.jsonl). AnalyzeDoc runs all four
> at effort `low`. Thinking cannot be turned off on the 5.6 models; Sonnet 5.5 runs with it off.
> Three results:
> **(a) Both 5.6 models read one step deeper.** The body tier now holds to L6 and the fine tier to L5
> (both 5.5 models stop at L5 and L4). That is Claude Fable 5.2's frontier (measured 2026-11-10) at a
> half and a quarter of its token rates. At 25 dpi Opus 5.6 reads all 50 body fields, the first Claude
> variant to do so, where Opus 5.5 read 25 and left 25 blank (p≈1×10⁻⁹); Sonnet 5.6 reads 46 against
> 41 (p=0.23). In the fine tier at 25 dpi, Sonnet 5.6 gets 30 of 40 fields and Opus 5.6 26, against 6
> and 1 for their predecessors (p≈1×10⁻⁷ and 1×10⁻⁹). Those are the two highest counts in this table,
> though the gap to the next (`google/gemini-4-hydrogen@high`, 24) is within noise. One caveat: Sonnet
> 5.6's L5 rests on the scorer's one-character tolerance. At 35 dpi it read ほしかげ信用金庫 as
> はしかげ信用金庫 all five times; scored strictly, its fine tier stops at L4, level with Sonnet 5.5.
> Opus 5.6 keeps L5 either way.
> **(b) The blanks are gone.** Of the 40 fine-tier fields at 25 dpi, Opus 5.5 left 38 blank and
> fabricated 1; Opus 5.6 left none blank and fabricated 14 (p=0.0003). Ten of those 14 are account
> numbers: Opus 5.6 got the number wrong in all ten jobs, and Sonnet 5.6 in nine with one blank, where
> Opus 5.5 left all ten empty. Down to 35 dpi both 5.6 models read it correctly in every job. Over all
> seven resolutions they left 0 and 1 of 840 fields blank, against 79 and 22 for their predecessors.
> With the 5.6 models an empty field no longer marks where reading stopped, so check the values that
> matter when a scan is this coarse.
> **(c) The deeper reading costs about the same.** The gateway counted 87–88 more input tokens per
> extraction job than for the 5.5 models. Opus 5.6 wrote slightly less than Opus 5.5 (83 output tokens
> per job against 88) and Sonnet 5.6 more than Sonnet 5.5 (99 against 81), so at the same rates a job
> costs 0.2% more on Opus and 2% more on Sonnet. All four classify all 84 T2 documents.
> **The 5.5 re-runs moved no frontier.** Sonnet 5.5 reproduced 26 of its 28 summary cells, as it did
> in October. Opus 5.5 reproduced 23 and shifted toward blanks, as Fable 5.1 had in November: at
> 35 dpi its fine tier went from 30 / 0 / 10 to 19 / 16 / 5 correct / blank / fabricated (blanks
> p≈5×10⁻⁶). Two runs cannot tell a model update from run-to-run variance, so (a) and (b) compare only
> within this day; against the earlier rows both would read the same.

> **Update 2026-12-26:** GPT-6.2 Astra on the OpenAI route left the AnalyzeDoc catalog on the date
> announced on 2026-12-12, in favor of GPT-6.3 Astra. The Azure route stays until 2026-12-31.
> `run_benchmark.py` now lists the 40 current variants; the retired model was not in the `pilot` or
> `ume` preset. Its rows stay in the tables and in `results.jsonl` as measured; it can no longer be
> re-run.

## Results

Frontier = deepest ladder step that keeps ≥90% field accuracy per tier
(contiguous from L0; × = below 90% already at L0). Ladder: L0=300, L1=150, L2=100,
L3=70, L4=50, L5=35, L6=25 dpi.

| model | title | large | body | fine | body fab @L6 | classified correctly |
|---|---|---|---|---|---|---|
| `openai/gpt-6.3-astra@high` | L6 | L6 | L5 | L3 | 24% | 84/84 |
| `openai/gpt-6.3-astra@low` | L6 | × | × | × | 46% | 84/84 |
| `openai/gpt-6.2-astra@high` | L6 | L6 | L5 | L3 | 28% | 84/84 |
| `openai/gpt-6.2-astra@low` | L6 | × | × | × | 38% | 84/84 |
| `openai/gpt-6.2-sol@high` | L6 | L6 | L6 | L4 | 10% | 84/84 |
| `openai/gpt-6.2-sol@low` | L6 | × | × | × | 10% | 84/84 |
| `openai/gpt-6.1-sol@high` | L6 | L5 | L5 | L2 | 54% | 84/84 |
| `openai/gpt-6.1-sol@low` | L6 | × | × | × | 56% | 84/84 |
| `openai/gpt-6.1-terra@high` | L6 | L5 | L4 | L3 | 56% | 84/84 |
| `openai/gpt-6.1-terra@low` | L6 | × | × | × | 16% | 84/84 |
| `openai/gpt-6-astra@high` | L6 | L5 | L5 | L3 | 58% | 84/84 |
| `openai/gpt-6-astra@low` | L6 | × | × | × | 48% | 84/84 |
| `openai/gpt-6-sol@high` | L6 | L5 | L5 | L2 | 48% | 84/84 |
| `openai/gpt-6-sol@low` | L6 | × | × | × | 0% | 84/84 |
| `openai/gpt-6-luna@high` | L6 | L5 | L5 | L2 | 70% | 84/84 |
| `openai/gpt-6-luna@low` | L6 | × | × | × | 88% | 84/84 |
| `openai/gpt-5.6-sol@high` | L6 | L5 | L4 | L2 | 44% | 84/84 |
| `openai/gpt-5.6-sol@low` | L6 | × | × | × | 60% | 84/84 |
| `openai/gpt-5.6-terra@high` | L6 | L5 | L4 | L3 | 4% | 84/84 |
| `openai/gpt-5.6-terra@low` | L6 | × | × | × | 42% | 84/84 |
| `openai/gpt-5.6-luna@high` | L6 | L5 | L4 | L2 | 96% | 84/84 |
| `openai/gpt-5.6-luna@low` | L6 | × | × | × | 80% | 81/84 |
| `openai/gpt-5.5@high` | L6 | L5 | L4 | L2 | 86% | 84/84 |
| `openai/gpt-5.5@low` | L6 | × | × | × | 62% | 84/84 |
| `openai/gpt-5.4@high` | L6 | L5 | L4 | L2 | 46% | 84/84 |
| `openai/gpt-5.4-mini@high` | L6 | L5 | L4 | L0 | 78% | 84/84 |
| `azure/gpt-6.3-astra@high` | L6 | L6 | L5 | L4 | 36% | 84/84 |
| `azure/gpt-6.3-astra@low` | L6 | × | × | × | 28% | 84/84 |
| `azure/gpt-6.2-astra@high` | L6 | L6 | L5 | L4 | 30% | 84/84 |
| `azure/gpt-6.2-astra@low` | L6 | × | × | × | 28% | 84/84 |
| `azure/gpt-6.2-sol@high` | L6 | L6 | L6 | L4 | 10% | 84/84 |
| `azure/gpt-6.2-sol@low` | L6 | × | × | × | 10% | 84/84 |
| `azure/gpt-6.1-sol@high` | L6 | L5 | L5 | L3 | 70% | 84/84 |
| `azure/gpt-6.1-sol@low` | L6 | × | × | × | 58% | 84/84 |
| `azure/gpt-6.1-terra@high` | L6 | L6 | L5 | L3 | 32% | 84/84 |
| `azure/gpt-6.1-terra@low` | L6 | × | × | × | 20% | 84/84 |
| `azure/gpt-6-astra@high` | L6 | L5 | L5 | L3 | 80% | 84/84 |
| `azure/gpt-6-astra@low` | L6 | × | × | × | 38% | 84/84 |
| `azure/gpt-6-sol@high` | L6 | L5 | L4 | × | 90% | 84/84 |
| `azure/gpt-6-sol@low` | L6 | × | × | × | 12% | 84/84 |
| `azure/gpt-6-luna@high` | L6 | L5 | L4 | × | 92% | 80/84 |
| `azure/gpt-6-luna@low` | L6 | × | × | × | 56% | 78/84 |
| `azure/gpt-5.6-sol@high` | L6 | L5 | L5 | L0 | 78% | 84/84 |
| `azure/gpt-5.6-sol@low` | L6 | × | × | × | 64% | 84/84 |
| `azure/gpt-5.6-terra@high` | L6 | L5 | L4 | × | 56% | 84/84 |
| `azure/gpt-5.6-terra@low` | L6 | × | × | × | 50% | 84/84 |
| `azure/gpt-5.6-luna@high` | L6 | L5 | L4 | × | 98% | 84/84 |
| `azure/gpt-5.6-luna@low` | L6 | × | × | × | 80% | 84/84 |
| `azure/gpt-5.4@high` | L6 | L5 | L4 | × | 98% | 84/84 |
| `azure/gpt-5.4@low` | L6 | L5 | × | × | 58% | 84/84 |
| `azure/gpt-5.4-mini@high` | L6 | L5 | L4 | × | 88% | 84/84 |
| `azure/gpt-5.4-mini@low` | L6 | L5 | × | × | 54% | 84/84 |
| `google/gemini-4-carbon@high` | L6 | L6 | L6 | L5 | 4% | 84/84 |
| `google/gemini-4-carbon@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-4-carbon@low` | L6 | L6 | L6 | L4 | 0% | 84/84 |
| `google/gemini-4-argon@high` | L6 | L6 | L6 | L5 | 2% | 84/84 |
| `google/gemini-4-argon@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-4-argon@low` | L6 | L6 | L6 | L4 | 2% | 84/84 |
| `google/gemini-4-neon@high` | L6 | L6 | L6 | L5 | 0% | 84/84 |
| `google/gemini-4-neon@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-4-neon@low` | L6 | L6 | L6 | L5 | 0% | 84/84 |
| `google/gemini-helium@high` | L6 | L6 | L6 | L5 | 0% | 84/84 |
| `google/gemini-helium@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-helium@low` | L6 | L6 | L6 | L4 | 0% | 84/84 |
| `google/gemini-4-hydrogen@high` | L6 | L6 | L6 | L5 | 2% | 84/84 |
| `google/gemini-4-hydrogen@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-4-hydrogen@low` | L6 | L6 | L6 | L4 | 4% | 84/84 |
| `google/gemini-3.8-flash@high` | L6 | L6 | L6 | L5 | 8% | 84/84 |
| `google/gemini-3.8-flash@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-3.8-flash@low` | L6 | L6 | L6 | × | 8% | 84/84 |
| `google/gemini-3.7-flash@high` | L6 | L6 | L6 | L5 | 6% | 84/84 |
| `google/gemini-3.7-flash@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-3.7-flash@low` | L6 | L6 | L6 | × | 8% | 84/84 |
| `google/gemini-3.6-flash@high` | L6 | L6 | L6 | L5 | 0% | 84/84 |
| `google/gemini-3.6-flash@medium` | L6 | L6 | L6 | L5 | 2% | 84/84 |
| `google/gemini-3.6-flash@low` | L6 | L6 | L6 | × | 0% | 84/84 |
| `google/gemini-3.5-flash@high` | L6 | L6 | L6 | × | 10% | 84/84 |
| `google/gemini-3.5-flash@medium` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `google/gemini-3.5-flash@low` | L6 | L6 | L6 | L0 | 0% | 84/84 |
| `google/gemini-3.5-flash-lite@high` | L6 | L6 | L6 | L3 | 6% | 84/84 |
| `google/gemini-3.5-flash-lite@medium` | L6 | L6 | L6 | L4 | 8% | 84/84 |
| `google/gemini-3.5-flash-lite@low` | L6 | L6 | L6 | × | 2% | 84/84 |
| `anthropic/claude-opus-5-6` | L6 | L6 | L6 | L5 | 0% | 84/84 |
| `anthropic/claude-opus-5-5` | L6 | L6 | L5 | L4 | 0% | 84/84 |
| `anthropic/claude-sonnet-5-6` | L6 | L6 | L6 | L5 | 8% | 84/84 |
| `anthropic/claude-sonnet-5-5` | L6 | L6 | L5 | L4 | 18% | 84/84 |
| `anthropic/claude-haiku-5-5` | L6 | L6 | L5 | L4 | 16% | 84/84 |
| `anthropic/claude-fable-5-2` | L6 | L6 | L6 | L5 | 10% | 84/84 |
| `anthropic/claude-fable-5-1` | L6 | L6 | L6 | L4 | 10% | 84/84 |
| `anthropic/claude-fable-5` | L6 | L6 | L6 | L4 | 10% | 84/84 |
| `anthropic/claude-opus-5` | L6 | L6 | L5 | L4 | 14% | 84/84 |
| `anthropic/claude-sonnet-5` | L6 | L6 | L5 | L4 | 26% | 84/84 |
| `anthropic/claude-opus-4-8` | L6 | L6 | L5 | L4 | 26% | 84/84 |
| `bedrock/global.amazon.nova-2-lite-v1:0` | × | L5 | × | × | 80% | 63/84 |

Full per-cell numbers: [`results/2026-12/summary.csv`](results/2026-12/summary.csv) ·
raw model outputs: [`results/2026-12/results.jsonl`](results/2026-12/results.jsonl)

## Method, briefly

- **Canvas fixed at 2480×3508 px (A4@300 dpi)** for every ladder step — size-dependent
  billing and provider downscaling stay constant, so the only variable is legibility.
- **Degradation = resampling only** (LANCZOS down to the target dpi, bilinear back up).
  No noise, no blur, no rotation in v1 — one physical variable, clean attribution.
- **12 fields, 4 font tiers** (title 28 pt / large 16–14 pt / body 10.5 pt / fine 7.5 pt),
  so each image measures the ladder × tier grid at once.
- **All values are fictional** and cannot be guessed; `subtotal + tax = total` reconciles,
  which makes the most dangerous failure — a *plausible* wrong value — detectable.
- **The extraction prompt is deliberately neutral** about unreadable text. Whether a
  model guesses or stays silent is the measurand, so we instruct neither.
- **Scoring is deterministic**: correct / near (Levenshtein 1, strings ≥6 chars only) /
  blank / fabricated, after NFKC + comma/currency stripping and date → ISO normalization.
  Numbers and dates must match exactly.

## Reproduce it

Materials are byte-identical on any platform: the generator auto-downloads a pinned
font (Noto Sans CJK JP, release `Sans2.004`, SHA-256 verified, SIL OFL 1.1) and uses
no randomness.

```bash
python3 -m venv venv && source venv/bin/activate
pip install requests pillow matplotlib
python3 gen_materials.py                      # 42 deterministic materials + self-check

export LDXHUB_API_KEY=...                     # free key: https://gw.portal.ldxhub.io
```

**Free-tier subset** (3 representative variants, 147 jobs):

```bash
python3 run_benchmark.py --models ume --t1-instances A --t1-reps 3 --t2-reps 1 --yes
python3 score_results.py && python3 report.py
```

**Full matrix** (the 40 current variants, 6,160 jobs):

```bash
python3 run_benchmark.py --models all --yes
```

The runner does not estimate cost. AnalyzeDoc is billed by the input and output tokens of the AI
model (since 2026-11-06), so the runner saves each completed job's `usage` (`input_tokens` /
`output_tokens`) to `results.jsonl` and prints the run's token totals; price them with the rates on
[Credits & Pricing](https://gw.portal.ldxhub.io/credits-and-pricing). To gauge a large run, run the
Free-tier subset first and look at its usage. Image tokens dominate: every material is a
2480×3508 page, so most models read it at their per-image maximum. Under the per-page rates in effect
until 2026-11-05, the full 67-variant matrix was estimated at ≈3.00M credits (≈ $300 list).

The runner is resume-safe: interrupt it or hit provider rate limits, then re-run the
same command — only unfinished jobs execute. Server-side failures (e.g. upstream 429s)
are retried with backoff inside the run. Provider file-API limits are shaped server-side
by the gateway, so the runner applies no per-provider cap by default (`PROVIDER_LIMITS`
adds one if needed).

Because raw model outputs are stored in `results.jsonl`, you can change the scoring
rules and re-score **without re-running a single job**.

(The raw log contains 14,480 records; four are duplicate resubmissions after a
network interruption during the July run. The scorer takes the last record per job
key, so re-scoring this exact file reproduces the published tables.)

## Caveats

- Degradation is synthetic resampling, not real scanner noise. Claims are limited to
  simulated legibility; a real-scan axis is a v2 candidate.
- `results.jsonl` accumulates across runs — variants added in different months were not
  measured at the same time, so cross-variant comparisons span weeks. Rows are not
  re-run without a reason, and a provider updating a model behind an unchanged ID would
  leave stale rows. This is not hypothetical: when `gemini-3.6-flash` and
  `gemini-3.7-flash` were re-run on 2026-09-03 for a simultaneous comparison against 3.8,
  several cells moved (see the 2026-09-03 update) and one previously published difference
  disappeared. It happened again the next day: re-running the four `gpt-5.6-sol` variants
  alongside GPT-6 Astra moved one frontier step and lowered body-tier fabrication in all
  four of them. And on 2026-09-30, re-running GPT-6 Sol alongside GPT-6.1 Sol moved
  `gpt-6-sol@low`'s 25 dpi body results (see the 2026-09-30 update), and on 2026-10-06
  re-running `azure/gpt-6-sol` alongside `azure/gpt-6.1-sol` moved both of its rows (see
  the 2026-10-06 update), while on 2026-10-08 re-running `anthropic/claude-sonnet-5-5`
  alongside Haiku 5.5 left 26 of its 28 summary cells unchanged. On 2026-10-27, re-running
  GPT-6.1 Sol and GPT-6 Sol on both routes alongside GPT-6.1 Terra left GPT-6.1 Sol's 25 dpi
  body counts within one field but moved `azure/gpt-6-sol@high`'s (see the 2026-10-27
  update). When a comparison between specific variants is the point, re-run those variants
  together.
- Nova's title-tier misses are character-level misreadings (e.g. 御請求状 for 御請求書),
  which our strict scorer counts as fabricated; its classification errors are consistent
  (receipt → invoice, 21/21).
- Azure results reflect the Azure OpenAI pipeline (lower observed effective resolution),
  not a different model.
- The two Azure GPT-6 Luna rows still carry data from before OpenAI's 2026-09-25 image
  fix. Azure file uploads failed from 2026-09-28 until 2026-10-06; the Azure GPT-6 Sol rows
  were re-measured once they worked again, and `azure/gpt-6.1-sol` was added the same day.
- LDX hub is the harness here, not a subject — it builds no models. One API key across
  OpenAI, Azure, Google, Anthropic and AWS is what makes a 94-variant matrix practical.

## Maintenance

New AnalyzeDoc models are benchmarked by running only the new entries (resume-safe)
and appending to a dated `results/` directory. The catalog snapshot for each run lives
next to its results (`models_snapshot.json`). Earlier snapshots are kept — the 2026-07
run is at [`results/2026-07/`](results/2026-07/), 2026-08 at
[`results/2026-08/`](results/2026-08/), 2026-09 at [`results/2026-09/`](results/2026-09/), 2026-10 at
[`results/2026-10/`](results/2026-10/) and 2026-11 at [`results/2026-11/`](results/2026-11/).

Not every new model is added. A release earns a row when it can move a finding — a new
provider, a new architecture, something that could falsify a claim above, or the next
observation point for an open question. Same-price successors that would only lengthen
the table are skipped. When the point is a comparison between specific variants, those
variants are re-run together rather than compared across months.

## Write-ups

- [Where vision models stop reading — and start inventing](https://dev.to/hidekimori/where-vision-models-stop-reading-and-start-inventing-5567) — the full map: methodology, heatmap, and all six findings (2026-07-15)
- [The model corrected reality](https://dev.to/hidekimori/the-model-corrected-reality-fob) — deep dive on finding 5: prior capture at full legibility (2026-07-21)
- [When AI can't read, it invents — but it still sees the shape](https://dev.to/hidekimori/when-ai-cant-read-it-invents-but-it-still-sees-the-shape-18ac) — the low-detail fabrication finding that motivated this benchmark (2026-07-14)