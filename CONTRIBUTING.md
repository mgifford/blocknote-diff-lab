# Contributing to `mgifford/blocknote-diff-lab`: A Walkthrough Dialogue

**Sam (New Contributor):** Hey! I just found `mgifford/blocknote-diff-lab` and really like what you're doing with block-based diffing around BlockNote. I'd love to contribute, especially around keyboard navigation and screen-reader accessibility in diff views. Where should I start?

**Alex (Maintainer):** Welcome, Sam! We're thrilled you're here. People with disabilities bring crucial perspective to rich-text editing and diffing—navigating nested blocks and visual change markers can be tricky if accessibility isn't built in from the start. We welcome contributors using screen readers, voice input, switch devices, keyboard-only navigation, zoom, or any workflow that works best for you. If anything in our docs or tooling ever creates a barrier, please tell us so we can fix it.

**Sam:** That's super reassuring. How do I get the project running locally on my machine?

**Alex:** First, make sure you have a GitHub account, Git, and Node.js (LTS recommended) installed, along with a modern browser and whatever assistive tech or dev tools you use. Then:

1. Fork `https://github.com/mgifford/blocknote-diff-lab` on GitHub.
2. Clone your fork locally and add `upstream`:

   ```bash
   git clone https://github.com/<your-username>/blocknote-diff-lab.git
   cd blocknote-diff-lab
   git remote add upstream https://github.com/mgifford/blocknote-diff-lab.git
   git fetch upstream
   ```

3. Create a branch from your main branch, like `git checkout -b feat/accessible-diff-controls`.
4. Install dependencies with `npm install` (or check `package.json` and the lockfile if `pnpm` or `yarn` is used).
5. Start the dev server with `npm run dev`—check `package.json` if the script name differs—and open the local URL in your browser.

**Sam:** Got it. Since this is a diffing lab rather than a finished product, what kinds of coding or design guidelines should I keep in mind?

**Alex:** Because it's a lab, we value clear, modular experiments that others can easily follow and build on. Keep diff logic as pure and deterministic as possible separate from React rendering so tricky cases—like nested blocks, inline styles, empty blocks, or undo/redo—are easy to reason about. Use clear TypeScript/JavaScript types instead of lazy `any` casts, label experimental modes clearly, and clean up leftover prototype clutter.

**Sam:** And for accessibility specifically?

**Alex:** Big one: never rely on red/green colors alone to show additions, deletions, or edits. Pair visual styles with text labels, icons with proper accessible names or `aria-hidden`, and clear status indicators. Make sure every control is keyboard-operable with visible focus, supports browser zoom (like 200%) without clipping or overlap, and respects `prefers-reduced-motion`. Also follow our lint/formatting rules, update docs when adding experiments or options, and carefully review any AI-generated code before submitting.

**Sam:** What if I spot a bug or want to pitch a new diff experiment before writing code?

**Alex:** Open a GitHub Issue! First do a quick search of existing issues and `README.md` so you don't duplicate an open thread or a known lab quirk. For bugs, share a clear title, steps to reproduce, initial and edited block/document states if relevant, expected vs. actual behavior, console errors, and your browser, OS, zoom level, and assistive technology details. For features or experiments, share the use case, your idea, and any tricky block types or accessibility considerations.

**Sam:** Once I have a fix or feature ready, how do I submit it as a pull request?

**Alex:** Keep each PR focused on one change with clear commit messages. Sync your branch with `upstream/main` first (`git fetch upstream` and `git rebase upstream/main`, or merge if you prefer). Then open a PR against `mgifford/blocknote-diff-lab` explaining what changed, why, any trade-offs or limitations, linked issues like `Closes #12`, and what testing you ran.

**Sam:** What testing should I run before asking for a review?

**Alex:** Run whatever test, type-check, and lint scripts are in `package.json` (like `npm test` and `npm run lint`), and add tests when changing diff logic or utilities. Test across varied block structures—paragraphs, headings, lists, nested blocks, code blocks, inline formatting, and empty or identical docs. In the browser, check standard and 200% zoom views, test keyboard navigation, check non-color change indicators, and test with a screen reader like NVDA, VoiceOver, or Orca when you can.

**Sam:** How does the code review process work after I open the PR?

**Alex:** It's collaborative and focused on diff correctness, accessibility, maintainability, and avoiding regressions. Reviews can take a few days or longer alongside other work, so feel free to leave a polite nudge if it's been sitting. Ask questions if feedback isn't clear, push follow-up commits to your branch, and once checks pass and reviewers approve, a maintainer will merge it.

**Sam:** Last question—what are the community norms and communication channels?

**Alex:** Everyone is expected to keep interactions welcoming, respectful, and free from harassment, discrimination, or ableism, following our Code of Conduct (or standards like the Contributor Covenant). Use GitHub Issues for bugs, proposals, accessibility notes, and general questions; GitHub PRs for code-level discussion; and repository discussions or linked pages on `mgifford/blocknote-diff-lab` for broader conversations.

**Sam:** Awesome. I'm going to fork the repo, spin up the dev server, and check out the current diff controls first. Thanks for the walkthrough!

**Alex:** Anytime, Sam—happy experimenting, and reach out whenever you're ready!