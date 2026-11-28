# First 50 deliveries

Portfolio route: `/case-studies/first-50-deliveries`.

The approved Figma case study is rendered as React components with local illustrations, fonts, and three videos. The Impact section reuses the 2–20 order recording. Video playback pauses outside the viewport and respects reduced-motion preferences.

`styles.css` contains the compiled Tailwind utilities and custom responsive CSS from the approved page. It is self-contained and loads only on this route; the portfolio does not need a Tailwind dependency. Edit page styling here, or regenerate from the original case study source if changing utility classes. Media is namespaced under `public/first-fifty/`.

The homepage remains unchanged. A future project CTA can link to this route.

Validate with `npm run build`; preview using `npm run dev`.

## Evidence and publication status

The page separates an earlier offer-rule pilot from the subsequent UI proposal. Headline deltas are percentage-point changes, not relative lifts: 40.2% to 43.5% (+3.3 pp) and 25% to 27.3% (+2.3 pp). The second baseline follows the reported pilot card; do not replace it with 25.2% simply to reconcile an older relative-lift claim. Confirm original cohort data before revising either baseline.

The fixed incentive budget is a design constraint, not a measured cost outcome. The case study does not include cohort sizes or measurement dates and does not attribute pilot outcomes to the proposed screens. Completion of 200 deliveries is not labelled ongoing activity or retention.
