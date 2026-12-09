# Story-Canvas Navigation Guard Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (the platform default per `../../../CLAUDE.md` §2.8; superpowers:executing-plans is the narrow separate-session fallback) paired with superpowers:test-driven-development on every coding task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A story in the BlazingStory canvas stays on its story. A component's navigation out of the canvas is prevented and named in a notice; BlazingStory's own canvas moves pass.

**Architecture:** Bragi ships `StoryCanvasLayout`, a layout holding Blazor's `NavigationLock` (interactive renders only) and one rule, `StoryCanvasNavigation.StaysInCanvas`: a target stays when it resolves to the canvas page, `iframe.html` under the app base, on the same scheme, host and effective port. Yggdrasil's `Hosting.Stories` passes the layout as `BlazingStoryApp.DefaultLayout`, which wraps every story in the canvas and nothing in the outer catalog. Spec: `../specs/2026-12-09-story-canvas-navigation-guard-design.md`.

**Tech Stack:** .NET 11 / C# 15, Razor class library (`Microsoft.NET.Sdk.Razor`), BlazingStory 1.0.0-preview.103, xUnit v3 on MTP v2 + Shouldly, bUnit 2.15, Playwright 1.65 (Chromium) for the browser gate.

## Global Constraints

- **No git commits, ever.** Stage (`git add`) and stop; the human commits. This overrides any commit step in a skill flow. Each task's last step stages its diff.
- **Never branch Bifröst.** Bragi work goes on a Bragi branch and Yggdrasil work on a Yggdrasil branch. Before Task 1 and before Task 4, check the realm for an open feature fork (`git -C <Realm> branch --show-current`, `gh pr list` in the realm). If one is open, use it. Otherwise `git -C <Realm> checkout -b feature/story-canvas-navigation-guard`.
- **Tabs in C# and CSS; four spaces in Razor. Warnings are errors.** A single warning fails the build.
- **House rules bind every new line** (`../../house-rules.md`): target-typed `new()`, collection expressions, expression-bodied members with the arrow on the declaration line, accessibility omitted when it is the default, no string concatenation, `is null`/`is not null`, C# 14 extension blocks invoked in extension style, `[GeneratedRegex]` only, every async method ending in `CancellationToken cancellationToken = default`.
- **Tests:** Shouldly; test classes `public sealed`; test methods with no accessibility modifier; sentence-shaped names with underscores. MTP runner: VSTest `--filter` does not work; use `-- --filter-class "*.Name"` or `-- --filter-method "*.Name"`.
- **No `ConfigureAwait` in `.razor` files or in tests.**
- **On a wall, halt and report.** Do not improvise around a failing premise. Three named walls are listed under "Halt conditions".
- **US English.** Repo-relative paths only in any document.

### Where this plan departs from surrounding code (ruled: approved by Buvy, 2026-12-09)

The existing `StoriesBrowserRuntimeSmokeTests.cs` predates some house rules. New code in that file follows the law, not its neighbors:

1. New async helpers take `CancellationToken cancellationToken = default`; the existing ones take a required token.
2. New failure messages use interpolation only; the existing ones concatenate with `+`.
3. No regex is added. The file's one `new Regex(...)` is left alone (out of scope).
4. `StoryCanvasLayout` is a Razor component and is therefore `public` and unsealed, like `StoryShell` beside it. `public` has a justified caller (the host's `App.razor`). The "every class is sealed" law has no Razor spelling short of a code-behind partial; this plan follows the `StoryShell` precedent and flags it here.

## File Structure

| File | Responsibility |
|---|---|
| `Bragi/src/DesignSystem.Stories/Shell/StoryCanvasNavigation.cs` | The rule (`StaysInCanvas`) and the notice's target text (`DescribeTarget`) |
| `Bragi/src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor` | The canvas layout: lock, body, notice |
| `Bragi/src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor.css` | The notice's skin (Bragi's first scoped stylesheet) |
| `Bragi/tests/DesignSystem.Stories.Tests/Shell/StoryCanvasNavigationTests.cs` | Rule facts |
| `Bragi/tests/DesignSystem.Stories.Tests/Shell/StoryCanvasLayoutTests.cs` | Layout facts, including the four real forms |
| `Bragi/tests/DesignSystem.Stories.Tests/InteractiveBunitContext.cs` | Gains the shared `Fill` helper (moved) |
| `Bragi/tests/DesignSystem.Stories.Tests/DrivenStoryNavigationTests.cs` | Loses its private `Fill`; three comments rewritten |
| `Bragi/src/DesignSystem.Stories/Authentication/ForgotPassword.stories.razor`, `Account/RenamePasskey.stories.razor` | Comments rewritten |
| `Bragi/KNOWN-ISSUES.md`, `Bragi/CLAUDE.md`, `Bragi/README.md` | Record and pair sync |
| `Yggdrasil/tests/Hosting.Stories.Tests/BrowserRuntime/StoriesBrowserRuntimeSmokeTests.cs` | Two new explicit browser tests and their helpers |
| `Yggdrasil/src/Hosting.Stories/Components/App.razor` | Passes `DefaultLayout` |
| `Yggdrasil/Directory.Packages.props` | `BragiVersion` bump (after Bragi's tag) |
| `Yggdrasil/CLAUDE.md`, `Yggdrasil/README.md` | Pair sync |

Bragi's `src/Directory.Build.props` already grants `InternalsVisibleTo` to the test assembly. Nothing is made `public` for a test.

## Halt conditions

Stop and report to the human, with the evidence, if any of these happens:

1. **"Canvas not reused"** in Task 5's second test. The spec's notice-clearing proof assumes BlazingStory moves a story change inside the same iframe document.
2. **A red case leaves for an unexpected destination**, or stays inconclusive after its captured state has been read (Task 4).
3. **A budget margin under one minute** (Task 8): on the step when the job has no room, or on the fixture's clock once its interval has been measured. An upper bound that looks short is a reason to measure, not a halt. The spec's rule decides what happens next; the human rules on the job cap.

One switch is pre-approved by the spec and is not a halt: if `NavigationLock` misbehaves in the real canvas, replace it in `StoryCanvasLayout` with a direct `Navigation.RegisterLocationChangingHandler(...)` registered in `OnAfterRender(firstRender)` when `RendererInfo.IsInteractive`, disposed with the component. Same rule, same tests. Say so in the task report.

---

## Part A — Bragi

### Task 1: The rule

**Files:**
- Create: `Bragi/src/DesignSystem.Stories/Shell/StoryCanvasNavigation.cs`
- Test: `Bragi/tests/DesignSystem.Stories.Tests/Shell/StoryCanvasNavigationTests.cs`

**Interfaces:**
- Produces: `static class StoryCanvasNavigation` (internal), namespace `Norse.DesignSystem.Stories.Shell`, with an extension block on `NavigationManager`: `bool StaysInCanvas(string targetLocation)` and `string DescribeTarget(string targetLocation)`.
- Naming note: the parameter is `targetLocation` and the method `DescribeTarget` on purpose. Names containing `uri`/`url` would trip CA1054/CA1055.

- [ ] **Step 1: Write the failing tests**

`Bragi/tests/DesignSystem.Stories.Tests/Shell/StoryCanvasNavigationTests.cs`:

```csharp
using Microsoft.AspNetCore.Components;
using Norse.DesignSystem.Stories.Shell;

namespace Norse.DesignSystem.Stories.Tests.Shell;

public sealed class StoryCanvasNavigationTests
{
	const string
		Root = "http://localhost/",
		PathBase = "http://localhost/catalog/";

	// BlazingStory's own canvas moves, in every spelling a target can arrive in.
	[Theory]
	[InlineData(Root, "iframe.html?viewMode=story&id=authentication-login--default&args=&globals=")]
	[InlineData(Root, "./iframe.html?viewMode=story&id=authentication-login--default")]
	[InlineData(Root, "/iframe.html")]
	[InlineData(Root, "http://localhost/iframe.html?id=authentication-login--default")]
	[InlineData(Root, "http://localhost:80/iframe.html?id=authentication-login--default")]
	[InlineData(PathBase, "iframe.html?id=authentication-login--default")]
	[InlineData(PathBase, "/catalog/iframe.html")]
	void A_target_on_the_canvas_page_stays_in_the_canvas(string baseUri, string target)
	{
		CanvasNavigation navigation = new(baseUri);

		navigation.StaysInCanvas(target).ShouldBeTrue();
	}

	// Wrong path: every destination a story component has been seen to reach for.
	[Theory]
	[InlineData(Root, "/")]
	[InlineData(Root, "/Account/ForgotPasswordConfirmation")]
	[InlineData(Root, "/Account/ResetPasswordConfirmation")]
	[InlineData(Root, "/Account/Manage/Passkeys?status=passkey-updated")]
	[InlineData(Root, "Account/Login")]
	[InlineData(Root, "./?path=/custom/scenarios")]
	[InlineData(Root, "iframe.htmlx")]
	[InlineData(Root, "sub/iframe.html")]
	[InlineData(PathBase, "/iframe.html")]
	void A_target_off_the_canvas_page_is_not_in_the_canvas(string baseUri, string target)
	{
		CanvasNavigation navigation = new(baseUri);

		navigation.StaysInCanvas(target).ShouldBeFalse();
	}

	// Right path, wrong origin. The path alone is not the canvas.
	[Theory]
	[InlineData("https://other.example/iframe.html")]
	[InlineData("//other.example/iframe.html")]
	[InlineData("http://localhost:81/iframe.html")]
	[InlineData("https://localhost/iframe.html")]
	void The_canvas_path_on_another_origin_is_not_in_the_canvas(string target)
	{
		CanvasNavigation navigation = new(Root);

		navigation.StaysInCanvas(target).ShouldBeFalse();
	}

	// The notice names a same-origin target by path and query, anything else in full.
	[Theory]
	[InlineData(Root, "/", "/")]
	[InlineData(Root, "Account/Login", "/Account/Login")]
	[InlineData(Root, "/Account/Manage/Passkeys?status=passkey-updated", "/Account/Manage/Passkeys?status=passkey-updated")]
	[InlineData(Root, "http://localhost/Account/Register", "/Account/Register")]
	[InlineData(PathBase, "Account/Login", "/catalog/Account/Login")]
	[InlineData(Root, "https://other.example/iframe.html", "https://other.example/iframe.html")]
	[InlineData(Root, "//other.example/start?x=1", "http://other.example/start?x=1")]
	void A_target_is_described_by_path_and_query_on_this_origin_and_in_full_off_it(
		string baseUri, string target, string description)
	{
		CanvasNavigation navigation = new(baseUri);

		navigation.DescribeTarget(target).ShouldBe(description);
	}

	// A NavigationManager needs only its base and current URIs to resolve a target; it never navigates here.
	sealed class CanvasNavigation : NavigationManager
	{
		internal CanvasNavigation(string baseUri) =>
			Initialize(baseUri, $"{baseUri}iframe.html?viewMode=story&id=story");
	}
}
```

- [ ] **Step 2: Run to verify failure**

Run, from `Bragi`: `dotnet test Bragi.slnx -- --filter-class "*.StoryCanvasNavigationTests"`
Expected: does not compile (`StaysInCanvas`/`DescribeTarget` unknown). The compile failure is the red state.

- [ ] **Step 3: Implement**

`Bragi/src/DesignSystem.Stories/Shell/StoryCanvasNavigation.cs`:

```csharp
using Microsoft.AspNetCore.Components;

namespace Norse.DesignSystem.Stories.Shell;

/// <summary>
///     The story canvas's navigation rule: which targets are the canvas itself, and how a held target is named.
/// </summary>
/// <remarks>
///     Inside a canvas iframe BlazingStory navigates to exactly one page, <c>iframe.html</c> under the app base,
///     varying only the query. Every other target is a story component trying to leave its story.
/// </remarks>
static class StoryCanvasNavigation
{
	const string CanvasPage = "iframe.html";

	// HostAndPort is Host | StrongPort, so an explicit default port equals an omitted one.
	const UriComponents Origin = UriComponents.Scheme | UriComponents.HostAndPort;

	extension(NavigationManager navigation)
	{
		/// <summary>
		///     Whether a navigation target resolves to the canvas page: same scheme, host, effective port and
		///     path. The query and fragment are BlazingStory's business and are not inspected.
		/// </summary>
		/// <param name="targetLocation">
		///     The target as the navigation supplied it: absolute, relative, root-relative or scheme-relative.
		/// </param>
		internal bool StaysInCanvas(string targetLocation) =>
			Same(navigation.ToAbsoluteUri(targetLocation), navigation.ToAbsoluteUri(CanvasPage), Origin | UriComponents.Path);

		/// <summary>The target as the notice names it: path and query on this origin, the full URL off it.</summary>
		/// <param name="targetLocation">The target as the navigation supplied it.</param>
		internal string DescribeTarget(string targetLocation)
		{
			var target = navigation.ToAbsoluteUri(targetLocation);
			return Same(target, navigation.ToAbsoluteUri(CanvasPage), Origin) ?
				target.PathAndQuery :
				target.AbsoluteUri;
		}
	}

	static bool Same(Uri left, Uri right, UriComponents components) =>
		Uri.Compare(left, right, components, UriFormat.Unescaped, StringComparison.Ordinal) == 0;
}
```

- [ ] **Step 4: Run to verify pass**

Run: `dotnet test Bragi.slnx -- --filter-class "*.StoryCanvasNavigationTests"`
Expected: 27 passed (7 + 9 + 4 + 7), 0 failed. If a row fails, the rule is wrong, not the row: the rows are the spec's §2.2 and §4.

- [ ] **Step 5: Stage**

`git -C Bragi add src/DesignSystem.Stories/Shell/StoryCanvasNavigation.cs tests/DesignSystem.Stories.Tests/Shell/StoryCanvasNavigationTests.cs`

---

### Task 2: The layout

**Files:**
- Create: `Bragi/src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor`
- Create: `Bragi/src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor.css`
- Modify: `Bragi/tests/DesignSystem.Stories.Tests/InteractiveBunitContext.cs` (gains `Fill`)
- Modify: `Bragi/tests/DesignSystem.Stories.Tests/DrivenStoryNavigationTests.cs` (loses its private `Fill`, lines 875–883)
- Test: `Bragi/tests/DesignSystem.Stories.Tests/Shell/StoryCanvasLayoutTests.cs`

**Interfaces:**
- Consumes: `StaysInCanvas`, `DescribeTarget` (Task 1).
- Produces: `StoryCanvasLayout`, a public layout component in `Norse.DesignSystem.Stories.Shell`. Contract the host and the browser tests rely on: the notice is an element with `role="status"` and `data-story-navigation="{described target}"`, rendered after `@Body`.

**What the framework does, so nothing here is guessed** (read from the 11.0.0 and bUnit 2.15.2 assemblies, 2026-12-09):
- `NavigationLock` registers its location-changing handler in `SetParametersAsync` and awaits `OnBeforeInternalNavigation` for each navigation.
- Registering the first handler calls `NavigationManager.SetNavigationLockState`. The base throws `NotSupportedException`; the static-render `HttpNavigationManager` does not override it. Hence the `RendererInfo.IsInteractive` guard.
- `BunitNavigationManager` runs registered handlers and pushes a `NavigationHistory` whose `State` is `Prevented` or `Succeeded`. `History` is a stack: the first entry is the latest.

- [ ] **Step 1: Move `Fill` to the shared base**

A second test class needs it. In `InteractiveBunitContext.cs`, add inside the class:

```csharp
	// Mirrors storyDriver.js: fill every text input the story exposes, in order. The driver also skips
	// disabled inputs; callers with a read-only display field target the editable one directly.
	protected static void Fill<TComponent>(IRenderedComponent<TComponent> story, params string[] values)
		where TComponent : IComponent
	{
		var inputs = story.FindAll("fluent-text-input");
		for (var index = 0; index < values.Length; index++)
			inputs[index].Change(values[index]);
	}
```

Delete the private `Fill` and its two comment lines from the end of `DrivenStoryNavigationTests.cs`. Run `dotnet test Bragi.slnx -- --filter-class "*.DrivenStoryNavigationTests"`; expected: all pass, as before.

- [ ] **Step 2: Write the failing tests**

`Bragi/tests/DesignSystem.Stories.Tests/Shell/StoryCanvasLayoutTests.cs`:

```csharp
using Bunit;
using Bunit.TestDoubles;
using Microsoft.AspNetCore.Components;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.FluentUI.AspNetCore.Components;
using Norse.AuthN.Components.FluentUI;
using Norse.AuthN.Components.FluentUI.Manage;
using Norse.DesignSystem.Stories.Shell;

namespace Norse.DesignSystem.Stories.Tests.Shell;

/// <summary>
///     The canvas guard. BlazingStory applies its default layout through a <see cref="LayoutView" />, so these
///     facts compose the layout the same way; <c>StoryCatalog.RenderStory</c> renders a template alone and
///     never applies it.
/// </summary>
public sealed class StoryCanvasLayoutTests : InteractiveBunitContext
{
	const string
		CanvasMove = "iframe.html?viewMode=story&id=authentication-login--default&args=&globals=",
		Notice = "[data-story-navigation]";

	public StoryCanvasLayoutTests()
	{
		JSInterop.Mode = JSRuntimeMode.Loose;
		Services.AddFluentUIComponents();
		Services
			.AddLogging()
			.AddNorseStoryFakes();
	}

	BunitNavigationManager Navigation =>
		Services.GetRequiredService<BunitNavigationManager>();

	[Fact]
	void A_navigation_out_of_the_canvas_is_prevented_and_named()
	{
		var canvas = RenderCanvas();

		Navigation.NavigateTo("/Account/ForgotPasswordConfirmation");

		AssertHeld(canvas, "/Account/ForgotPasswordConfirmation");
	}

	[Fact]
	void A_forced_load_out_of_the_canvas_is_prevented_too()
	{
		var canvas = RenderCanvas();

		Navigation.NavigateTo("/", forceLoad: true);

		AssertHeld(canvas, "/");
	}

	[Fact]
	void A_canvas_move_succeeds_and_clears_the_notice()
	{
		var canvas = RenderCanvas();
		Navigation.NavigateTo("/");
		AssertHeld(canvas, "/");

		Navigation.NavigateTo(CanvasMove);

		canvas.WaitForAssertion(() =>
		{
			Navigation.History.First().State.ShouldBe(NavigationState.Succeeded);
			canvas.FindAll(Notice).ShouldBeEmpty();
		});
	}

	[Fact]
	void A_later_prevented_navigation_replaces_the_notice()
	{
		var canvas = RenderCanvas();
		Navigation.NavigateTo("/");
		AssertHeld(canvas, "/");

		Navigation.NavigateTo("Account/Login");

		canvas.WaitForAssertion(() =>
			canvas.FindAll(Notice).ShouldHaveSingleItem().GetAttribute("data-story-navigation").ShouldBe("/Account/Login"));
	}

	// The static HttpNavigationManager throws on a navigation lock, so a static render must register none.
	// bUnit's manager tolerates the lock, so the observable here is the navigation: with no handler it succeeds.
	[Fact]
	async Task A_static_render_registers_no_guard()
	{
		await using BunitContext context = new();
		context.Renderer.SetRendererInfo(new("Static", false));
		var canvas = context.Render<LayoutView>(parameters => parameters
			.Add(view => view.Layout, typeof(StoryCanvasLayout))
			.AddChildContent("<p>story</p>"));
		var navigation = context.Services.GetRequiredService<BunitNavigationManager>();

		navigation.NavigateTo("/");

		canvas.WaitForAssertion(() =>
			navigation.History.ShouldHaveSingleItem().State.ShouldBe(NavigationState.Succeeded));
		canvas.FindAll(Notice).ShouldBeEmpty();
	}

	// The four playground forms whose success is a soft navigation, submitted where a reader submits them.
	[Fact]
	async Task Register_submitted_in_the_canvas_stays_on_its_story()
	{
		var canvas = RenderCanvas<Register>();
		Fill(canvas, "designer@example.com", "aaaaaaaa");

		await canvas.Find("form").SubmitAsync();

		AssertHeld(canvas, "/");
		canvas.FindAll("form").ShouldHaveSingleItem();
	}

	[Fact]
	async Task Forgot_password_submitted_in_the_canvas_stays_on_its_story()
	{
		var canvas = RenderCanvas<ForgotPassword>();
		Fill(canvas, "designer@example.com");

		await canvas.Find("form").SubmitAsync();

		AssertHeld(canvas, "/Account/ForgotPasswordConfirmation");
		canvas.FindAll("form").ShouldHaveSingleItem();
	}

	[Fact]
	async Task Reset_password_submitted_in_the_canvas_stays_on_its_story()
	{
		var canvas = RenderCanvas<ResetPasswordForm>(form => form.Add(reset => reset.Code, "story"));
		Fill(canvas, "designer@example.com", "aaaaaaaa");

		await canvas.Find("form").SubmitAsync();

		AssertHeld(canvas, "/Account/ResetPasswordConfirmation");
		canvas.FindAll("form").ShouldHaveSingleItem();
	}

	[Fact]
	async Task A_passkey_rename_submitted_in_the_canvas_stays_on_its_story()
	{
		var canvas = RenderCanvas<RenamePasskey>(page => page.Add(rename => rename.Id, "cred-one"));
		Fill(canvas, "Home desktop");

		await canvas.Find("form").SubmitAsync();

		AssertHeld(canvas, "/Account/Manage/Passkeys?status=passkey-updated");
		canvas.FindAll("form").ShouldHaveSingleItem();
	}

	IRenderedComponent<LayoutView> RenderCanvas() =>
		Render<LayoutView>(parameters => parameters
			.Add(view => view.Layout, typeof(StoryCanvasLayout))
			.AddChildContent("<p>story</p>"));

	IRenderedComponent<LayoutView> RenderCanvas<TStory>(
		Action<ComponentParameterCollectionBuilder<TStory>>? story = null)
		where TStory : IComponent =>
		Render<LayoutView>(parameters => parameters
			.Add(view => view.Layout, typeof(StoryCanvasLayout))
			.AddChildContent(story));

	// One history entry, prevented, and the notice naming the target in both its hook and its text.
	void AssertHeld(IRenderedComponent<LayoutView> canvas, string target) =>
		canvas.WaitForAssertion(() =>
		{
			Navigation.History.ShouldHaveSingleItem().State.ShouldBe(NavigationState.Prevented);
			var notice = canvas.FindAll(Notice).ShouldHaveSingleItem();
			notice.GetAttribute("role").ShouldBe("status");
			notice.GetAttribute("data-story-navigation").ShouldBe(target);
			notice.TextContent.ShouldContain(target);
		});
}
```

- [ ] **Step 3: Run to verify failure**

Run: `dotnet test Bragi.slnx -- --filter-class "*.StoryCanvasLayoutTests"`
Expected: does not compile (`StoryCanvasLayout` unknown).

- [ ] **Step 4: Implement the layout**

`Bragi/src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor`:

```razor
@inherits LayoutComponentBase
@using Microsoft.AspNetCore.Components.Routing
@inject NavigationManager Navigation

@*
    The canvas guard. The host passes this as BlazingStoryApp.DefaultLayout, so it wraps every story in the
    canvas iframe and nothing in the outer catalog. A story component that navigates (a form's success hop,
    a link) would otherwise move the iframe off its story: the iframe is a live instance of the catalog app,
    and its own router would handle the target. BlazingStory's own moves all target iframe.html and pass.

    The lock renders only when interactive: the static HttpNavigationManager throws on a navigation lock, and
    a static render has nothing to guard. Links that never ask .NET (target="_top", a forced load from markup)
    are not stopped here -- see KNOWN-ISSUES.md.
*@
@if (RendererInfo.IsInteractive)
{
    <NavigationLock OnBeforeInternalNavigation="HoldInCanvas" />
}
@Body
@if (_heldTarget is not null)
{
    <p class="story-canvas-notice" role="status" data-story-navigation="@_heldTarget">
        Story catalog: this story would have navigated to <code>@_heldTarget</code>.
    </p>
}

@code {
    /// <summary>The last target the guard held, as the notice names it. Null when nothing is held.</summary>
    string? _heldTarget;

    /// <summary>
    ///     Lets a canvas move through and clears the notice, so one story's notice never follows the reader
    ///     into the next; prevents anything else and names it.
    /// </summary>
    void HoldInCanvas(LocationChangingContext context)
    {
        if (Navigation.StaysInCanvas(context.TargetLocation))
        {
            _heldTarget = null;
            return;
        }

        context.PreventNavigation();
        _heldTarget = Navigation.DescribeTarget(context.TargetLocation);
    }
}
```

`Bragi/src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor.css`:

```css
.story-canvas-notice {
	border: 1px dashed var(--color-neutral-500);
	border-radius: var(--radius-sm);
	font-size: var(--font-size-sm);
	margin: var(--spacing-4);
	padding: var(--spacing-2) var(--spacing-3);
}

.story-canvas-notice code {
	font-family: var(--font-family-mono);
}
```

The custom properties are Naglfar's tokens (`norse-design-tokens.css`), which the host's canvas page links.

- [ ] **Step 5: Run to verify pass**

Run: `dotnet test Bragi.slnx -- --filter-class "*.StoryCanvasLayoutTests"`
Expected: 9 passed, 0 failed.

Then the whole realm: `dotnet build Bragi.slnx` (0 warnings) and `dotnet test Bragi.slnx` (all pass). The three existing soft-navigation facts in `DrivenStoryNavigationTests` must pass unchanged: they render the bare component, and the component still soft-navigates.

- [ ] **Step 6: Stage**

`git -C Bragi add src/DesignSystem.Stories/Shell tests/DesignSystem.Stories.Tests/Shell tests/DesignSystem.Stories.Tests/InteractiveBunitContext.cs tests/DesignSystem.Stories.Tests/DrivenStoryNavigationTests.cs`

---

### Task 3: Bragi's record

No test step: comments and documents only. The gate is `dotnet build Bragi.slnx` and `dotnet test Bragi.slnx` still green afterwards.

**Files:** `Bragi/KNOWN-ISSUES.md`, `Bragi/CLAUDE.md`, `Bragi/README.md`, `Bragi/tests/DesignSystem.Stories.Tests/DrivenStoryNavigationTests.cs`, `Bragi/src/DesignSystem.Stories/Authentication/ForgotPassword.stories.razor`, `Bragi/src/DesignSystem.Stories/Account/RenamePasskey.stories.razor`

- [ ] **Step 1: `KNOWN-ISSUES.md`**

  1. Rename the heading `### Register: still open — a third mechanism (2026-08-11)` to `### Register: a third mechanism (2026-08-11), closed by the canvas guard (2026-12-09)`.
  2. Rename the heading above it from `…closed for Login/Logout, open for Register (2026-08-11)` to `…closed for Login/Logout (2026-08-11) and for Register (2026-12-09)`, and in its last paragraph change `see "Register: still open" below` to `see "Register: a third mechanism" below`.
  3. In the "Register" section, replace the whole paragraph that begins `**Not fixed.**` with:

```markdown
**Fixed 2026-12-09 by the canvas guard.** `StoryCanvasLayout` (`src/DesignSystem.Stories/Shell/`) is the layout the host passes as `BlazingStoryApp.DefaultLayout`. BlazingStory wraps every story in the canvas with it and nothing in the outer catalog, which is what the earlier `NavigationManager`-wrapper idea could not guarantee. It holds a `NavigationLock` and prevents every navigation that does not resolve to the canvas page itself (`iframe.html` under the app base, same scheme, host and port), then shows "Story catalog: this story would have navigated to …" under the story. BlazingStory's own canvas moves all target `iframe.html`, so they pass. Rename Passkey → Default had the same fault (a soft navigation to `/Account/Manage/Passkeys?status=passkey-updated`) and is closed by the same guard, as are the in-app links on the gate pages. The components are unchanged and still soft-navigate; `DrivenStoryNavigationTests` still pins that. The guard is pinned by `StoryCanvasNavigationTests` and `StoryCanvasLayoutTests`, and in a real browser by Yggdrasil's `StoriesBrowserRuntimeSmokeTests`. Design: `../Glitnir/docs/Bragi/specs/2026-12-09-story-canvas-navigation-guard-design.md`.

### Still open: a reader can leave the catalog from a story (2026-12-09)

The guard closes the navigations that ask .NET. **It does not mean a reader can no longer leave the catalog from a story.** Two links never ask .NET, and the guard cannot see either. Both are correct in a real host. Both outcomes below are read from the code and were not reproduced in a browser.

| Link | Mechanism | Story that renders it | A reader's click |
|---|---|---|---|
| Each external provider's start link (Heimdall's `SignInMethodLinks`) | A native anchor with `target="_top"`: the router does not intercept it, and the browser navigates the top-level window | Login → External Providers, whose fake supplies `/Account/PerformExternalLogin?provider=Example&returnUrl=…` | **The whole catalog tab** leaves for that URL; the host's catch-all route answers with the catalog at an address it has no page for |
| Manage's "add another service" link (Heimdall's `Manage/ExternalLogins`) | A `FluentLink` with `ForceLoad="true"`, sent by FluentUI through a forced, script-originated `Blazor.navigateTo` | External Logins, wherever the account fake offers its one available provider | **The canvas iframe** loads `Account/Manage/LinkExternalLogin?provider=…` as a document, and the catch-all route answers with a catalog shell inside the preview pane |

Neither is fixed. Stopping them needs a different tool from a location-changing handler: the story fakes' URLs, or a click interceptor in the canvas.
```

- [ ] **Step 2: `Bragi/CLAUDE.md`**

  Directly after the paragraph that begins `**Design-system content here is exempt from the platform's brainstorm → spec → plan → TDD cycle**`, insert:

```markdown
**The canvas navigation guard is that behavioral logic (2026-12-09), and it went through the full cycle.** `Shell/StoryCanvasLayout` is the layout the host passes as `BlazingStoryApp.DefaultLayout`, so it wraps every story in the canvas and nothing in the outer catalog. It renders a `NavigationLock` (interactive renders only: the static `HttpNavigationManager` throws on a lock) and prevents every navigation whose resolved target is not the canvas page itself (`StoryCanvasNavigation.StaysInCanvas`: `iframe.html` under the app base, same scheme, host and effective port), then names the target in a `role="status"` notice carrying `data-story-navigation`. A playground form that succeeds (Register, Forgot Password, Reset Password, Rename Passkey) or an in-app link click therefore stays on its story; BlazingStory's own canvas moves pass and clear the notice. It does not stop links that never ask .NET (`KNOWN-ISSUES.md`, "Still open"). The components' own soft navigations are unchanged and still pinned by `DrivenStoryNavigationTests`; the guard is pinned by `StoryCanvasNavigationTests` and `StoryCanvasLayoutTests`, and in a real browser by Yggdrasil's `StoriesBrowserRuntimeSmokeTests`. Whether to add driven success stories now that the canvas holds them is a content decision; none were added. Spec: `../Glitnir/docs/Bragi/specs/2026-12-09-story-canvas-navigation-guard-design.md`.
```

  In the **Build & test** paragraph, add `StoryCanvasNavigationTests` and `StoryCanvasLayoutTests` (the canvas guard) to the list of test classes, after `ServiceCollectionExtensionsTests`.

- [ ] **Step 3: `Bragi/README.md`**

  At the end of the section "How the stories fake a running backend" (after the paragraph ending `knows nothing else about them.`), add:

```markdown
One more piece of stagecraft. In the real app, a successful Register takes you to the home page. The catalog has no home page to go to, so the preview holds the story where it is and shows a small line beneath it instead: "Story catalog: this story would have navigated to `/`" ([`StoryCanvasLayout`](src/DesignSystem.Stories/Shell/StoryCanvasLayout.razor)). The same goes for the links between the sign-in pages. Links to an external sign-in provider are the exception and still leave the catalog; that is written up in [KNOWN-ISSUES](KNOWN-ISSUES.md).
```

- [ ] **Step 4: Comments that cite the open issue**

  `DrivenStoryNavigationTests.cs`, the comment above `An_unpinned_driven_register_story_soft_navigates_and_never_transitions` (lines 129–137). Replace with:

```csharp
	// Register never transitions: its handler signs nobody in, so Success is an ordinary soft
	// navigation to the server-resolved hop, not a forced reload -- correct for a real host. This
	// fact pins that the component does exactly that and no more. Inside a live BlazingStory canvas
	// the same navigation would move the iframe off its story; the canvas guard (StoryCanvasLayout)
	// prevents it there, and StoryCanvasLayoutTests holds that half. See KNOWN-ISSUES.md.
```

  Same file, the "Train 1 surfaces" comment (lines 165–169). Replace its last sentence, from `ForgotPassword and ResetPasswordForm change no principal:` to the end, with:

```csharp
	// Login carries. ForgotPassword and ResetPasswordForm change no principal: Success is an ordinary
	// soft navigation, the Register shape. The canvas guard holds it in a live canvas; the catalog
	// still stages no driven success story for either, a content choice.
```

  Same file, the comment above `A_passkey_rename_records_one_soft_navigation_to_the_updated_list` (lines 597–599). Replace with:

```csharp
	// A rename touches no sign-in, so success is an ordinary soft navigation -- the Forgot Password shape.
	// The canvas guard holds it in a live canvas; the catalog stages no driven "Renamed" story, and this
	// fact holds the component's own navigation over the page itself.
```

  `ForgotPassword.stories.razor`, lines 4–6. Replace with:

```razor
    @* Success is a soft navigation to the confirmation hop (no principal changes). In the canvas the guard
       (StoryCanvasLayout) holds it and names the target; no driven story stages it. The succeeded state is
       the confirmation page itself, "Email Sent". *@
```

  `RenamePasskey.stories.razor`, lines 4–8. Replace with:

```razor
    @* The page loads "Work laptop" through its server-shaped rename id and opens the form on the stored name. A
       rename touches no sign-in, so success is an ordinary soft navigation to the passkey list -- the Forgot
       Password shape. In the canvas the guard (StoryCanvasLayout) holds it and names the target; no driven
       success story is staged, and DrivenStoryNavigationTests holds that navigation. The StoryDriver fills
       every text input with its Email value, and the name is the form's only text input -- so Email carries
       the name. *@
```

- [ ] **Step 5: Verify and stage**

Run: `dotnet build Bragi.slnx` and `dotnet test Bragi.slnx`. Expected: 0 warnings, all pass.
`git -C Bragi add -A` (the realm's working tree holds only this plan's changes on the feature branch; if it holds anything else, add the files of this task by name instead).

---

## Part B — Yggdrasil

Inside Bifröst the workspace crossing forwards `Norse.DesignSystem.Stories` to the local Bragi project, so Tasks 4 to 6 run against Part A before any tag exists. All commands in this part run from `Yggdrasil` in the default Debug configuration **without** `-p:UseProjectReferences=false`.

One-time, if Chromium is not installed for this build output: `dotnet build tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj`, then `pwsh tests/Hosting.Stories.Tests/bin/Debug/net11.0/playwright.ps1 install chromium`.

### Task 4: The browser tests, and the red run

**Files:**
- Modify: `Yggdrasil/tests/Hosting.Stories.Tests/BrowserRuntime/StoriesBrowserRuntimeSmokeTests.cs`

**Why these shapes:**
- Both tests live in `StoriesBrowserRuntimeSmokeTests` and are `Explicit = true`. CI runs `-- --explicit only --filter-class "*.StoriesBrowserRuntimeSmokeTests"`; anything else is never discovered.
- Each case opens its story cold in its own evidence run, so a case that leaves its canvas cannot spoil the next. Each passes a distinct evidence name: an evidence run clears `TestResults/playwright/<test-name>` when it starts.
- After the submit the test waits for the first of three outcomes and never merges them: the notice; the frame leaving the canvas page; neither.
- "The canvas page" and "the expected destination" are whole URLs. The canvas page is this host's origin plus `/iframe.html`. Each destination is resolved against `fixture.Origin` and compared on scheme, host, effective port, path and query.
- Story ids follow BlazingStory's convention, as the file's existing constants do (`Authentication/Login` + `Locked Out` → `authentication-login--locked-out`). If `OpenDirectStoryAsync` times out waiting for a frame id, read the real href from the sidebar (the existing sweep's discovery output prints them) and correct the constant; do not guess twice.
- `designer@example.com` is the fakes' one made-up account and is not the `fail@example.com` playground sentinel. The fakes are stateless, so it is "fresh" on every run.

- [ ] **Step 1: Add the constants**

Below the existing `LoginNotAllowedLink` constant:

```csharp
	const string RegisterDefaultLink = "./?path=/story/authentication-register--default";
	const string HeldNavigationSelector = "[data-story-navigation]";
	const string PlaygroundEmail = "designer@example.com";
	const string PlaygroundPassword = "aaaaaaaa";
	const string CanvasMark = "register-default";
	static readonly TimeSpan
		HoldObservationWindow = TimeSpan.FromSeconds(10),
		HoldPollInterval = TimeSpan.FromMilliseconds(100);
```

Add `using System.Diagnostics;` to the file's usings (for `Stopwatch`).

- [ ] **Step 2: Add the helpers**

Beside the existing static helpers:

```csharp
	// Waits for the form to accept a submit (a statically rendered form offers none: Disabled="!CanSubmit"),
	// fills its first text input and every password field, and submits.
	static async Task SubmitPlaygroundAsync(
		IPage page,
		IFrame frame,
		string text,
		CancellationToken cancellationToken = default)
	{
		var story = frame.Locator(".preview-story-area");
		var submit = story.Locator("form :is(button, fluent-button)[type=submit]:not([disabled])").First;
		await AwaitPlaywrightActionAsync(
			page,
			Assertions.Expect(submit).ToBeVisibleAsync(
				new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
			cancellationToken);
		await AwaitPlaywrightActionAsync(
			page,
			story.Locator("form input:not([type=password]):not([type=hidden]):visible").First.FillAsync(
				text,
				new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
			cancellationToken);
		var passwords = story.Locator("form input[type=password]");
		var passwordCount = await AwaitPlaywrightResultAsync(page, passwords.CountAsync(), cancellationToken);
		for (var index = 0; index < passwordCount; index++)
			await AwaitPlaywrightActionAsync(
				page,
				passwords.Nth(index).FillAsync(
					PlaygroundPassword,
					new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
				cancellationToken);
		await AwaitPlaywrightActionAsync(
			page,
			submit.ClickAsync(new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
			cancellationToken);
	}

	// The canvas page is this host's /iframe.html: origin and path both. Another origin's /iframe.html is a
	// departure like any other.
	static bool IsCanvasPage(Uri origin, Uri location) =>
		SameUri(location, origin, UriComponents.Scheme | UriComponents.HostAndPort) &&
		location.AbsolutePath == "/iframe.html";

	static bool SameUri(Uri left, Uri right, UriComponents components) =>
		Uri.Compare(left, right, components, UriFormat.Unescaped, StringComparison.Ordinal) == 0;

	// Three outcomes, never merged. The notice: returns what it names. The frame leaving the canvas page:
	// fails, saying whether it went where this case goes when nothing stops it. Neither within the window:
	// inconclusive -- a timeout cannot tell a submit that never dispatched from a guard that blocked without
	// rendering its notice, so the failure carries what the canvas rendered.
	//
	// A departure is expected only when the whole destination matches: the destinations are resolved against
	// the host's own origin and compared on scheme, host, effective port, path and query. The expected path
	// on another origin is an unexpected destination.
	static async Task<string> AwaitHeldNavigationAsync(
		IPage page,
		IFrame frame,
		Uri origin,
		string caseName,
		string destination,
		string? fallbackDestination,
		CancellationToken cancellationToken = default)
	{
		const UriComponents WholeDestination =
			UriComponents.Scheme | UriComponents.HostAndPort | UriComponents.PathAndQuery;
		Uri expected = new(origin, destination);
		Uri? fallback = fallbackDestination is null ?
			null :
			new(origin, fallbackDestination);
		var notice = frame.Locator(HeldNavigationSelector);
		var window = Stopwatch.StartNew();
		while (window.Elapsed < HoldObservationWindow)
		{
			if (!Uri.TryCreate(frame.Url, UriKind.Absolute, out var location) || !IsCanvasPage(origin, location))
			{
				var isExpected = location is not null &&
					(SameUri(location, expected, WholeDestination) ||
						(fallback is not null && SameUri(location, fallback, WholeDestination)));
				throw new BrowserFailure(isExpected ?
					$"Case {caseName}: the canvas left its story for its expected destination {frame.Url}." :
					$"Case {caseName}: the canvas left its story for an unexpected destination {frame.Url}; expected {expected.AbsoluteUri}.");
			}

			if (await AwaitPlaywrightResultAsync(page, notice.CountAsync(), cancellationToken) > 0)
				return await AwaitPlaywrightResultAsync(
					page,
					notice.First.GetAttributeAsync(
						"data-story-navigation",
						new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
					cancellationToken) ?? "<no value>";

			await Task.Delay(HoldPollInterval, cancellationToken);
		}

		var story = frame.Locator(".preview-story-area");
		var rendered = await AwaitPlaywrightResultAsync(
			page,
			story.InnerTextAsync(new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
			cancellationToken);
		var fields = await AwaitPlaywrightResultAsync(
			page,
			story.Locator("form input:not([type=password]):not([type=hidden])").EvaluateAllAsync<string[]>(
				"inputs => inputs.map(input => `${input.type}=${input.value}`)"),
			cancellationToken);
		throw new BrowserFailure(
			$"""
			Case {caseName}: inconclusive -- the submit produced neither a notice nor a navigation within {HoldObservationWindow.TotalSeconds:F0}s.
			Rendered story: {rendered}
			Fields: {string.Join(", ", fields)}
			""");
	}

	static async Task MarkCanvasDocumentAsync(
		IPage page,
		IFrame frame,
		CancellationToken cancellationToken = default) =>
		await AwaitPlaywrightActionAsync(
			page,
			frame.EvaluateAsync($"() => {{ window.__norseCanvasMark = '{CanvasMark}'; }}"),
			cancellationToken);

	// A different iframe with no notice proves nothing about clearing: the mark must have survived the move.
	static async Task AssertSameCanvasDocumentAsync(
		IPage page,
		IFrame frame,
		string state,
		CancellationToken cancellationToken = default)
	{
		var mark = await AwaitPlaywrightResultAsync(
			page,
			frame.EvaluateAsync<string?>("() => window.__norseCanvasMark ?? null"),
			cancellationToken);
		if (mark != CanvasMark)
			throw new BrowserFailure(
				$"State {state}: canvas not reused -- the active canvas document carries mark {mark ?? "<none>"}.");
	}

	static async Task AssertNoHeldNoticeAsync(
		IPage page,
		IFrame frame,
		CancellationToken cancellationToken = default) =>
		await AwaitPlaywrightActionAsync(
			page,
			Assertions.Expect(frame.Locator(HeldNavigationSelector)).ToHaveCountAsync(
				0,
				new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
			cancellationToken);
```

- [ ] **Step 3: Add the four-case test**

```csharp
	// Each playground Default whose success is a soft navigation. The destination is both where the frame
	// goes when nothing stops it and what the notice must name. Register has a second acceptable
	// observation: BlazingStory's fallback pushes /?path=/custom/scenarios straight after /.
	[Theory(Explicit = true, Timeout = 300_000)]
	[InlineData("register", RegisterDefaultLink, PlaygroundEmail, "/", "/?path=/custom/scenarios")]
	[InlineData("forgot-password", "./?path=/story/authentication-forgot-password--default", PlaygroundEmail,
		"/Account/ForgotPasswordConfirmation", null)]
	[InlineData("reset-password", "./?path=/story/authentication-reset-password--default", PlaygroundEmail,
		"/Account/ResetPasswordConfirmation", null)]
	[InlineData("rename-passkey", "./?path=/story/account-rename-passkey--default", "Home desktop",
		"/Account/Manage/Passkeys?status=passkey-updated", null)]
	async Task A_playground_success_navigation_is_held_in_its_canvas(
		string caseName,
		string link,
		string text,
		string destination,
		string? fallbackDestination)
	{
		var evidence = await fixture.OpenEvidenceAsync(
			$"{nameof(A_playground_success_navigation_is_held_in_its_canvas)}_{caseName}");
		await evidence.ExecuteAsync(async operation =>
		{
			var page = operation.Page;
			using StoriesRuntimeAudit audit = new(page, fixture.Origin, () => fixture.CurrentState);
			fixture.CurrentState = $"<playground {caseName}>";
			await operation.RunPhaseAsync(
				$"Playground {caseName} holds its success navigation",
				BrowserTimeouts.HostStartup,
				async cancellationToken =>
				{
					var frame = await OpenDirectStoryAsync(page, fixture.Origin, link, cancellationToken);
					await SubmitPlaygroundAsync(page, frame, text, cancellationToken);
					var held = await AwaitHeldNavigationAsync(
						page, frame, fixture.Origin, caseName, destination, fallbackDestination, cancellationToken);
					if (held != destination)
						throw new BrowserFailure(
							$"Case {caseName}: the notice named {held}; expected {destination}.");

					// The notice is catalog chrome: outside the story area, and wearing Bragi's scoped style,
					// which proves the RCL's style bundle reaches the canvas page.
					await AwaitPlaywrightActionAsync(
						page,
						Assertions.Expect(frame.Locator($".preview-story-area {HeldNavigationSelector}"))
							.ToHaveCountAsync(0, new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
						cancellationToken);
					await AwaitPlaywrightActionAsync(
						page,
						Assertions.Expect(frame.Locator(HeldNavigationSelector)).ToHaveCSSAsync(
							"border-top-style",
							"dashed",
							new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
						cancellationToken);
					await AwaitPlaywrightActionAsync(
						page,
						Assertions.Expect(frame.Locator(".preview-story-area form")).ToHaveCountAsync(
							1,
							new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
						cancellationToken);
					var storyId = StoryIdFrom(new(fixture.Origin, link), link);
					if (!IsStoryCanvasUrl(frame.Url, storyId))
						throw new BrowserFailure(
							$"Case {caseName}: the canvas is on {frame.Url}; required its story {storyId}.");
					await AssertFrameLawAsync(page, link, audit, cancellationToken);
				});
		}, StoriesBrowserFixture.CreateEvidencePolicy()).WaitAsync(TestContext.Current.CancellationToken);
	}
```

- [ ] **Step 4: Add the reused-canvas test**

```csharp
	// The notice clears in the same iframe document, not merely in whichever canvas is visible next, and an
	// in-canvas link click is held like a form's success hop. A -> B -> A under the pinned re-entry law: no
	// new bootstrap, no beforeunload or pagehide.
	[Fact(Explicit = true, Timeout = 300_000)]
	async Task A_held_notice_clears_when_its_reused_canvas_moves_and_a_link_click_is_held()
	{
		var evidence = await fixture.OpenEvidenceAsync(
			nameof(A_held_notice_clears_when_its_reused_canvas_moves_and_a_link_click_is_held));
		await evidence.ExecuteAsync(async operation =>
		{
			var page = operation.Page;
			using StoriesRuntimeAudit audit = new(page, fixture.Origin, () => fixture.CurrentState);
			fixture.CurrentState = "<reused canvas: Register held>";
			IFrame? register = null;
			await operation.RunPhaseAsync(
				"Register holds its success navigation and its canvas is marked",
				BrowserTimeouts.HostStartup,
				async cancellationToken =>
				{
					await InstallLifecycleProbeAsync(page, cancellationToken);
					register = await OpenDirectStoryAsync(page, fixture.Origin, RegisterDefaultLink, cancellationToken);
					await SubmitPlaygroundAsync(page, register, PlaygroundEmail, cancellationToken);
					await AwaitHeldNavigationAsync(
						page, register, fixture.Origin, "reused-canvas-register", "/", "/?path=/custom/scenarios",
						cancellationToken);
					await MarkCanvasDocumentAsync(page, register, cancellationToken);
					await ExpandStoryRootsAsync(page, cancellationToken);
				});

			fixture.CurrentState = "<reused canvas: A to B to A>";
			await operation.RunPhaseAsync(
				"The notice clears across a move inside the same canvas document",
				BrowserTimeouts.HostStartup,
				async cancellationToken =>
				{
					var checkpoint = audit.BeginCheckpoint();
					await NavigateCatalogLinkAsync(page, ColdRegisterValidationLink, cancellationToken);
					var validation = await AwaitStoryFrameAsync(page, ColdRegisterValidationLink, cancellationToken);
					await AssertSameCanvasDocumentAsync(page, validation, ColdRegisterValidationLink, cancellationToken);
					await AssertNoHeldNoticeAsync(page, validation, cancellationToken);

					await NavigateCatalogLinkAsync(page, RegisterDefaultLink, cancellationToken);
					register = await AwaitStoryFrameAsync(page, RegisterDefaultLink, cancellationToken);
					await AssertSameCanvasDocumentAsync(page, register, RegisterDefaultLink, cancellationToken);
					await AssertNoHeldNoticeAsync(page, register, cancellationToken);
					await AwaitPlaywrightActionAsync(
						page,
						Assertions.Expect(register.Locator(".preview-story-area form")).ToHaveCountAsync(
							1,
							new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
						cancellationToken);
					audit.AssertCheckpoint(
						checkpoint,
						"notice clears in a reused canvas",
						RuntimeCheckpointLaw.PinnedReentry);
				});

			fixture.CurrentState = "<reused canvas: link click>";
			await operation.RunPhaseAsync(
				"An in-canvas link click is held and named",
				BrowserTimeouts.StoryState,
				async cancellationToken =>
				{
					var frame = register ?? throw new BrowserFailure("The Register canvas was never opened.");
					await AwaitPlaywrightActionAsync(
						page,
						frame.Locator(".preview-story-area a[href=\"Account/Login\"]").ClickAsync(
							new() { Timeout = BrowserTimeouts.PlaywrightStoryStateMilliseconds }),
						cancellationToken);
					var held = await AwaitHeldNavigationAsync(
						page, frame, fixture.Origin, "reused-canvas-link", "/Account/Login", null, cancellationToken);
					if (held != "/Account/Login")
						throw new BrowserFailure($"The link notice named {held}; expected /Account/Login.");
					await AssertFrameLawAsync(page, RegisterDefaultLink, audit, cancellationToken);
				});
		}, StoriesBrowserFixture.CreateEvidencePolicy()).WaitAsync(TestContext.Current.CancellationToken);
	}
```

- [ ] **Step 5: Build**

Run: `dotnet build tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj`
Expected: 0 warnings, 0 errors. `App.razor` is not touched yet, so the host has no guard.

- [ ] **Step 6: The red run, case by case**

Run: `dotnet test tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj --no-build -- --explicit only --filter-method "*.A_playground_success_navigation_is_held_in_its_canvas"`

Required result, for **each** of the four cases: a failure whose message is `the canvas left its story for its expected destination …`, naming the full URL: this host's origin followed by that case's own path and query (Register: `/` or `/?path=/custom/scenarios`). The helper compares origin, path and query, so the expected path on another origin, or another origin's `/iframe.html`, reports as unexpected.

- `unexpected destination` → halt condition 2. Do not continue.
- `inconclusive` → read the captured "Rendered story" and "Fields" in the message and the `page.png` under `tests/Hosting.Stories.Tests/**/TestResults/playwright/<test-name>/`. Rendered validation or a server error means the fill or submit is wrong: fix the test's inputs or selectors and rerun. It is not red until the frame is seen leaving. If it cannot be resolved, halt condition 2.

Then run the second test alone: `… --filter-method "*.A_held_notice_clears_when_its_reused_canvas_moves_and_a_link_click_is_held"`. Required: it fails in its first phase with `Case reused-canvas-register: the canvas left its story for its expected destination …`.

- [ ] **Step 7: Record the red run**

Fill in Evidence table 1 at the end of this plan: per case, the observed URL and the failure message's first line.

- [ ] **Step 8: Stage**

`git -C Yggdrasil add tests/Hosting.Stories.Tests/BrowserRuntime/StoriesBrowserRuntimeSmokeTests.cs`
`git -C Glitnir add docs/Bragi/plans/2026-12-09-story-canvas-navigation-guard.md`

---

### Task 5: Wire the layout, and the green run

**Files:**
- Modify: `Yggdrasil/src/Hosting.Stories/Components/App.razor`

- [ ] **Step 1: Pass the layout**

Add `@using Norse.DesignSystem.Stories.Shell` after the existing `@using Norse.DesignSystem.Stories` line, and change the last line to:

```razor
<BlazingStoryApp Assemblies="[typeof(AssemblyMarker).Assembly]" DefaultLayout="typeof(StoryCanvasLayout)"/>
```

`DefaultLayout` is a `Type` passed below the render-mode boundary the wrapper carries, exactly as `Assemblies` is, so nothing is serialized. Do not move `@rendermode`; the comment block above explains why.

- [ ] **Step 2: Green**

Run: `dotnet build tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj`, then
`dotnet test tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj --no-build -- --explicit only --filter-class "*.StoriesBrowserRuntimeSmokeTests"`

Expected: 6 passed (the existing sweep, the four cases, the reused-canvas test), 0 failed.

- The existing sweep passing is the proof that BlazingStory's own pool moves still pass the guard. If it fails with canvases stuck on a previous story, the rule is rejecting a canvas move: capture the target from the failure evidence and fix the rule's test first (Task 1), then the rule.
- `canvas not reused` → halt condition 1.
- A `NavigationLock` fault in the canvas → apply the pre-approved switch (see "Halt conditions") and report it.

- [ ] **Step 3: The ordinary suite**

Run: `dotnet test Yggdrasil.slnx`. Expected: all pass. Explicit tests are skipped here by design.

- [ ] **Step 4: Local timings**

Time two runs of the Stories browser class with a wall clock (`Measure-Command { … }` in PowerShell), same machine, back to back:

1. The existing sweep alone: `… --explicit only --filter-method "*.Released_catalog_renders_every_story_without_recursive_canvas_startup"`
2. The whole class: `… --explicit only --filter-class "*.StoriesBrowserRuntimeSmokeTests"`

Record both and their difference in Evidence table 2. The whole-class figure is a conservative upper bound on the fixture's five-minute aggregate clock (`BrowserTimeouts.Test`, started when the collection fixture is constructed and shared by every test in `StoriesBrowserCollection`): it also contains process start, discovery and teardown, so the real interval is shorter. If the whole class takes more than four minutes locally, measure the interval itself as Task 8 Step 4 describes before concluding anything; a measured interval over four minutes is halt condition 3, before any CI run.

- [ ] **Step 5: Look at it**

From `Yggdrasil/src/Hosting.Stories`: `dotnet run` (the `https` launch profile sets `ASPNETCORE_ENVIRONMENT=Development`). Open Register → Default, submit a made-up email and password, and confirm the notice reads correctly under the story, with a dashed border. Open another story and confirm the notice is gone. This is the one check a test cannot make: that the notice reads as catalog chrome and not as part of the component.

- [ ] **Step 6: Stage**

`git -C Yggdrasil add src/Hosting.Stories/Components/App.razor`
`git -C Glitnir add docs/Bragi/plans/2026-12-09-story-canvas-navigation-guard.md`

---

### Task 6: Yggdrasil's record

**Files:** `Yggdrasil/CLAUDE.md`, `Yggdrasil/README.md`

- [ ] **Step 1: `Yggdrasil/CLAUDE.md`**, the `Hosting.Stories` row of the project table. Replace its "Carries" cell with:

```markdown
The BlazingStory catalog host for Bragi's `DesignSystem.Stories`, Blazor Interactive Server; `App.razor` passes Bragi's `StoryCanvasLayout` as `BlazingStoryApp.DefaultLayout`, the canvas navigation guard that keeps a story on its story; also exposes an MCP endpoint (`AddBlazingStoryMcpServer()`/`MapBlazingStoryMcp()`); published to `ghcr.io/norsearchitecture/hosting/stories`
```

- [ ] **Step 2: `Yggdrasil/README.md`**, the `Hosting.Stories` bullet (line 110). Insert before `, published to`:

```markdown
, handing BlazingStory Bragi's `StoryCanvasLayout` as the canvas layout so a story's own navigation cannot move the preview off its story
```

- [ ] **Step 3: Stage**

`git -C Yggdrasil add CLAUDE.md README.md`

---

## Part C — Ship (human-gated)

Train order: Bragi, then Yggdrasil. The browser-runtime workflow builds with `-p:UseProjectReferences=false`, so Yggdrasil's PR cannot go green until a Bragi package carrying `StoryCanvasLayout` is on the feed.

### Task 7: The Bragi tag and the CPM bump

- [ ] **Step 1 (human):** commit Part A, open the Bragi PR, CI green (coverage gate 90), merge, tag, publish to NuGet. Bragi is at `0.0.17` in Yggdrasil's CPM today.
- [ ] **Step 2:** in `Yggdrasil/Directory.Packages.props`, set `<BragiVersion>` to the version Step 1 published. Stage: `git -C Yggdrasil add Directory.Packages.props`.
- [ ] **Step 3:** prove the package crossing before the PR. From `Yggdrasil`, the released-package commands from `tests/BrowserTesting/README.md`:

```text
dotnet build tests/Hosting.Web.Server.Tests/Hosting.Web.Server.Tests.csproj -c Release -p:UseProjectReferences=false
dotnet build tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj -c Release -p:UseProjectReferences=false
pwsh tests/Hosting.Web.Server.Tests/bin/Release/net11.0/playwright.ps1 install chromium
dotnet test tests/Hosting.Web.Server.Tests/Hosting.Web.Server.Tests.csproj -c Release -p:UseProjectReferences=false --no-build -- --explicit only --filter-class "*.WebServerBrowserRuntimeSmokeTests" "*.LaneCompositionTests"
dotnet test tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj -c Release -p:UseProjectReferences=false --no-build -- --explicit only --filter-class "*.StoriesBrowserRuntimeSmokeTests"
```

Expected: both suites pass. This is also the first run in which Bragi's scoped stylesheet arrives through the package's static web assets and not the workspace; the `border-top-style` assertion is what proves it.

- [ ] **Step 4 (human):** commit Part B with the bump, open the Yggdrasil PR.

### Task 8: The budget, measured in CI

Three ceilings apply, and the nearest one is not in the workflow file:

| Ceiling | Where | Baseline (four successful runs, 2026-12-08 and 2026-12-09) |
|---|---|---|
| Fixture aggregate, 5 min, shared by every test in `StoriesBrowserCollection`; runs from the fixture's construction to the last test's last phase | `tests/BrowserTesting/BrowserHostFixture.cs` (`BrowserTimeouts.Test`) | Never measured. Bounded above by the Stories suite's duration, itself under the step's |
| "Test browser hosts" step, 5 min, both suites in sequence (`Hosting.Web.Server.Tests` first) | `.github/workflows/browser-runtime.yml` | 1m46s to 2m01s |
| Job, 10 min, the hard ratchet for the whole gate | same file, `timeout-minutes: 10` | 3m44s to 4m16s |

- [ ] **Step 1:** read the durations of the Browser Runtime run **for this PR's head commit**, and no other. "The latest run of the workflow" can be another PR's. From `Yggdrasil`, on the PR branch:

```text
gh pr view --json headRefOid --jq .headRefOid
gh run list --workflow browser-runtime.yml --commit <head SHA> --json databaseId,headSha,status,conclusion
gh run view <id> --json headSha,jobs --jq '.headSha, (.jobs[] | "\(.name) \(.startedAt) \(.completedAt)", (.steps[] | select(.name=="Test browser hosts") | "step \(.startedAt) \(.completedAt)"))'
gh run view <id> --log | grep -E "Hosting\.(Web\.Server|Stories)\.Tests|Test run summary|duration"
```

Before reading any number: the run's `status` is `completed`, and the `headSha` the third command prints equals the PR's `headRefOid`. If the PR has moved since, take the run for the new head. If the list is empty, the run has not started; wait, do not fall back to another run. Record the SHA and the run id in Evidence table 3.

The fourth command is for the two suites' own reported durations. If the log does not print the Stories suite's plainly, use the step duration minus the Web Server suite's reported duration.

- [ ] **Step 2:** fill in Evidence table 3.

Label the Stories figure for what it is: **a conservative upper bound on the fixture interval, not a measurement of it.** The fixture's clock runs from the collection fixture's construction to the end of the last test's last phase. The suite duration (and step-minus-Web-Server even more so) also contains process start, test discovery, host and browser teardown, and the gap between the two commands. The real interval is shorter.

- [ ] **Step 3:** apply the spec's rule (§4, "CI budget").
  - Every margin at least one minute → done.
  - **Step** short, job has room → raise the step's `timeout-minutes` in this PR, by no more than leaves the job a one-minute margin. Report the new number.
  - **Step** short, job does not have room → a longer step timeout buys nothing. Halt condition 3: the job cap is Buvy's ruling.
  - **Fixture bound** leaves less than a minute → this is not yet a finding. Measure the fixture interval itself (Step 4) before any test is made cheaper.

- [ ] **Step 4 (only if the fixture bound leaves less than a minute): measure the fixture interval.**

The interval is the first Stories browser test's start to the last one's finish: the collection runs serially (`DisableParallelization`), and the fixture is constructed as its first test starts. Get per-test start times and durations from the runner's own report. Run `dotnet test tests/Hosting.Stories.Tests/Hosting.Stories.Tests.csproj -c Release -p:UseProjectReferences=false --no-build -- --help` once to read the exact report option (xUnit v3's own XML report is the expected one); do not guess the flag.

  1. Take a local reading with Task 7 Step 3's Stories command plus that report option. Record it in table 3 as a local reading.
  2. A local reading is not CI's. The workflow emits no per-test report today, so a CI reading needs a one-run edit to the workflow's Stories command. That edit is not this plan's to make unasked: report the CI bound and the local reading, and ask.
  3. Only a **measured** CI interval with less than a minute to spare calls for cheaper tests (fewer cold loads: fold the four cases into one evidence run that opens each story through the sidebar). The clock itself, `BrowserTimeouts.Test`, is shared with the Web Server suite and is not this change's to move. Halt condition 3: report and wait.

- [ ] **Step 5:** stage the plan with its evidence: `git -C Glitnir add docs/Bragi/plans/2026-12-09-story-canvas-navigation-guard.md`.

---

## Evidence

Filled in during execution. An empty cell at the end of the work is an unfinished task.

**Table 1 — the red run (Task 4, before `DefaultLayout` is set).** Valid only when the frame is observed leaving for the case's own destination.

| Case | Expected destination (on the host's own origin) | Observed URL, in full | Failure message, first line |
|---|---|---|---|
| register | `/` or `/?path=/custom/scenarios` | `http://127.0.0.1:63948/` | `Case register: the canvas left its story for its expected destination http://127.0.0.1:63948/.` |
| forgot-password | `/Account/ForgotPasswordConfirmation` | `http://127.0.0.1:63948/Account/ForgotPasswordConfirmation` | `Case forgot-password: the canvas left its story for its expected destination http://127.0.0.1:63948/Account/ForgotPasswordConfirmation.` |
| reset-password | `/Account/ResetPasswordConfirmation` | `http://127.0.0.1:63948/Account/ResetPasswordConfirmation` | `Case reset-password: the canvas left its story for its expected destination http://127.0.0.1:63948/Account/ResetPasswordConfirmation.` |
| rename-passkey | `/Account/Manage/Passkeys?status=passkey-updated` | `http://127.0.0.1:63948/Account/Manage/Passkeys?status=passkey-updated` | `Case rename-passkey: the canvas left its story for its expected destination http://127.0.0.1:63948/Account/Manage/Passkeys?status=passkey-updated.` |
| reused canvas, first phase | `/` or `/?path=/custom/scenarios` | `http://127.0.0.1:62342/` | `Case reused-canvas-register: the canvas left its story for its expected destination http://127.0.0.1:62342/.` |

Red run of 2026-12-09, workspace crossing, Debug, Chromium 159, `App.razor` untouched. The four cases ran in one process (one host, port 63948; 4 failed of 4), the reused-canvas test in a second (port 62342; 1 failed of 1, in its first phase). Each message is the `BrowserFailure` text the runner printed. In both Register observations the frame was read on `/`; each run's `frames.log` shows the canvas moving on to `/?path=/custom/scenarios` straight after.

**Table 2 — local timings (Task 5, workspace crossing, Debug).**

| Run | Wall time |
|---|---|
| Existing sweep alone | 1m 49.5s (109.5 s; 1 passed) |
| Whole `StoriesBrowserRuntimeSmokeTests` class | 2m 02.6s (122.6 s; 6 passed) |
| Added by this change | 13.1 s |

Timings of 2026-12-09, `Measure-Command` around each `dotnet test … --no-build` command, back to back on one machine, Chromium 159, `DefaultLayout` wired. The whole-class figure is an upper bound on the fixture's five-minute aggregate clock, not a measurement of it: it also contains process start, discovery and teardown. It leaves about 2m 57s under that clock. The class was run three times in all (6 passed each time; the runner reported 2m 01s, 2m 02s and 2m 04s). The third run used `--output Detailed`, and the runner printed per-test durations: the sweep 1m 47.6s, the four cases 2.4 s to 4.1 s each (the first to run carries the 4.1 s), the reused-canvas test 4.5 s.

**Table 3 — CI (Task 8, released packages, Release).** Every figure comes from the one run named here.

PR: Yggdrasil #318. PR head SHA: `c7b1c4e5fd2e8db602931165a6ec3753a061a8f6`. Run id: 48301547548 (`pull_request` event, completed, success). `headSha` of the run equals the PR head: yes.

| Ceiling | Limit | Figure | What the figure is | Headroom | Action |
|---|---|---|---|---|---|
| "Test browser hosts" step (both suites) | 5 min | 2m 16s | measured | 2m 44s | none |
| Job | 10 min | 4m 40s | measured | 5m 20s | none |
| Fixture aggregate: Stories suite duration | 5 min | 2m 00.6s | upper bound on the fixture interval | at least 2m 59s | none |
| Fixture aggregate: interval, local reading | 5 min | not taken | the bound leaves more than a minute | | |
| Fixture aggregate: interval, CI reading | 5 min | not taken | the bound leaves more than a minute | | |

Read 2026-12-09 from the run's step timestamps and the runner's own summaries. The step ran 12:28:33Z to 12:30:49Z and the job 12:26:11Z to 12:30:51Z. `Hosting.Web.Server.Tests` reported 13.7 s (6 total, 2 passed, 4 skipped, 0 failed); `Hosting.Stories.Tests` reported 2m 00.6s (6 passed, 0 failed, 0 skipped). This was the first run against the published Bragi 0.0.18 package, so it is also the released-package proof of the scoped-style assertion. Against the pre-change baseline the step grew from 1m46s–2m01s to 2m16s and the job from 3m44s–4m16s to 4m40s. Every margin is over a minute: no timeout was raised and no test was made cheaper.

## Self-check against the spec

| Spec section | Where this plan delivers it |
|---|---|
| §2.1 layout through `DefaultLayout`; lock only when interactive | Task 2 (layout, static-render fact), Task 5 |
| §2.2 the rule: scheme, host, effective port, path | Task 1 |
| §2.3 the notice contract, placement, clearing, skin | Task 2 (hook, role, text, clear, replace), Task 4 (outside the story area, scoped style) |
| §2.4 covered and not covered | Task 4 (link click), Task 3 (KNOWN-ISSUES "Still open") |
| §2.5 nothing else changes | Task 2 Step 5 (existing facts unchanged) |
| §4 unit facts 1 to 3 | Tasks 1 and 2 |
| §4 browser facts 4 to 6, red on the expected destination, reused canvas | Task 4, Task 5 |
| §4 CI budget, three ceilings | Task 5 Step 4, Task 8 |
| §5 rollout | Part C |
| §6 documents | Task 3, Task 6 |
