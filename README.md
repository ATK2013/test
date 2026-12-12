# Testly

An adaptive growth assessment: a computer-adaptive test (math or reading & language) in one HTML file, `index.html`.

- Scores use a Rasch model on a RIT-style scale (RIT = 200 + 10 × logit), with a live estimate, a ±SEM range and a path line in the corner.
- Each next question targets the current estimate and rotates through goal areas.
- When opened as a Claude artifact, Claude writes the questions at the target difficulty. Elsewhere, or if AI is unavailable, it uses a built-in math generator (30 families, about RIT 140–280) and a 42-item reading set.
- The report shows the final RIT and its range, the path of the estimate, goal-area ranges, approximate grade-level comparisons and an item-by-item review.

Typical grade scores in the page are approximate and for orientation only.
