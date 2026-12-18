---
name: forntend-job
description: Build a complete, original startup website redesign from a URL for Yash Gupta's frontend job applications, with award-site research, scroll storytelling, a tailored hiring pitch, and the interactive Sunbird portfolio. Use for forntend_job requests and similar startup redesign pitches. A link given for an ordinary review or unrelated task does not trigger the pitch.
---

# Startup redesign and portfolio

A startup URL is enough. Identify which site is the target and which links are inspiration. If no target can be inferred, ask for it. Build the working experience in the workspace. Prefer Next.js App Router for a fresh project and respect an existing app's stack. Keep unrelated work intact. If the user has an assignment or demo, give it the opening and complete its requirements before introducing the redesign. Otherwise open directly on the startup.

## Study the experience before designing

- Visit the startup. Inventory public pages and user journeys, audience, distinctive language, identity, real work, primary action, contact destinations, and evidence for claims. Preserve useful destinations, including pricing, sign-in and booking when present. Map the redesign to the startup's actual business.
- Find relevant awarded sites through Awwwards, FWA, CSS Design Awards or similar galleries. Verify awards before calling a reference a winner. Prioritize any references the user supplied. Inspect actual sites in a browser, beyond galleries and static screenshots. Wait through the opening, dismiss optional cookies, scroll in short increments, and try the menu, project navigation and interactions. Compare mobile framing. Capture representative frames before, during and after major transitions. If a reference fails, use another accessible example and disclose the gap.
- Briefly tell Yash what you observed and which interaction principles fit this startup. Proceed without waiting for routine design approval. Derive original layouts, copy, imagery and timing. Select references afresh for the sector. For example, the Walton Foundation opportunity site demonstrates how scattered photographs can converge around a question and expand into the next scene. Garcy Studio demonstrates how a wordmark can clear before sequential messages and an interactive gallery. These are motion studies, not templates.

## Build the site

Design the full public experience in scope, including secondary views, responsive navigation, relevant project detail and the final conversion path. Keep the primary action easy to find. Give each scene one focal point. Let the visitor understand the product, see how it works, and judge credible results. Use concise specific writing and intentional spacing. Source or create suitable imagery. Attribute real quotes, metrics and customer names to credible sources. Distinguish illustrative imagery, invented demo data and the independent redesign from real company work. Never imply Yash worked for the target or invent endorsements.

Use native vertical scrolling. Stage reveals with sticky sections and normalized progress so reversing direction reverses motion. Use transforms and opacity, with readable holds between ideas. Prevent overlapping text, excessive empty scroll, long forced waits, and hidden controls. Let horizontal gestures manipulate galleries without capturing page scroll. Support touch, keyboard, reduced motion and slow devices. A visitor should be able to reach the hiring pitch by scrolling alone.

## Close with Yash's portfolio

After the startup's complete experience, including its contact section, continue in the same document. Keep the hiring pitch visually distinct from startup copy. Use the bundled finale as a starting point.

1. Copy `assets/Finale.jsx` and `assets/finale.css` together into the app, and `assets/public/sunbird` to the project's `public/sunbird`. Preserve existing files if that path is occupied. The static Sunbird build is Yash's interactive portfolio, including his public contact links and resume. The visitor counter is disabled. Its files use the root-relative prefix `/sunbird/`. If the deployment needs another base path, adapt the asset references and test them. Never copy a separate portfolio repository's credentials or local state.
2. The React component uses `lucide-react`. Use existing equivalent icons or install the dependency if needed. For a different stack, port the same behavior. Give the first focusable control at the page opening `data-replay-target`. Mount the finale outside any transformed or overflow-clipped ancestor. Style the emphasis with `--hire-accent` and adapt typography to the project.
3. Pass `startup` as the short brand name, `lineOne` and `lineTwo` as short first-person lines about work the visitor just experienced, and `evidence` as a concrete sentence connecting one working feature to the startup's needs. Write fresh copy for each pitch. Avoid unsupported impact claims. The sequence asks “Why should you hire me?”, shows the proof, introduces Yash Gupta, then opens Sunbird in place. Keep full portfolio, email and replay accessible. Replay should return to this redesign's opening and reset the embedded experience.
4. If Yash supplies an updated portfolio, use that instead. Test embedding and direct access. When embedding is genuinely blocked, provide a working direct link and disclose that limitation.

## Check before delivery

Run the production build and relevant tests. Use desktop and narrow mobile browser previews to check the opening, intermediate animation frames, content, navigation, actions and reduced motion. Test scrolling into the pitch, entering Sunbird, project navigation and replay. Check for console errors, broken links and missing assets. Correct problems and retest.

Return the working preview, a short description of the design decisions, reference links, and any unverified content or limits. Keep the result local unless the user authorizes publication. A redesign request alone does not authorize applying for a job, contacting the startup, submitting forms or deploying to its domain.
