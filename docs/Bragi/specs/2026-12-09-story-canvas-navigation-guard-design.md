# Story-Canvas Navigation Guard — A Story Stays on Its Story

**Date:** 2026-12-09
**Status:** Shipped 2026-12-09: Bragi v0.0.18 (Bragi #48), then Yggdrasil #318. Plan, with the red-run, timing and CI evidence: `../plans/2026-12-09-story-canvas-navigation-guard.md`
**Owner:** Buvy
**Realm:** Bragi (`Norse.DesignSystem.Stories`), with a one-parameter host change and a browser fact in Yggdrasil (`Hosting.Stories`)

---

## 0. Why This Comes Up Now

`Bragi/KNOWN-ISSUES.md` has carried "Register: still open — a third mechanism" since 2026-08-11, re-verified 2026-12-08 on the Interactive Server host. A component that finishes with a soft `NavigationManager.NavigateTo` moves the BlazingStory canvas iframe off its story, because the iframe is a live instance of the catalog app and its own router handles the target:

| Story (submitted by hand) | Target | What the canvas shows |
|---|---|---|
| Register → Default | `/`, then BlazingStory's fallback sends it to `/?path=/custom/scenarios` | A second, fully loaded catalog inside the preview pane |
| Forgot Password → Default | `/Account/ForgotPasswordConfirmation` | No story, no catalog |
| Reset Password → Default | `/Account/ResetPasswordConfirmation` | No story, no catalog |
| Rename Passkey → Default | `/Account/Manage/Passkeys?status=…` | Same class; found while researching this spec, not yet in KNOWN-ISSUES |

The components are correct. In a real host a soft navigation to the server's `NextUrl` is exactly right. The catalog is the wrong host for it. No driven story reaches these paths; a reader submitting a playground form does.

It is item four on the pre-feature cleanup agenda. Bragi's content is exempt from the spec cycle, but a navigation guard is behavioral logic, which `Bragi/CLAUDE.md` says puts the standard discipline back in force. Hence this document.

## 1. What the Frameworks Actually Do

Every row was read from code or a decompile on 2026-12-09 (ASP.NET Core 11.0.0, BlazingStory 1.0.0-preview.103, bUnit 2.15.2).

| Question | Finding |
|---|---|
| Does a location-changing handler see a `forceLoad` navigation? | Yes, when .NET initiates it on Interactive Server. `RemoteNavigationManager.NavigateToCore` awaits `NotifyLocationChangingAsync` before any JS call, whatever the options. |
| …and when the browser initiates the load? | No. A script-originated `Blazor.navigateTo(url, { forceLoad: true })` goes straight to a document load, and an anchor with a `target` is never intercepted by the router at all. Neither asks .NET. See §2.4. |
| Is there one place that wraps every story? | Yes: `BlazingStoryApp.DefaultLayout`. `CanvasFrame` renders `LayoutView(DefaultLayout)` → `LayoutView(Stories.Layout)` → `LayoutView(Story.Layout)` → `div.preview-story-area`. Nothing sets it today. There is no common Bragi wrapper: `StoryShell` is only the `IAppShellLayout` under `ManageLayout`, and 7 of the 32 story files use no `LayoutView` at all. |
| How does BlazingStory move a pooled canvas to another story? | `PooledIFrame.razor.js` calls the iframe's own `Blazor.navigateTo("./iframe.html?viewMode=story&id=…&args=…&globals=…")`, no `forceLoad`. Blazor's script notifies .NET location-changing handlers whenever any are registered, so these moves pass through a guard in the iframe. |
| Does BlazingStory navigate inside the canvas any other way? | No. Every `NavigationManager.NavigateTo` in `BlazingStory.dll` sits under `Index`/`MainLayout`, which render only at `/`. `iframe.html?…` is the only URL shape in a healthy canvas. Reload and zoom arrive by `postMessage`, not navigation. |
| Does bUnit run location-changing handlers? | Yes. `BunitNavigationManager.NavigateToCore` calls `NotifyLocationChangingAsync` and pushes a `NavigationHistory` entry whose `State` is `Prevented`, `Succeeded` or `Faulted`. |

The third and fifth rows together remove the constraint that stalled the earlier candidate (a catalog-scoped `NavigationManager` wrapper): a guard delivered through `DefaultLayout` exists only in the canvas, never in the outer catalog circuit, and inside the canvas BlazingStory's own traffic has one recognizable shape.

## 2. Decisions in Force

### 2.1 The guard is a layout, delivered by `DefaultLayout`

Bragi ships one new component, `StoryCanvasLayout`, in `src/DesignSystem.Stories/Shell/` beside `StoryShell`. It inherits `LayoutComponentBase` and renders three things: Blazor's built-in `NavigationLock` with an `OnBeforeInternalNavigation` callback, `@Body`, and the notice (§2.3).

Yggdrasil's `Hosting.Stories/Components/App.razor` passes it: `<BlazingStoryApp Assemblies="[…]" DefaultLayout="typeof(StoryCanvasLayout)"/>`. The `Type` is passed below the render-mode boundary, as `Assemblies` already is, so nothing is serialized.

Consequences:

- Every story is covered, including the seven with no `LayoutView` and every story written later. No story file is edited.
- No DI registration, no `NavigationManager` replacement, and `AddNorseStoryFakes()` does not change.
- `StoryCanvasLayout` is `public`. The justified caller is the host's `App.razor`, in another assembly.

`NavigationLock` is chosen over a hand-written `RegisterLocationChangingHandler` because it is the framework's own component for a guard scoped to a component's lifetime: it registers its handler when its parameters are set and releases it on disposal. If it misbehaves in the canvas, a direct handler registration is the fallback, with the same rule and the same tests.

The layout renders the lock only when `RendererInfo.IsInteractive`. This is required, not defensive. Registering the first location-changing handler calls `NavigationManager.SetNavigationLockState`, whose base implementation throws `NotSupportedException`, and the static-rendering `HttpNavigationManager` does not override it (both read from the 11.0.0 assemblies, 2026-12-09). BlazingStory renders `CanvasFrame` only after script reports the view mode, so today the layout is never prerendered, but the layout must not depend on that. A static render has nothing to guard anyway: no component can navigate from it.

### 2.2 The rule

One internal static function decides, and it is tested on its own:

> A navigation stays in the canvas when the resolved target, `ToAbsoluteUri(target)`, has the same scheme, host, effective port and path as the canvas page, `ToAbsoluteUri("iframe.html")`. Everything else is prevented.

All four components are compared, not the path alone: `https://other.example/iframe.html` has the canvas's path and is not the canvas. The port comparison uses the effective port, so an explicit default port equals an omitted one. The path is the base-relative `iframe.html` resolved against `BaseUri`, so under a path base `/iframe.html` at the origin root is a different page and is prevented.

Resolving through `ToAbsoluteUri` first is required. A .NET-originated target arrives as the component wrote it (`/`, relative, or scheme-relative such as `//other.example/iframe.html`); a script-originated one arrives absolute.

The path half is the comparison `BlazingStoryServerComponent` uses to choose the iframe page, and the shape Yggdrasil's browser tests already treat as the legitimate canvas path (`IsStoryCanvasUrl`).

The query and fragment are not inspected. Any target on the canvas page is BlazingStory's business.

### 2.3 The notice

When the guard prevents a navigation, the layout shows a one-line notice so the reader knows the submit worked and where the component would have gone, for example: "Story catalog: this story would have navigated to `/Account/ForgotPasswordConfirmation`."

The contract, which the tests pin:

- The notice element carries `role="status"` and `data-story-navigation="{target}"`.
- `{target}` is the path and query for a same-origin target, the full URL otherwise.
- It renders outside `div.preview-story-area`, so the story's own markup is untouched.
- It is inside the visible canvas the moment it appears, in full, with no scrolling. *(Added 2026-12-09 after the visual check, see the amendment below.)*
- It reads as catalog chrome, not as part of the component under preview.
- A later prevented navigation replaces it. An allowed move (the canvas going to another story) clears it. BlazingStory moves a pooled iframe to the next story inside the same document, and the layout instance may well survive that move; whether it does was not verified and the design does not depend on it. The observable is the contract: after a move within the same iframe document, no notice. §4 proves it in a reused canvas, not merely in whichever canvas is visible next.

The skin is a plain paragraph styled by the layout's own scoped CSS over the design tokens: a dashed neutral border, small type, the target in monospace. The canvas page links the host's style bundle (`Hosting.Stories/Components/Pages/IFramePage.razor`), which carries Bragi's scoped styles with it, so no FluentUI component is needed and the notice cannot be mistaken for one. This is Bragi's first scoped stylesheet, so the browser fact checks one computed style to prove the bundle reaches the canvas. Wording and exact styling may change without touching this spec; the role, the hook and the placement may not.

**Amendment, 2026-12-09: the notice is pinned to the bottom of the canvas viewport.** As first shipped (Bragi v0.0.18) the notice sat in the flow after the story. The visual check found a reader never saw it. BlazingStory's canvas `body` is `overflow: hidden`, and most stories fill the canvas height, so the notice landed below the fold where a reader cannot scroll: measured in Chromium against the real host, its intersection with the viewport was zero for Register, Forgot Password, Reset Password and Rename Passkey at 1440×900 and 1920×1400. The browser tests had passed because they asserted that the notice exists, not that it is visible.

The notice is now `position: fixed` at the bottom of the canvas viewport, inset by the spacing token on three sides, with the surface and text tokens as its background and color so it stays legible over the story. The same measurement then gives full intersection in every case, including under BlazingStory's zoom (which is CSS `zoom` on `body`). The browser theory asserts it with `ToBeInViewportAsync` at ratio 1, before anything scrolls the frame.

One cost, accepted: while a navigation is held, the notice covers a strip about 40px high at the bottom of the story. In a short canvas that can sit over the story's last control (Register's submit button with the addon panel open at 900px). It clears when the reader moves to another story. A dismiss control would remove the cost and is not part of this change.

This differs on purpose from `RecordingSessionTransition`, which stays silent for Login and Logout. Surfacing those transitions through the same notice would be a consistent follow-up. It is not part of this work.

### 2.4 What the guard covers, and what it cannot

Covered, because each reaches .NET's location-changing handlers:

- Any `NavigationManager.NavigateTo` from a component in the canvas, with or without `forceLoad`. This is the reported problem.
- A click on an in-app anchor the router intercepts, meaning one with no `target`: the cross-links on the gate pages (`Account/Login`, `Account/Register`, `Account/ForgotPassword`) and the passkey and password links in `SignInMethodLinks`. Today each strands the canvas the same way; the guard prevents them and names the target.
- Back and forward within the iframe.

Not covered, because the navigation never asks .NET. These are two separate mechanisms with different outcomes, both pre-existing, both read from code and not reproduced in a browser for this spec:

| Link | Mechanism | Where a story renders it | Outcome of a reader's click |
|---|---|---|---|
| Each external provider's start link (`SignInMethodLinks`) | A native anchor with `target="_top"`. The router does not intercept it and the browser navigates the top-level window. | Login → External Providers, whose fake supplies `/Account/PerformExternalLogin?provider=Example&returnUrl=…` | **The whole catalog tab** leaves for that URL. The host's catch-all route answers with the catalog at an address it has no page for. |
| Manage's "add another service" link (`Manage/ExternalLogins`) | A `FluentLink` with `ForceLoad="true"`, which FluentUI sends through a script-originated forced `Blazor.navigateTo`. | External Logins, wherever the account fake answers with its one available provider | **The canvas iframe** loads `Account/Manage/LinkExternalLogin?provider=…` as a document, and the catch-all route answers with a catalog shell inside the preview pane. |

Both stay outside this change. They are HTTP-endpoint links that are correct in a real host, and stopping them needs a different tool from a location-changing handler (the story fakes' URLs, or a click interceptor in the canvas). The consequence for the record: closing the Register issue does **not** mean a reader can no longer leave the catalog from a story. KNOWN-ISSUES says so in those words and lists both links with their outcomes (§6).

Cost: every canvas move now makes one script-to-.NET round trip before `pushState`. The existing every-story sweep is the check that this stays invisible.

### 2.5 What does not change

- Heimdall's components and the session-transition seam. Register still stays outside `ISessionTransition`, for the reason KNOWN-ISSUES already gives.
- `RecordingSessionTransition` and its tests.
- The existing soft-navigation facts in `DrivenStoryNavigationTests` (Register, Forgot Password, Reset Password, passkey rename). They render the bare component and pin what the component does, which is still one soft navigation. Only the "Open, deferred, not fixed" comment above the Register fact is rewritten.
- Story content. The guard makes two things possible that the catalog has declined so far (a driven Rename Passkey success story, and driven success stories for the three forms). Whether to add them is a content decision, exempt as usual, and outside this spec.

## 3. Alternatives Not Taken

- **A `NavigationManager` decorator in DI.** It would sit in both circuits and would have to tell story navigations from BlazingStory's. §1 shows the canvas-only layout gets the same effect without replacing a framework service.
- **A continuation seam in Heimdall.** Already rejected for Register on semantic grounds, and it would push a catalog concern into production components.
- **`Layout=` on each `<Stories>`.** Thirty-two edits and a rule to remember for the thirty-third.
- **A guard in the host's `App.razor`.** It would run in the outer catalog too and would need to detect which frame it is in.

## 4. Tests

Unit level, Bragi (`DesignSystem.Stories.Tests`, bUnit on `InteractiveBunitContext`):

1. The rule.
   - Stay: relative `iframe.html?…`, `./iframe.html?…`, the absolute canvas URL, and the absolute canvas URL with its default port written out.
   - Prevented, wrong path: `/`, `/Account/…`, `./?path=/custom/scenarios`, `iframe.htmlx`, `sub/iframe.html`, and under a path base the origin-root `/iframe.html`.
   - Prevented, right path on the wrong origin: `https://other.example/iframe.html`, the scheme-relative `//other.example/iframe.html`, the canvas host on another port, and the canvas host on the other scheme.
2. The layout: a prevented navigation leaves one `History` entry with `State == Prevented` and renders the notice with the target; a `forceLoad` navigation is prevented too; an `iframe.html` move succeeds and clears the notice; a static render registers no handler, so a navigation there succeeds and no notice renders.
3. The four real forms (`Register`, `ForgotPassword`, `ResetPasswordForm`, `RenamePasskeyForm`) submitted inside the layout with the story fakes: navigation prevented, notice shown, form still rendered.

`StoryCatalog.RenderStory` renders a story's template only and applies no BlazingStory layout, so these facts compose the layout explicitly. That is also why no existing fact changes.

Browser level, Yggdrasil (`Hosting.Stories.Tests`). CI discovers these only if both hold, because `browser-runtime.yml` runs `-- --explicit only --filter-class "*.StoriesBrowserRuntimeSmokeTests"`: the facts live in `StoriesBrowserRuntimeSmokeTests`, and each is marked `Explicit = true`. They reuse the collection's one host and browser.

**CI budget.** The workflow's "Test browser hosts" step has a five-minute timeout and runs two suites in sequence: `Hosting.Web.Server.Tests` first, then `Hosting.Stories.Tests`. The new facts therefore spend from what the Web Server suite leaves, not from five minutes. The whole step took between 1m46s and 2m01s in four successful runs on 2026-12-08 and 2026-12-09, leaving about three minutes. The plan times the full step, both suites, with the new facts in place, and records the new duration and the remaining headroom. The facts do not ship at the edge of the budget: less than one minute of step headroom needs action.

The step is not the only ceiling. The job carries its own ten-minute cap covering checkout, setup, workload restore, both builds, the Chromium install and both suites, and the workflow marks that cap "deliberately non-additive … the hard ratchet for the whole gate". The whole job took between 3m44s and 4m16s in the same four runs. So when step headroom is short, the plan checks the full job duration before touching the step timeout:

- If the job has room, the same Yggdrasil PR raises the step's timeout, by no more than the job's remaining time allows with a minute to spare.
- If the job does not have room, a longer step timeout buys nothing. The facts get cheaper, or the job cap goes to Buvy for a ruling. The PR does not raise the ratchet by itself.

There is a third ceiling, inside the test process and nearer than either workflow timeout. `BrowserHostFixture` starts a five-minute aggregate clock (`BrowserTimeouts.Test`) when the fixture is constructed and hands its token to every evidence run. `StoriesBrowserFixture` is a collection fixture, so every fact in `StoriesBrowserCollection`, the existing sweep and the new ones, runs against that one clock, and overrunning it fails with "Aggregate browser-test ceiling expired". The plan therefore holds the same one-minute margin against this clock too. Two figures must not be confused. The Stories suite's reported duration (or the step's time less the Web Server suite's) is a conservative upper bound on the fixture interval: it also contains process start, discovery and teardown. The fixture interval itself runs from the fixture's construction to the end of the last fact's last phase. If the bound leaves a minute, nothing more is needed. If it does not, the interval is measured before anything is concluded. Only a measured interval with less than a minute to spare calls for cheaper facts (fewer cold loads). The clock is not lengthened: `BrowserTimeouts.Test` is shared with the Web Server suite's fixture and is not this change's to move.

Every CI figure is read from the workflow run for the pull request's own head commit, selected by SHA. The most recent run of the workflow may belong to another pull request.

Each evidence run writes to `TestResults/playwright/<test-name>` and clears that directory when it starts, so every case passes its own distinct name.

4. The four Defaults. Each case opens its story cold, in its own page, so a case that leaves its canvas cannot spoil the next one. Each names its own inputs and the exact notice it expects:

   | Story (sidebar title → state) | Inputs | Expected `data-story-navigation` |
   |---|---|---|
   | Authentication/Register → Default | a fresh email (not the `fail@example.com` playground sentinel); every password field set to one valid password | `/` |
   | Authentication/Forgot Password → Default | the same kind of email | `/Account/ForgotPasswordConfirmation` |
   | Authentication/Reset Password → Default | email; every password field set to one valid password (the story supplies the code) | `/Account/ResetPasswordConfirmation` |
   | Account/Rename Passkey → Default | the form's one text input, the passkey name, set to `Home desktop` (the story loads `cred-one`) | `/Account/Manage/Passkeys?status=passkey-updated` |

   The expected value is also the case's expected destination: where the frame goes when nothing stops it. Register has two acceptable observations, `/` and the `/?path=/custom/scenarios` that BlazingStory's fallback pushes straight after it, because a sample can land on either.

   Both comparisons are on whole URLs, as §2.2's rule is. "The canvas page" is the host's own origin plus `/iframe.html`, so another origin's `/iframe.html` counts as leaving. A destination is resolved against the host's origin and matched on scheme, host, effective port, path and query, so the expected path on another origin is an unexpected destination.

   After the submit, the fact waits for the first of three outcomes:
   - **The notice appears.** The pass path.
   - **The frame's URL leaves the canvas page.** Failure. The message gives the URL and says whether it is the case's expected destination ("the canvas left its story for its expected destination {url}") or not ("the canvas left its story for an unexpected destination {url}; expected {destination}").
   - **Neither within the timeout.** Inconclusive, reported as its own failure and never read as either of the others. A timeout cannot tell a submit that never dispatched from a guard that blocked the navigation without rendering its notice. So the fact captures what the canvas rendered: validation and error messages in the frame, the form's field values, and a screenshot, through the suite's existing failure-evidence path. Rendered validation or a server error means the submit was refused; a clean form with no notice points at the guard.

   On the pass path it asserts the notice's `data-story-navigation` equals the expected value exactly, the notice carries its scoped style (§2.3), the frame is still on its story URL, the frame law holds, `.navigation-tree, .sidebar .explorer-menu` has zero matches in the frame, and the form is present.

   **Red, on the expected destination.** Before the host sets `DefaultLayout`, each of the four cases must be seen failing with the second outcome **at its own expected destination**. Nothing else is a valid baseline:
   - a departure to any other URL is an unrelated redirect, to be explained before the work continues;
   - a timeout is inconclusive, to be resolved from the captured state, not counted.

   The plan records the red run case by case, with the observed URL.

5. The notice clears in a reused canvas. After the Register case leaves its notice standing:
   - mark the canvas iframe's document (a property set on its `window`) and begin a runtime-audit checkpoint, as the existing pinned re-entry checkpoint does;
   - choose another story in the sidebar (A → B);
   - assert the active canvas frame still carries the mark, so it is the same document, and that it shows story B with no notice;
   - return to Register → Default (B → A) and assert the mark is still there, the form is back and there is no notice;
   - assert the checkpoint under the pinned re-entry law: no new bootstrap, no `beforeunload` or `pagehide`.

   If the mark is missing after either move, the fact fails as "canvas not reused", never passes. A different iframe with no notice proves nothing about clearing.

6. One in-canvas link click (Register's "Log in" link, `Account/Login`) is prevented and names its target. bUnit does not model link interception, so this leg exists only here.

The existing sweep staying green is the proof that BlazingStory's own pool moves still pass the guard.

## 5. Rollout

Bragi ships first (tag, NuGet). Yggdrasil follows in one PR: the `BragiVersion` bump, the `App.razor` parameter and the browser facts, because the browser gate builds against released packages. Inside Bifröst the workspace crossing lets both be developed together before any tag.

## 6. Documents to Update in the Same Change

- `Bragi/KNOWN-ISSUES.md`: close "Register: still open" with the mechanism and add Rename Passkey to the record. In the same entry, state that a reader can still leave the catalog from a story, and list §2.4's two links with their distinct outcomes (the provider link takes the whole tab; the Manage link takes the canvas) as open.
- `Bragi/CLAUDE.md` and `Bragi/README.md`: Bragi now carries one piece of behavioral code, which went through the spec cycle; name the layout and the test class.
- `Yggdrasil/CLAUDE.md` and README, `Hosting.Stories` row: the host sets the canvas layout.
- Comments that cite the open issue: `DrivenStoryNavigationTests` (Register fact), `ForgotPassword.stories.razor`, `RenamePasskey.stories.razor`.
