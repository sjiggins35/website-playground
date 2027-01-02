# Copilot instructions

## Project architecture

- Host the site on Cloudflare Workers; keep static website files in `public/`.
- Use HTML, CSS, and vanilla JavaScript. Avoid unnecessary frameworks and external dependencies.
- Preserve the existing Wrangler configuration unless explicitly instructed otherwise.

## Development workflow

- Never modify `main` directly. Inspect the current branch and working tree before making changes, and work on an appropriate development branch.
- If unexpected modifications or conflicts are present, report them before proceeding; do not overwrite or discard others' work.
- Make targeted changes rather than replacing entire files unnecessarily. Modify only what the task requires.
- When correcting a defect, prefer the smallest targeted change. Avoid redesigning unrelated components or changing established visual decisions unless requested.
- Validate changes before committing. Before committing, inspect and verify the staged files; commit and push only the intended changes.
- After pushing development changes, use the Cloudflare preview to verify functionality before proposing a merge. Never assume successful static validation means the website works correctly.
- Never merge into production without explicit approval.

## Security

- Never inspect, print, or expose credentials, tokens, or secrets.
- Do not start development servers bound to all network interfaces; prefer static validation or localhost-only testing.
- Do not disable browser sandbox protections. Respect denied operations; do not retry them through equivalent actions or tools.
- Stop and report unexpected security warnings.

## Design standards

- Design mobile-first and responsively for portrait and landscape orientations.
- Preserve the Sunlit Rivendell colour palette, Manrope headings, and Inter body typography.
- Keep the homepage simple, elegant, and fast. Preserve the woodland header and scalable forest borders.
- Respect reduced-motion preferences. Prioritize readable content, clear navigation, and accessible interactions.
- Reserve more elaborate interactions for selected showcase pages.

## Existing experiences

- Preserve Rufus's Retro Arcade and Middle-earth Explorer.
- Maintain the four homepage categories: The Garage, The Thinking Room, The Great Outdoors, and The Workshop.

## Communication

- Briefly explain significant changes. Identify validation performed and tests that could not be completed.
- Report unexpected modifications before proceeding, and avoid repetitive explanations.
- Combine routine operations when safe while retaining appropriate verification and approval checkpoints.
