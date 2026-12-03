<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Architecture rules
- Role-based filtering happens server-side in `src/lib/search.ts` before similarity ranking — restricted clauses must never reach ranking, the AI prompt, or the UI.
- Precedent library is static synthetic data in `src/lib/clauses.ts` (prototype; no database) — swap for Lovable Cloud if persistence/uploads are needed.
- AI analysis runs in a server function via Lovable AI Gateway — keeps the key server-side.
