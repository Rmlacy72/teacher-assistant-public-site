# TeacherAssist.ai public site (teacher-assistant-public-site)

Marketing site at www.teacherassist.ai. Plain HTML, CSS and JS, no framework or build step.
Deploys on push to `master` via `.github/workflows/azure-static-web-apps-white-pond-0317e280f.yml`.

## How I work
- I run commands from PowerShell in VS Code on Windows. Give PowerShell, not bash.
- Pushing to `master` publishes to the live site, so show me the diff before committing.

## Copy rules
- Direct, action oriented, written for busy teachers.
- No hyphens in marketing copy (it reads as AI written). Rephrase instead.
- Grading claim: "the AI suggests a score, the teacher reviews and approves." Never say the AI assigns grades,
  and never say the AI does nothing with the grade.
- Keep the trial offer identical on every page (index, pricing, signup, FAQ). Check all of them when changing it.
- Privacy claims must match privacy.html (current version 1.5) and subprocessors.html.
  Student names are not sent to AI providers; data is deleted after 180 days by default.

## Pages to know
- index.html, pricing.html, signup.html: the acquisition funnel.
- privacy.html, subprocessors.html, ai-education-law-compliance.html: legal and compliance.
  Update the version and date when changing privacy.html.
- Standards library pages get search traffic; they should link to the trial.

## Tracking
- Google Analytics 4: G-C798YE25ME. Meta Pixel: 2094184638122613.
  Every page should include the GA tag (some standards pages are missing it).

## Known issues
- pricing.html still says a 5 day trial and requires a credit card; index.html says one month, no card.
- signup.html left panel says 5 day trial.
- pricing.html: `STRIPE_PRICES` key `Evaluation` vs `startCheckout('evaluation')` case mismatch.
