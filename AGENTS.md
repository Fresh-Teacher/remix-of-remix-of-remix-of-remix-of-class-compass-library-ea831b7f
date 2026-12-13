<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Imported application
- Preserve the imported file-based library, radio and television routes and shared root providers; they retain the source navigation and persistent media experience.
- Keep the target TanStack/runtime configuration and generated Cloud middleware; source framework configuration must not overwrite the managed runtime.
- Keep public catalog proxies read-only and allow-listed, with provider credentials accessed only during server execution; this preserves public browsing without exposing private keys.
- Keep homepage collection covers in the shared shelf data and renderer, linking tertiary to its existing collection; this preserves identical shelf interactions without duplicating catalogs.
- Render compact four-book and balanced wide shelves of up to six books from the same ordered catalog, switching with CSS at 600px; consistent cover sizes and width/height budgets keep every class visible in one bookcase.

- Keep document recency in the shared document-order helper and tag newly merged catalog additions with a relative library batch; older catalogs lack individual upload dates, so never infer dates from titles or provider URLs.
- Store document sort selection in URL search state and preserve it through search/detail navigation; this keeps chronological order consistent on refresh and return.

- Share top-bar presentation through WoodenTopBar slots while each section owns its menu, search and theme state; this prevents cross-catalog interactions and preserves independent preferences.
- Initialize the library menu closed and close it on navigation or viewport-mode changes; opening must be a deliberate menu-button action.
- Mount available movie playback after hydration and retain the persistent video slot; this enables automatic playback without evaluating browser media during SSR.
- Offer movie quality choices only from provider-reported renditions; fixed-resolution MP4 files cannot supply additional quality levels.
- Use the shared ScrollableShelf for TV and radio card rows; native scrolling and resize-aware edge buttons keep desktop and touch navigation consistent.
