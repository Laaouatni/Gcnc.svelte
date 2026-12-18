# Gcnc.svelte

> # ⚠️ June 23: 
> I got to a situation 
> <wbr> where I think I need to refactor the code 
> <wbr> so that it is better 
> <wbr> and so it becomes easy to work with. 
> <br> My idea now is to make it a library based on a global JSON... 
> <wbr> it is so much better than the code in this repo.
> 
> I won't focus anymore on the UI/Design 
> <wbr> but in real logic to make this work 
> <br> (since from experience from this repo, 
> <wbr> I used a lot of time in styling than coding the logic it self).
> <br> Once everything will work, then I will make it stylable (with some simple tailwind classes)
>
> New code here: 
> <wbr> https://github.com/Laaouatni/gcode-library-refactoring 
> <wbr> (still in development, 
> <wbr> don't use it, 
> <wbr> unless you see the main branch with real code, 
> <wbr> not only the readme and licence...)

-----

> **Archived learning project — not a finished application. Do not use it to create or run CNC programs.**

Gcnc.svelte began as an idea for expressing CNC milling G-code through a more visual, component-based interface, inspired by the separation between HTML and CSS/Tailwind. The application never reached that goal. The most meaningful result is the Svelte learning captured in its archived implementation: animated route changes, a multi-page popup flow, pagination built around SvelteKit routes, shared state, and reusable UI components.

The original README linked a [historical deployment](https://gcnc.netlify.app). It is included as project history only; it has not been verified as a working or current application.

## Important branch note

The default `main` branch contains this README, not the application source. The historical prototype is on the archived [`development` branch](https://github.com/Laaouatni/Gcnc.svelte/tree/development). It is an experiment and should not be mistaken for a supported release.

The original project note explains why development stopped here: after spending substantial time on the interface, I decided the core logic needed a different structure. The later direction was a JSON-based library, in the separate [`gcode-library-refactoring` repository](https://github.com/Laaouatni/gcode-library-refactoring). That repository is a separate project, not code included in this one.

## What the prototype contains

The archived SvelteKit app is organized around a few demonstration areas:

- **Tool inventory:** renders a list of sample milling tools from fake development data, lets one tool be activated, and provides UI for adding tools through a popup. The displayed tool records include properties such as diameter, number of teeth, spindle speed, feed per tooth, coolant and rotation direction.
- **Popup step flow:** opens a modal with several routed example pages. The pages are placeholders rather than a completed tool-creation form.
- **G-code-style components:** `G0` and `G1` components display a command prefix alongside X/Y/Z parameter values. This is presentation work; the code does not generate, validate or execute a CNC program.
- **Machine data demo:** exposes a small derived Svelte store combining the tool list as machine data. The machine route displays this data as formatted JSON.
- **Reusable UI experiments:** includes buttons, cards, icons, tooltips, navigation, popup behavior and responsive layout components.

This is not a CNC workflow. There is no finished machining logic, G-code export, controller integration, toolpath simulation or safety validation. The tool data is sample data and must not be used to make machining decisions.

## What I learned: animation and paginated routes

The most substantial learning thread is the page and popup navigation:

- **Animating route changes:** the `/devDemo` layout observes SvelteKit's `navigating` store and keys the rendered content to navigation state. A custom transition chooses a `fly` transition for ordinary destinations and a `scale` transition for destinations under the `steps` route. The animation uses the navigation panel's measured width and an easing curve to move the page into place.
- **Animating a popup:** the popup backdrop uses a `fade` transition and the dialog uses `scale`. It can close from its button, the Escape key or a click on the backdrop. Closing it navigates back to the tools page.
- **Building pagination from route files:** `GuiPagination` receives `import.meta.glob("./steps/*/+page.svelte")`, derives page links from the matching route files and renders navigation items. A helper adjusts the discovered paths relative to the current route. This connected filesystem-based routing to a reusable pagination component.
- **Keeping shared state outside changing pages:** the popup and tool list use module-level Svelte writable stores, while the popup itself is hosted by the `addTool` layout around the nested route slot. Navigating among child step routes therefore does not require the shared popup/tool stores to live inside each page. This demonstrates the structure for keeping shared state available across a page flow; the placeholder steps do not implement a real form whose entered values are persisted.
- **Learning through debugging and refactoring:** the commit history records experiments with nested pages, reversions, route transition bugs, a switch from a page component to a layout for the tools area, and a later fix for pagination route generation. These iterations are central to what the project taught me.

Other useful practice in the source includes Svelte stores and derived stores, TypeScript data models, component composition, `import.meta.glob`, SvelteKit aliases and routes, SVG/PNG icon imports, popup dismissal behavior, and adding component usage notes.

## Technology

The archived app uses SvelteKit, Svelte, TypeScript, Tailwind CSS and pnpm. Its dependency manifest also includes Floating UI and the SvelteKit PWA plugin; their presence in the project does not mean a tooltip system or a complete PWA was finished.

## Run the historical prototype

The application source is on [`development`](https://github.com/Laaouatni/Gcnc.svelte/tree/development), under `gcnc/`. If you want to inspect or experiment with that archived code, switch to that branch and run:

```bash
cd gcnc
pnpm install
pnpm dev
```

The dependencies are from an old SvelteKit/Svelte generation. Installation or development may require adapting the environment; this repository is archived and receives no compatibility guarantee.

## Commit history in context

The development branch contains the application work from March to April 2023. Read the commits as a learning diary, not a feature-complete release:

1. **Initial interface and data experiments (March 17–26):** Started the SvelteKit/Tailwind/TypeScript app, sketched G0/G1 displays, modeled tool data and stores, and introduced routes and the first tool activation behavior.
2. **Navigation and reusable UI (March 26–April 8):** Built the tool inventory, navigation, buttons, icons, tooltips and popup. The history includes incremental styling, component restructuring and popup dismissal with Escape and outside clicks.
3. **Route animation and popup pagination (April 9–12):** Worked through Git/branch recovery and nested-route experiments, then moved persistent UI into layouts. Added route transitions, resolved a transition issue, and implemented a popup pagination component based on discovered step routes. This is the project's clearest technical milestone and strongest learning outcome.
4. **Polishing experiments and PWA attempt (April 16–29):** Continued small fixes and type naming changes, then began trying to add PWA support. The final development commit records an attempt, not a completed PWA.
5. **Refactor direction (June 23, in the preserved README note):** Concluded that the original UI-heavy structure was not the right foundation for the core logic and pointed toward a JSON-based library in a separate repository.

The old README's warning that the application was incomplete remains accurate. The branch and history add important context: the project is archived, its application code is not on `main`, and its lasting value is the practical work on Svelte animations, routed pagination and state boundaries—not a working CNC application.
