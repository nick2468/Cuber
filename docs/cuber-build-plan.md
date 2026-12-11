# Cuber - build plan

Version 1. Written 2026-09-11. Status: **Active**, phases 0 to 5 built and passed
their gates (0 on 2026-09-11, 1 to 5 on 2026-09-12), version 1.0.0. Nick solved a
real cube by following the screen on 2026-09-12, and installed, solved and
uninstalled the built app the same day. Version 1.0.0 is accepted. Phase 6, the
iPad app, is built at version 1.1.0 and passed gate 6 for the build; box 6.6, the
iPad itself, is Nick's and needs the site published first (`docs/cuber-deploy.md`).
**The current version is 1.1.1**, which fixes the layer turn's pivot: the notes
after phase 6's say what was wrong and how it was measured.

Read [the specification](cuber-spec.md) first. It says what the app does. This
document says what gets built, in what order, and how we know each part is finished.
Where the two disagree, the specification wins.

## How to use this document

Tick a box in the same sitting the item lands with green tests. A box is not ticked
because the code exists. It is ticked because the tests are green and the thing works
on screen. Review corrects any tick that does not survive scrutiny.

Each phase ends with something you can look at. No phase ends with "the groundwork is
laid". Each phase ends with one commit at least, on `main`.

## Rules for the builder

You are an Opus session in `C:\Users\nick2\Code\Cuber`. These rules bind for every
phase.

1. **Work on `main`, in this folder, and never push.** There is no worktree. Nick
   pushes.
2. **Never change anything under `../London`, `../games/SimpleChess` or `../games/Conquest`.** You
   read them and copy from them. If a copied file has a fault, fix the copy and record
   the fault in the phase notes so the orchestrator can carry it back.
3. **Ask Nick rather than guess.** When the specification and this plan do not say
   what to do, and the choice would change what a person sees or how the app behaves,
   stop and ask. Record the question and the answer in the phase notes. Small matters
   of code shape you decide yourself; say what you decided and why.
4. **Stop on a contradiction.** If the specification, this plan and the copied code
   cannot all be right, stop that item, write down the contradiction under the phase's
   notes, and carry on with the items that do not depend on it.
5. **Copy per C16.** A file this app does not change is byte-identical to its origin,
   plus one `Origin:` line at the top of its header comment. An adapted file says
   `Origin: ... adapted: <what changed>`. Comments in adapted files describe this app,
   not chess.
6. **Code quality from the first line** (spec 13.3). One home for every repeated
   snippet the moment it appears twice. `main.tsx` stays free of harness code. Close
   every phase with a reuse and duplication review of the new code and refactor on the
   spot, before the phase commit. Say in the phase notes what the review found, even
   when it found nothing.
7. **Look at what a person can see** (spec 15). Every UI-affecting phase drives the
   app in the pane, screenshots the scenes, and records the layout probe's output in
   its notes. Watch `scrollWidth` against `innerWidth`: a page that scrolls sideways is
   a regression, whatever else went right.
   **No screenshot files are required** (ruled at Simple Chess's gate 0, carried here
   at Cuber's gate 0). The pane's screenshot is looked at by the session and writes no
   file; the phase notes say what was seen and give the measured numbers. Never start
   a headless browser on this machine to make one: Edge signed a scratch profile into
   Nick's account when Simple Chess tried. The only screenshot file in this project is
   `packaged-eval.mjs --shot` against the Tauri window in phase 5, which has its own
   WebView2 profile.
8. **Tests with the code.** `npx vitest run` green and `tsc -b` clean before every
   commit. A regression test is shown red before its fix. No snapshots, no fake
   timers, no worker in the DOM suite (`docs/testing.md`).
9. **Words** (spec 3). One name for one thing. "The top face", never "the up face"
   on screen. No em dashes under `src/`. Australian English.
10. **Commits.** Short imperative subject line, a body that says why. End every
    message with `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>` (name the
    model you actually are). PowerShell 5.1 mangles some multi-line messages: write
    the message to a scratch file and use `git commit -F` when in doubt.
11. **The dev server.** `npm run dev` serves on 5190 with `--strictPort`, so a clash
    fails loudly. Before any live check, confirm the served page is this folder's
    code: the version in the header is the one in `package.json`.
12. **Nick's own files are not yours.** Do not list, read or report anything under
    his user profile except what a step names. Clear the pane's storage after a drive
    that wrote to it.
13. **The solver is the library's, the validator is ours** (spec C5, C6). Never write
    a second face-turn implementation. Never let an unvalidated cube reach the
    library.

## Standing discipline, every phase

1. Write the phase's tests with the code.
2. Close with the reuse and duplication review, refactor, then commit.
3. Screenshot every UI-affecting change in the same phase, record the probe.
4. Tick boxes as items land. Write the phase notes: what was measured, what was
   decided, what was asked, what is left.

---

## Phase 0 - the scaffold

**Goal: `npm run dev` opens a page titled Cuber with the version and the theme
toggle, `npx vitest run` is green, `npm run build` produces `dist/`.**

Read first: `../games/SimpleChess/docs/simple-chess-build-plan.md` phase 0 (the same
scaffold, done a day earlier: if it has been built, copy from `../games/SimpleChess`
instead of from `../London` where the two differ, and say which you used);
`../London/package.json`, `vite.config.ts`, the three `tsconfig*.json`,
`.oxlintrc.json`, `.gitignore`, `index.html`, `src/main.tsx`, `src/index.css`,
`src/globals.d.ts`, `src/version.test.ts`, `src/ui/theme.ts`, `src/ui/app.css`,
`docs/testing.md`; `../games/Conquest/index.html`, `.node-version`, `.vscode/`.

- [x] 0.1 `git init`. `package.json`: name `cuber`, version `0.1.0`, `"type":
      "module"`, description "Solves a Rubik's Cube from its colours". Scripts:
      `dev` = `vite --port 5190 --strictPort`, `build` = `tsc -b && vite build`,
      `preview` = `vite preview --port 5191 --strictPort`, `test` = `vitest run`,
      `test:watch` = `vitest`, `lint` = `oxlint`, `tauri` = `tauri`. Dependencies:
      `react`, `react-dom`, `@tauri-apps/api` at the trainer's versions. Dev
      dependencies: the trainer's list. Pin the four testing-library and jsdom
      versions exactly, as the trainer does.
- [x] 0.2 `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json`: the trainer's,
      identical, plus `src/solver/vendor` excluded from `checkJs` if the trainer's
      config checks JavaScript (it may not; then nothing to add). `.oxlintrc.json`
      identical plus an ignore for `src/solver/vendor/**`. `.node-version` =
      `22.12.0`.
- [x] 0.3 `vite.config.ts`: the trainer's `define` for `__APP_VERSION__`, the server
      port from `PORT` or 5190 with `strictPort`, the two vitest projects (`string` in
      node for `src/**/*.test.ts`, `dom` in jsdom for `src/**/*.dom.test.tsx` with
      `src/test/dom-setup.ts`). No PWA plugin (phase 6).
- [x] 0.4 `.gitignore`: the trainer's (`node_modules/`, `dist/`, `src-tauri/target/`,
      `src-tauri/gen/`, caches, editor files, logs) plus Conquest's `dev-dist/`.
      `.vscode/extensions.json` and `settings.json` from Conquest, committed.
- [x] 0.5 `.claude/launch.json` with `cuber-dev` (`npm run dev`, port 5190) and
      `cuber-preview` (`npm run preview`, port 5191), in Conquest's shape with the
      `--prefix` flag pointing at this folder.
- [x] 0.6 `index.html`: Conquest's head (lang `en-AU`, viewport with
      `viewport-fit=cover`, theme-color `#16181c`, the two `mobile-web-app-capable`
      metas, the apple-touch-icon and favicon links) with the title Cuber. The icon
      files arrive in phase 5 and 6; the links may point at files not there yet.
- [x] 0.7 `src/main.tsx` identical, `src/index.css` identical, `src/globals.d.ts`
      identical, `src/ui/theme.ts` identical but for the key `cuber.theme`,
      `src/ui/app.css` cut to `.app`, `.app-header`, `.app-version`, `.nav-link`,
      `.theme-toggle`, `button`, `button:disabled` and the `@media (min-width: 900px)
      and (min-height: 700px)` block.
- [x] 0.8 `src/ui/App.tsx`: the header (name, version, theme toggle) and an empty
      `<main>`. No provider yet.
- [x] 0.9 `src/version.test.ts`: the trainer's. The two Tauri files do not exist
      until phase 5, so the two tests that read them are written now and marked
      `it.skip` with a comment naming phase 5, which unskips them.
- [x] 0.10 `src/test/dom-setup.ts` identical. `src/test/dom.tsx` with `renderApp`
      only, adapted to this app's provider as it arrives.
- [x] 0.11 `docs/testing.md`: the trainer's, adapted. Drop the content checkers and
      the board stub. Keep the two kinds, what is faked and why (the solver, from
      phase 3), and the rules, with the one slow solver test named as the exception.
- [x] 0.12 One DOM test: the header shows "Cuber" and the version, and the theme
      toggle flips `data-theme` on the root and writes `cuber.theme`.
- [x] 0.13 `README.md`: what the app is, the two ways to run it, the documents.
- [x] 0.14 `npm run dev`, `npx vitest run`, `tsc -b`, `npm run build` all work.

**Done when:** the dev page shows the header in both themes, the suite is green, and
`dist/` exists. Screenshot the header in both themes at 800 by 1000.

---

## Phase 1 - the model, the validator and the solver

**Goal: every pure module the app needs is in place and tested, the vendored solver
runs, and nothing has changed on screen.**

Read first: spec 6 and 7 in full; `../London/src/ui/prefs.ts` (the four helpers);
`../games/Conquest/src/ui/remembered-setup.ts` and its test (checking a stored value on
the way back). Get cubejs 1.3.2 with `npm pack cubejs@1.3.2` into a scratch folder
outside the repository (do not `npm install` it), and read `lib/cube.js` lines 1 to
120 (the tables), `fromString`, `asString`, `move`, `isSolved`, and `lib/solve.js`
`initSolver` and `solve`.

- [x] 1.1 `src/model/colours.ts`: `Colour` = the six names, `COLOURS` in the
      picker's order (red, green, yellow, white, blue, orange), `hexOf(colour)` per
      spec 4.3, `Face` = `U R F D L B`, `FACES` in the library's order, `faceWord`
      ("the top face" and the rest), `opposite(face)`. `Scheme` = a map from face
      to colour, `standardScheme()`, `schemeFrom(centres)` returning null when two
      centres share a colour.
- [x] 1.2 `src/model/cube.ts`: `Cube` = an array of 54 `Colour | null`. `blank()`
      (48 nulls, the standard centres), `solved(scheme)`, `paint(cube, index,
      colour | null)` returning a new array, `counts(cube)` per colour, `filled(cube)`
      as a number, `isComplete`. `CENTRES` = `[4, 13, 22, 31, 40, 49]`.
- [x] 1.3 `src/model/geometry.ts`: `indexOf(face, row, column)`, `placeOf(index)`
      returning `{ face, row, column }`, `positionOf(index)` returning `{ x, y, z }`
      from the table in spec 6.1, and the inverse `stickersAt(x, y, z)` returning
      the indices of that cubie's outside stickers. `CORNERS` (8) and `EDGES` (12)
      as arrays of facelet indices in the library's clockwise order, exactly the
      table in spec 6.1, with the piece names as comments. (Built with the names
      as data, `{ name, stickers }`: the validator reads a piece's solved colours
      from its name. See the phase 1 notes.) Tests: C19 item 1
      (the geometry's three stickers at (1, 1, 1) are the URF entry, and so on for
      all 20 pieces); `positionOf` and `stickersAt` are inverses for all 54.
- [x] 1.4 `src/model/facelets.ts`: `toFacelets(cube)` returning the 54-letter string
      or null (a blank sticker or a bad scheme), `fromFacelets(letters, scheme)`.
      Test: round trip on `solved(standardScheme())` and on a hand-made cube.
- [x] 1.5 `src/solver/vendor/`: `cube.js` and `solve.js` from the scratch package with
      the two edits of spec C5 and an `Origin:` line each; `LICENSE` copied;
      `cube.d.ts` with the seven members named in C5. Test (C19 item 8): the one
      slow test, `initSolver`, solve the fixed scramble of spec 15.1 and one random
      cube, apply each solution with `move`, assert `isSolved()`. Record the init
      time in the notes. **If the vendored files do not load under vitest or Vite,
      stop and report**: the fallback is `npm install cubejs` with Vite's CommonJS
      interop, but that is a spec change (C5) and is the orchestrator's call.
- [x] 1.6 `src/model/moves.ts`: `Move` = the eighteen strings, `MOVES`,
      `inverse(move)`, `applyMove(cube, move)` through `Cube.fromString(...).move
      (move).asString()` and `fromFacelets`, `applyMoves(cube, moves)`. Test: C19
      item 4; and `applyMoves(solved, scramble)` equals `Cube.fromString(solved
      letters).move(scramble).asString()` converted back (the library as oracle).
- [x] 1.7 `src/model/validate.ts`: `checkPartial(cube)` and `validate(cube)` per spec
      6.4, returning `{ ok: true, facelets }` or `{ ok: false, message, stickers }`
      where `stickers` is the indices to outline. The piece tables come from
      `geometry.ts`. Tests: C19 items 2 and 3. For item 3 build each failing cube
      from `solved()` by hand and assert the exact sentence. The two property tests
      use `Cube.random().asString()` from the vendored library (no `initSolver`
      needed for that).
- [x] 1.8 `src/model/notation.ts`: `moveSentence(move)` per spec 8. Test: C19 item 5.
- [x] 1.9 `src/model/views.ts`: `View` = `near | far`, `viewFaces(view)` returning
      the three faces at the top, front-left and front-right slots, and
      `VIEW_MOVEMENTS` = the two movements of spec C2 with their forward and reverse
      sentences (spec 5.2), as data. Test: C19 item 6.
- [x] 1.10 `src/model/cube-text.ts`: `toText(cube)` (54 characters, `wyrobg-`) and
      `fromText(text)` returning the cube or null for anything else. Test: C19 item 7.
- [x] 1.11 `src/solver/solver.ts`: `createSolver()` per spec 7.2 with the worker
      started through `new Worker(new URL('./worker.ts', import.meta.url), { type:
      'module' })`; `src/solver/worker.ts`. `src/test/fake-solver.ts`: answers
      `ready` at once and `solve` with a fixed list (the inverse of the spec's fixed
      scramble, reversed, so the scrambled scene's fake solution really solves it).
      String test of the adapter's message handling with a hand-made fake worker
      object (no real `Worker`).
- [x] 1.12 `src/storage/prefs.ts`: the trainer's `read`, `write`, `readOneOf`,
      `useRemembered` (identical text, origin line) and two hooks: `useSpeed`
      (`slow | normal | fast`, default `normal`) and `useRememberedCube` (reads with
      `fromText`, writes with `toText`). `src/storage/paths.ts`: `isDesktop` and
      `LOCAL_FOLDER = 'Cuber Data'` only.
- [x] 1.13 Reuse review: nothing in `src/model` or `src/solver` imports React or
      touches `window` or `document` (the worker in `solver.ts` is the one exception).
      Say so in the notes.

**Done when:** the suite is green with every string test of C19 items 1 to 8 present,
under twenty seconds. No screenshot: nothing changed on screen.

---

## Phase 2 - the cube on screen, and entering the colours

**Goal: the drawing's screen, minus the box. A person can paint all 54 stickers in
both views, see the counts and the validation sentences, reset, and find the cube
still there after a reload.**

Read first: spec 4, 5 and 6.4; `../games/Conquest/src/ui/styles.css` (safe-area padding
on `.board-page`, the 900 px breakpoint, `touch-action: manipulation`);
`../London/src/ui/Play.tsx` for the button row styles. (Version 1 of this plan
named Conquest's `taps.ts` as a long-press helper. It is not one: it decides what
a tap means in that game. Corrected at gate 1. The long-press helper is this app's
own, box 2.3.)

- [x] 2.1 `src/ui/cube-context.tsx`: the provider. State: `cube`, `view`, `selected`
      (the picker colour), `problem` (from `checkPartial`), `viewChanging`
      (`null` or the movement in progress). Actions: `paint(index, colour | null)`
      (the one home for painting; refuses a tenth of a colour; runs `checkPartial`;
      writes storage), `select(colour)`, `reset()`, `changeView()`. Options:
      `durations` (the view movement and pause, and later the turn, in ms; tests
      pass zeros), `createSolver` (phase 3). The remembered cube is read once on
      mount through `useRememberedCube`.
- [x] 2.2 `src/ui/Scene.tsx` and `scene.css`: `.scene` (square, `perspective: 1200px`)
      holding `.cube` (`transform-style: preserve-3d`) holding 26 `.cubie` elements
      positioned by `translate3d` from `positionOf`, each holding its outside
      `.sticker` elements rotated on to their faces with `data-sticker="<index>"`
      and `data-face`. The cubie size from `fit.ts` (2.4). The near view transform
      is about `rotateX(-28deg) rotateY(-38deg)`; the far view is the near view with
      the two movements of C2 applied, and the builder finds the exact rotation
      whose three visible centres are Down, Left and Back (check in the pane: yellow
      on top, orange front-left, blue front-right with the standard scheme).
      Stickers use `hexOf`; a blank sticker is the body colour with a dotted
      border; a sticker in `problem.stickers` has a red outline.
- [x] 2.3 `src/ui/Sticker.tsx`: left click paints with `selected`; `contextmenu`
      opens `ColourMenu` at the pointer; a pointer held 500 ms without moving more
      than 8 px opens the same menu (`src/ui/long-press.ts`, a small pure state
      machine fed explicit times, string-tested without fake timers).
      `src/ui/ColourMenu.tsx`: six swatches and
      "Clear", closes on choice, Escape or outside click; greyed swatches for
      used-up colours; one component for both openers.
- [x] 2.4 `src/ui/fit.ts`: `sceneSize(viewportWidth, viewportHeight)` per spec 4.1
      with the numbers it subtracts as named constants beside the layout numbers
      they come from; `cubieSize(sceneSize)` = floor(scene / 3.67). A hook
      `useSceneSize()` re-measures on resize and orientation change. String test
      with the three viewports of spec 15.2: 440, 440, about 300; never under 280.
- [x] 2.5 `src/ui/Picker.tsx`: the bordered box, "Colours", six swatches in the
      drawing's order with the count `n/9`, a ring on the selected, greyed at nine.
- [x] 2.6 The view change (spec 5.2): `changeView` runs the two movements one after
      the other, each a transition of the `.cube` transform over the movement
      duration, with the pause between, setting the status line's sentence for
      each, then the "Check the centres" sentence for two seconds. The button under
      the scene reads "Show the other side" or "Show the first side" and is
      disabled while `viewChanging`. Stickers ignore clicks while it plays.
- [x] 2.7 `src/ui/StatusLine.tsx`: the fill-in count, the problem sentence, the view
      sentences, "Ready. Press Solve." (spec 4). `src/ui/HeaderButtons.tsx`: Reset
      cube with its two-press guard (spec 5.4); Solve and Hint present and disabled
      until phase 3.
- [x] 2.8 `src/ui/Screen.tsx`: the column of spec 4 without the box (a placeholder
      `.box` of the minimum height saying "Press Solve and the steps appear here.").
      `App.tsx` wraps `<Screen />` in the provider. Safe-area padding, the narrow
      rules, buttons at least 36 px, `touch-action: manipulation` on the scene.
- [x] 2.9 DOM tests (C19 items 9, 10, 14, 15 for the cube, 16): stickers found by
      `[data-sticker]`; the right-click menu through `user-event`'s `pointer` with
      `{ keys: '[MouseRight]' }`; the long press is a string-tested function, not a
      DOM test; the view test reads `data-face` of the three centre stickers whose
      cubies are at the slots (or `viewFaces` through a `data-view` attribute on
      `.cube`), with the durations at 0.
- [x] 2.10 Drive in the pane: paint a full valid cube from a real scramble (apply
      the spec's fixed scramble on a physical cube, or read the `scrambled` scene
      once phase 4 exists; until then paint by hand), watch the counts, make a
      mirrored corner and see the outline and the sentence, fix it and see "Ready".
      Play the view change and confirm the far view's centres. Screenshots at 800
      by 1000 in both themes and both views. Record the probe.
- [x] 2.11 Reuse review and commit.

**Done when:** a complete valid cube can be entered in the pane and survives a reload,
and every validation sentence of spec 6.4 rules 2 to 5 has been seen on screen.

---

## Phase 3 - Solve, Hint, the box and the animation

**Goal: the whole drawing works. Solve writes the steps, the controls step and play,
the cube turns with each move, and Hint gives one move at a time.**

Read first: spec 7, 8 and 9; `../London/src/ui/play-context.tsx` (`createEngine`
injected, the `finally` discipline, why the value is not memoised); `../London/src/ui/
Study.tsx` (the auto-step effect and its speed, `STEP_MS`, and the phase 45 step
speed); `../London/src/ui/prefs.ts` `useStepMs`.

- [x] 3.1 The provider grows: `solver` (from `createSolver`, `fakeSolver` in tests),
      `solverReady`, `solution` (`null` or `{ moves, revealed }`), `step`, `playing`,
      `turning` (`null` or the move animating). Actions: `solve()` (validate, send,
      set `revealed` to all), `hint()` (solve if needed, reveal one more, step
      forward), `stepForward()`, `stepBack()`, `jumpToStart()`, `jumpToEnd()`,
      `play()`, `pause()`, `setSpeed()`. `paint` during a solution clears it (C12).
      Every step applies `applyMove` (or its inverse) to `cube` after the turn
      duration, then writes storage.
- [x] 3.2 The animation (spec 9.4) in `Scene.tsx`: while `turning`, the nine cubies of
      that layer are turned by a web animation (`element.animate`, two keyframes
      with the same function list, `fill: 'forwards'`) of the turn duration with
      `ease-in-out`; when the provider applies the move and clears `turning`, the
      animations are cancelled and the cubies are drawn from the new model with no
      rotation. Not a CSS transition: a transition would animate the snap back to
      zero when the move commits, and it interpolates a half turn by matrix, which
      is ambiguous (aligned with the phase 3 chip at gate 2). The provider owns the
      timer (one `setTimeout` of the turn duration; no animation event is relied
      on). Check every face's direction in the pane: a wrong sign shows as a jump
      at the end of the turn. Record "R clockwise from the right, no jump" and the
      other five in the notes.
- [x] 3.3 `src/ui/Box.tsx` and `box.css`: the control row (five buttons with
      accessible names "Jump to start", "Step back", "Play", "Pause", "Step forward",
      "Jump to end"; the speed radios), the holding line, the moves with the letter
      in a fixed-width chip and the sentence from `moveSentence`, the current step
      marked with `--mark`, the list scrolled to keep the current row in view, "Done.
      Your cube is solved." after the last step, "Working it out..." while waiting,
      and the Hint form ("Hint 1: ...") when `revealed` is less than the count.
      Keyboard: left and right arrows step, space plays or pauses, ignored while a
      menu is open.
- [x] 3.4 Play: an effect that steps forward at the speed's interval while `playing`
      and stops at the end, in the shape of the trainer's auto-step effect. The
      speeds from spec 9.2 as one table in `src/model/speeds.ts`.
- [x] 3.5 Header: Solve enabled when `validate` passes and the solver is ready, else
      disabled with the reason in its `title` and in the status line; Hint the same.
      Both say "Getting ready..." before `solverReady`. The status line says "Solved
      in N moves." and "Your cube is already solved." per spec.
- [x] 3.6 The worker in the real app: `createSolver` default builds the worker;
      confirm in the pane that the page is not frozen during the four to five
      seconds of `initSolver` (the theme toggle answers) and that Solve on the
      `scrambled` cube returns within a second. Record both times.
- [x] 3.7 DOM tests (C19 items 11, 12, 13, 15 for the speed): with `fakeSolver` and
      durations at 0. The worker guard: a throwing `Worker` on `globalThis` is never
      constructed.
- [x] 3.8 Drive in the pane with the real solver: (Everything but the physical
      cube, which needs one in a hand: see the notes. The six faces are proved by
      `turn-direction.test.ts` because the pane's throttling makes the walk
      unreliable.) enter a real scrambled cube from a
      physical cube, Solve, follow the moves on the physical cube at slow speed,
      and confirm it ends solved. Then Hint from a fresh entry, three presses. Then
      paint during a solution and see it discarded. Screenshots of the box with a
      solution at 800 by 1000 in both themes. Record the probe.
- [x] 3.9 Reuse review and commit.

**Done when:** a physical cube has been solved by following the screen, and every
DOM test of C19 is present.

---

## Phase 4 - scenes, the probe and the layout pass

**Goal: every screenshot of spec 15 can be set up from the address bar, the probe
exists, and the layout holds at all three viewports.**

Read first: spec 15; `../London/src/ui/Diagnostics.tsx` (dev-only pattern);
`../games/SimpleChess/src/dev/` if it exists by now (the same pattern, copy it);
`../London/scripts/packaged-eval.mjs`.

- [x] 4.1 `src/dev/scenes.ts`: the six scenes of spec 15.1 as data, built through
      `applyMoves` and `paint` so they are always valid (or invalid in exactly the
      way named). `sceneFromLocation(search)` returning `{ scene, view, theme,
      speed }` or null, tested as a string test.
- [x] 4.2 `useDevScene()` in `src/dev/use-dev-scene.ts`: returns null unless
      `import.meta.env.DEV` and a scene is present; otherwise applies the settings
      and the cube once; the `solution` scene waits for `solverReady` and presses
      Solve. `App` calls it once. Confirm by reading the built bundle that no scene
      text survives `npm run build`.
- [x] 4.3 `scripts/probes/layout.js`: the expression of spec 15.3.
      `scripts/packaged-eval.mjs` identical (used in phase 5).
- [x] 4.4 The layout pass: every scene at the three viewports, both themes, both
      views. Fix what is wrong. Record the probe for each viewport in the notes.
      The two numbers of C20 hold everywhere. Also (gate 2): at 800 by 1000 with
      the box holding five moves, the page must not scroll at all; phase 2 measured
      `scrollHeight` 1006 against 1000 with the empty box. Change the gaps, or the
      window height in spec 11.1, and record which.
- [x] 4.5 Painting over a filled sticker (spec C9 as ruled at gate 3): the provider's
      `paint` refuses a colour at nine only for a BLANK sticker, and then puts "Red
      is already on nine stickers." in the status line until the next paint;
      `select` never refuses; the picker's swatch at nine shows its count in the
      faint style and stays enabled; the menu's swatches the same. Tests: the
      phase 2 entering test changes to match; a new case paints red over a blue
      sticker on a complete cube and reads rule 7's sentence; a blank sticker
      refuses with the new sentence.
- [x] 4.6 Reuse review and commit.

**Done when:** the notes carry a screenshot list and the probe output for every
viewport, with no sideways scroll anywhere.

---

## Phase 5 - the Windows app and the installer

**Goal: an installer that installs Cuber for the current user, opens the window, and
uninstalls cleanly. Version 1.0.0.**

Read first: `../London/src-tauri/` in full, `scripts/check-uninstall-hook.mjs`,
`scripts/packaged-eval.mjs`, `src/version.test.ts`, spec 11.

- [x] 5.1 `src-tauri/`: `tauri.conf.json` (productName "Cuber", identifier
      `com.nick.cuber`, devUrl 5190, the window per spec 11.1 with `"create":
      false`, nsis `currentUser` with `installerHooks`, `csp: null` as the trainer,
      no `plugins` block), `Cargo.toml` (package `cuber`, lib `cuber_lib`, no
      plugin crates), `build.rs`, `src/main.rs`, `src/lib.rs` identical but for
      `LOCAL_FOLDER` and the two plugin lines removed, `capabilities/default.json`
      with `core:default` only, `.gitignore`.
- [x] 5.2 `installer-hooks.nsh` with one folder, and `scripts/check-uninstall-hook.
      mjs` adapted to one folder. Run the check: four cases, only the ticked
      non-upgrade case removes the scratch folder. Record the output.
- [x] 5.3 `public/icon.svg`: the corner-on cube of spec 11.2. `npx tauri icon
      public/icon.svg` into `src-tauri/icons/`.
- [x] 5.4 `version.test.ts`: unskip the two Tauri tests. Set 1.0.0 in all three
      files.
- [x] 5.5 `npx tauri build`. Record the installer's path and size. Start the built
      executable with the debug port and run the probe through `packaged-eval.mjs`;
      `--shot` the window. Confirm the solver's worker starts inside WebView2 (Solve
      answers).
- [x] 5.6 Nick: run the installer, open the app, enter his son's cube, solve it,
      close and reopen to see the cube remembered. Uninstall with the box ticked and
      confirm `%LOCALAPPDATA%\Cuber Data` is gone. Record the date here. **Done by
      Nick, 2026-09-12: installed, solved and uninstalled.**
- [x] 5.7 Acceptance walk: spec 17, item by item, each with what was done to check
      it, in `docs/acceptance.md`.
- [x] 5.8 Reuse review, docs sweep (spec, plan, testing, README, CLAUDE.md
      current), commit.

**Done when:** spec 17 is green in `docs/acceptance.md`, with 5.6 dated by Nick.

---

## Phase 6 - the iPad Home Screen app

**Goal: the built app installs to an iPad Home Screen and solves a cube with no
internet. Not started until Nick asks.**

Read first: `../games/Conquest/vite.config.ts`, `src/ui/useUpdate.ts`, `UpdateBanner.tsx`,
`updates.ts` and `updates.test.ts`, `tools/make-icons.mjs`, `docs/conquest-deploy.md`,
`../games/SimpleChess/docs/simple-chess-deploy.md` if it exists, spec 12.

- [x] 6.1 `tools/make-icons.mjs` adapted from Conquest's: reads `public/icon.svg`,
      writes `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (180),
      `favicon-32.png`. Run it and commit the output. Add `sharp` and
      `vite-plugin-pwa` at Conquest's versions.
- [x] 6.2 `vite.config.ts`: `VitePWA` with Conquest's settings and this app's
      manifest (spec 12), `devOptions` off.
- [x] 6.3 `src/ui/useUpdate.ts` and `UpdateBanner.tsx` from Conquest, `updates.ts`
      reduced to one notice: "A new version is ready", "Your cube is remembered, so
      loading it loses nothing.", "Load it", "Not now". Rendered only when
      `!isDesktop()`.
- [x] 6.4 Offline proof: `npm run build`, `npm run preview` on 5191, open it in the
      pane, stop the server, reload, enter and solve the `scrambled` scene's cube.
- [x] 6.5 `docs/cuber-deploy.md`: Conquest's deploy document adapted for project
      `cuber`, repository `nick2468/Cuber`, at its `pages.dev` address (no custom domain, Nick 2026-10-28), with the
      Home Screen and aeroplane-mode steps. These are Nick's steps.
- [ ] 6.6 Nick: publish, add to the Home Screen, solve a cube in aeroplane mode.
      Record the date here.
- [x] 6.7 Reuse review, docs sweep, commit. Version 1.1.0 in the three version
      files (ruled with the phase 6 chip: the iPad app is a new capability), the
      banner seen both ways with `?pretendUpdate`, and `UpdateWatch` rendered only
      off the desktop, with a test for both sides.

**Done when:** 6.4 is proven here and 6.6 is proven by Nick.

---

## Phase 7 - three methods: quick, fewest moves, beginner

**Goal: a "Method" choice in the box. Quick solve is today's solver, named. Fewest
moves returns the undo of a light scramble. The beginner method solves layer by layer
with named stages and named moves, so a person learns the method. Version 1.2.0.**

Ruled by Nick 2026-09-14 (spec Q18): all three in one phase, and he reviews at the end.

Read first: spec 7.3 to 7.5, 9.5, 10, 8, C12 and C13; `src/solver/worker.ts` and
`solver.ts`; `src/ui/cube-context.tsx` (`askSolver`, `solve`, `hint`, `Solution`);
`src/ui/Box.tsx` and `Controls.tsx`; `src/model/moves.ts`, `speeds.ts`, `prefs.ts`.

- [x] 7.1 `src/model/methods.ts`: `Method` = `quick | fewest | beginner`, `METHODS`,
      `methodWord`. `prefs.ts`: `useMethod`, key `cuber.method`, default `quick`.
- [x] 7.2 The worker protocol grows `method` on the request and `stages`, `labels`
      and `note` on the reply; `solver.ts`'s `solve(facelets, method)` returns
      `{ moves, stages, labels, note }`; `fakeSolver` answers the fixed undo for
      every method, with one stage for `beginner`.
- [x] 7.3 Fewest moves in the worker (spec 7.4): depths 1 upward, limit 20, five
      seconds, falling back to quick with `note: 'quick'`. Tests: a 1-, 3- and
      6-move scramble return exactly the undo (string test, the slow file); the
      fallback path with a fake clock injected, not a real five seconds.
- [x] 7.4 `src/solver/beginner.ts` (spec 7.5): the macros as data, the seven goals,
      `solveStage`, `solveBeginner(cube)`. Tests per spec 7.5's last paragraph. The
      200-cube run stays under four seconds or the search limits are tuned and the
      numbers recorded.
- [x] 7.5 The provider: `method` from `useMethod`; `askSolver` sends it; the
      solution keeps `stages`, `labels` and `note`; changing the method discards a
      showing solution (C22); the status line's fallback sentence (7.4).
- [x] 7.6 The box: the "Method" fieldset beside Speed; stage headings and sentences
      between the rows for a beginner solution; label rows before a macro's moves;
      the extra holding sentence for the beginner method; "was already there" lines
      for skipped stages. Hint works over a beginner solution unchanged.
- [x] 7.7 DOM tests: the method is remembered; changing it discards the solution;
      a beginner solution shows its stages and labels; the fallback sentence shows.
- [x] 7.8 Drive in the pane: each method on the scrambled scene; a three-turn
      scramble under fewest moves gives three moves; the beginner method on a real
      cube followed to the end (Nick, or the builder with a cube if one is to hand).
      Record the beginner solution's length on ten random cubes.
- [x] 7.9 Version 1.2.0 in three files. Reuse review, docs sweep (spec 17 gains a
      line per method; `acceptance.md`; README; CLAUDE.md), commit.

**Done when:** a lightly scrambled cube comes back as its undo under fewest moves, 200
random cubes solve under the beginner method in the suite, and Nick has followed a
beginner solution on a real cube to the end.

---

## Phase 8 - a cube with non-standard colours (later, if Nick asks)

Spec section 16's sketch: six colour inputs and names, `cuber.colours`, "Standard
colours". Waits for Nick's word after phase 7.

## Later, if Nick asks

Not phases yet. Each needs its own design before a chip:

- **Entering the cube from a photo** (spec 16): one face at a time, a grid overlay,
  nearest-colour reading, user correction.
- **The beginner method** became phase 7 on 2026-09-14 (spec Q18).

## The order, and why

Phase 1 puts the whole model and the solver under test before a single sticker is
drawn, because the geometry table is the one place a wrong number would poison
everything after it, and the library is the cheapest possible oracle for it. Phase 2
draws the cube and gets the colours in, which is where a person first sees the app
and where the drawing is either followed or not. Phase 3 needs a valid entered cube
to solve, so it follows. Scenes and the probe come after the screen is complete so
they capture the real thing, and the Windows wrapper comes last because it touches
only build config. The iPad phase is parked by ruling.

## Progress

| Phase | State |
|---|---|
| 0 - the scaffold | Done, 2026-09-11 |
| 1 - the model, the validator and the solver | Done, 2026-09-12 |
| 2 - the cube on screen, and entering the colours | Done, 2026-09-12 |
| 3 - Solve, Hint, the box and the animation | Done, 2026-09-12 (the physical cube waits for Nick) |
| 4 - scenes, the probe and the layout pass | Done, 2026-09-12 |
| 5 - the Windows app and the installer | Done, 2026-09-12, installed and uninstalled by Nick the same day |
| 6 - the iPad Home Screen app | Done, 2026-09-12, the iPad itself waits for Nick |
| 7 - three methods | Done, 2026-09-14, version 1.2.0, gate 7 passed and the installer built; Nick follows a beginner solution on a real cube |
| 8 - non-standard colours | Waits for Nick |

## Phase notes

Each phase appends its notes here as it closes: what was measured, what was decided
and why, what was asked of Nick and what he said, what the reuse review found, and
what is left. The orchestrator's review adds its gate findings under them.

### Phase 0 - builder notes (2026-09-11)

**Which origin.** Simple Chess had finished the same scaffold and passed its review gate
0 the same day, so, per the chip, files were copied from `../games/SimpleChess` where it
differs from London. It differs in two ways that matter: `version.test.ts` carries
`/// <reference types="node" />` (London's copy compiles only because another London
test pulls node types in), and `theme.ts`'s comment no longer speaks of the trainer's
progress file. Simple Chess's gate 0 rulings were taken as binding here too (see
Screenshots).

**Copied, and from where.**

- Byte-identical, no origin line (JSON has no comment): `tsconfig.json`,
  `tsconfig.app.json`, `tsconfig.node.json` (London); `.vscode/extensions.json`,
  `.vscode/settings.json`, `.node-version` (Conquest).
- Identical plus the origin line, each diffed against London with that line removed:
  `src/main.tsx`, `src/index.css`, `src/globals.d.ts`, `src/test/dom-setup.ts`.
- Adapted, each saying what changed in its origin line: `vite.config.ts` (port 5190 and
  `strictPort`, the port comment lists Simple Chess's 5185 and 5186),
  `src/ui/theme.ts` (key `cuber.theme`), `src/ui/app.css` (Simple Chess's cut, which
  is exactly plan 0.7's list; `button:disabled` is London's `drill.css` line 132),
  `src/version.test.ts` (the two Tauri tests skipped until phase 5), `src/ui/App.tsx`,
  `src/test/dom.tsx`, `index.html` (Conquest's head with Cuber's title, name and
  theme colour `#16181c`), `.claude/launch.json` (Conquest's shape), `docs/testing.md`
  (an origin paragraph).
- `.oxlintrc.json` is London's plus `"ignorePatterns": ["src/solver/vendor/**"]`
  (plan 0.2). `.gitignore` is Simple Chess's (London's plus Conquest's `dev-dist/` and
  the `.vscode/settings.json` exception) without `public/engine/`, which this app does
  not have. `package.json` is the trainer's list without chess, the engine, `ts-fsrs`,
  `react-markdown` or the two Tauri plugins, and with no `engine` or `icons` script,
  so nothing dead is left behind. The four exact pins stay exact.
- `tsconfig.app.json` has `allowJs` but not `checkJs`, so nothing was added for the
  vendor folder (chip rule; phase 1 handles it).

**Measured.**

- `npm install`: 138 packages, 0 vulnerabilities.
- `npx vitest run`: 2 files, 4 passed and 2 skipped (the two Tauri version tests),
  1.6 seconds warm. The first run after `npm install` took 14.1 seconds, 10.8 of them
  jsdom starting.
- `tsc -b` clean. `npx oxlint` reports nothing. `npm run build`: 18 modules,
  `dist/index.html` 1.24 kB, JavaScript 220.45 kB (68.91 kB gzipped), CSS 2.65 kB.
- Red first: `shell.dom.test.tsx` asserted `simple-chess.theme` first and failed with
  "expected null to be 'light'". Then it was fixed to `cuber.theme` and passed.
- The pane at 800 by 1000, dev server `cuber-dev` on 5190. The served page read "Cuber
  v0.1.0" with the title "Cuber", which is this folder's `package.json`, so it was this
  app. Dark: `data-theme` dark, `cuber.theme` = dark, ground rgb(22, 24, 28), the
  version at 12.8 px in rgb(122, 128, 138) (`--text-faint`). After the toggle:
  `data-theme` light, `cuber.theme` = light, ground rgb(244, 242, 238), the button
  reading "Dark" named "Switch to the dark theme". Pressed again, back to dark.
  `scrollWidth` 800 against `innerWidth` 800 in both themes. The pane's storage was
  cleared afterwards and the viewport reset.
- `git -C ../London status` and `git -C ../games/Conquest status` show only what was there
  before (`grep.exe.stackdump`, `tsconfig.tsbuildinfo`, as Simple Chess's notes
  recorded). `../games/SimpleChess` is clean.

**Screenshots.** Both themes were screenshotted in the pane at 800 by 1000 and looked
at: the name, the faint version beside it, the toggle at the right behind its rule, and
the empty page under the header's line. **There are no screenshot files, so there are
no names to give.** The chip asked for "the two screenshots' names", but the pane
writes no file, and Simple Chess's gate 0 ruled that no screenshot files are required
and that no session starts a headless browser on this machine (Edge signed a scratch
profile into Nick's account there). This chip predates that ruling reaching Cuber's
plan. The orchestrator may want to copy the ruling into rule 7 here.

**Decided (code shape).**

- The shell test reads the version as `__APP_VERSION__`, not a fresh read of
  `package.json`, for Simple Chess's reason: `version.test.ts` already holds the
  constant to the file. It also checks the app opens dark.
- `vite.config.ts` sets `strictPort: true` as well as the `dev` script's
  `--strictPort`. Plan 0.3 asks for it, and it makes a bare `npx vite` fail loudly too.
- `App.tsx`'s comment says Reset cube, Solve and Hint join the header in phases 2 and
  3 (spec 4). The `nav` carries no `aria-label`, as in Simple Chess.

**A mistake of mine, recorded so it is not repeated.** The first `npm install` was run
as `npm install --prefix C:\Users\nick2\Code\Cuber`. npm took the path as a package as
well as the prefix, and added `"cuber": "file:"` to `dependencies`, with
`node_modules/cuber` a link back to this folder. The line was removed and a plain
`npm install` pruned the link; the lock file has no `file:` entry. A `Remove-Item` of
the link was tried first and stopped at a prompt. That was lucky, because a recursive
delete through that link would have deleted the repository. Run npm from the folder,
not with `--prefix` and a path. (`launch.json`'s `--prefix` is safe: it comes before
`run`.)

**Contradictions.** None that stopped an item. The chip's screenshot names are covered
above.

**Asked of Nick.** Nothing.

**Reuse review.** Every colour is in `src/index.css`: a search of `src/` for hex and
`rgb(` finds only that file. No em dashes under `src/`. The version is read from
`package.json` in two places, `vite.config.ts` (the define) and `version.test.ts`, both
copies, and the new test uses the constant. The toggle label's ternary has one home
(`switchTo`). `App.tsx`, `dom.tsx` and `shell.dom.test.tsx` repeat Simple Chess's text
with Cuber's words, which is the copy rule (C16), not duplication inside this app.
Nothing to refactor.

**Left.** Nothing in phase 0. For the orchestrator: the screenshot-file ruling above.

### Gate 0 findings (orchestrator, 2026-09-11)

- **Verified from the repository, not from the notes.** `npx vitest run`: 4 passed,
  2 skipped, 1.5 seconds. `tsc -b` clean, `npx oxlint` silent, `npm run build` 18
  modules with `dist/index.html`. Every file the notes call identical diffs clean
  against its origin with the `Origin:` line removed (`main.tsx` differs by the blank
  line after its comment, the same two-line form Simple Chess's gate accepted). Every
  adapted file's diff against Simple Chess is exactly the change its origin line
  names. No em dashes under `src/`. `package.json` and the lock file carry no
  `file:` entry and `node_modules/cuber` is gone, so the `--prefix` incident is
  cleaned up. `../London`, `../games/Conquest` and `../games/SimpleChess` are untouched.
- **Both commits carry the trailer** naming Claude Opus 5, with bodies that say why.
- **The screenshot-file ruling is carried into rule 7** above. Future chips ask for
  what was seen and the numbers, never for file names.
- **The `--prefix` hazard is now in CLAUDE.md's standing hazards.** The builder's
  own record of it is the reason: a recursive delete through that link would have
  deleted the repository, and only a prompt stopped it.
- **Passed.** Phase 1 is next; its chip follows this gate.

### Phase 1 - builder notes (2026-09-12)

**Measured.**

- `initSolver`: 1,045 to 1,070 ms over three runs, timed in node by a scratch script
  that imports the vendored files. The slow test (`src/solver/vendor.test.ts`, both
  solves included) took 1.10 to 1.12 seconds over three runs. **Spec C10, CLAUDE.md's
  standing hazard and `testing.md` all said four to five seconds; this machine takes
  about one.** `testing.md` now gives the measured figure. The spec and the hazard are
  the orchestrator's to reword. The worker is still right: a second on the main thread
  is a frozen screen, and an iPad will be slower.
- Solutions: the fixed scramble solves in 19 moves, `D R' U2 F2 R2 U' R D L2 B2 U2 R2
  L2 U F2 U R2 B2 U2`, in 7 to 9 ms; random cubes in 20 to 22 moves, in 5 to 24 ms.
- The suite warm: 15 files, 95 passed and 2 skipped (the Tauri version tests), 1.9
  seconds. `tsc -b` clean, `npx oxlint` silent.
- `npm run build`: 18 modules, the same as phase 0, because nothing the app runs
  imports the solver yet, so the worker is not in the app's bundle. So the worker's
  bundling was checked separately. A scratch Vite build (config and output in the
  session scratchpad, nothing in the repository) took `src/solver/solver.ts` as its
  entry: 6 modules, a 40.32 kB worker chunk and a 2.60 kB solver chunk, and **no
  warning of any kind**, CommonJS and `this` included. The built worker chunk, loaded
  in node with a stand-in `self`, posted `ready` after 1,041 ms and answered the fixed
  scramble with the 19 moves above 12 ms later. Phase 3 box 3.6 confirms it in the
  pane.
- The property tests passed on their first run: all 200 random library cubes validate
  with facelets equal to the library's own string, and all 100 cubes with two
  differently coloured stickers swapped are refused. No counterexample to spec 6.4.
- The library agrees with spec 6.1. `cornerFacelet` and `edgeFacelet` in `cube.js`
  (lines 42 to 90) match all 8 corners and 12 edges of the spec's table, and the
  geometry test proves it against the library on 200 random cubes.

**The vendoring edits, exactly.** `diff` against the `npm pack` output shows these and
nothing else. `LICENSE` is byte-identical.

- `cube.js`: line 1, `(function() {`, became two lines, the origin comment and
  `export default (function() {`. The globals block inside the wrapper,
  `if (typeof module !== "undefined" && module !== null) { module.exports = Cube; }
  else { this.Cube = Cube; }`, became `return Cube;`. Its `//# Globals` comment stays.
- `solve.js`: two lines before line 1, the origin comment and
  `import CubeLibrary from './cube.js';`. Line 5, `Cube = this.Cube || require('./cube');`,
  became `Cube = CubeLibrary;`.

**A contradiction in spec C5, decided.** C5 says the globals block "is replaced by
`export default Cube`". It cannot be: the block is inside the outer
`(function() {...}).call(this)` wrapper, where an `export` is a syntax error and `Cube`
is a local. The smallest edit that works is the one above: the wrapper is exported and
returns `Cube`. For `solve.js`, C5's `import Cube from './cube.js'` cannot use the name
`Cube`, because the wrapper's `var` list declares its own `Cube`, which would shadow the
import. So the import is `CubeLibrary`, assigned inside the wrapper as C5 says. Both
wrappers still end `.call(this)`; `this` is undefined in an ES module and neither
wrapper reads it any more. The orchestrator may want C5's wording to match. C5 also
says `cube.d.ts` "declares the five members" and then lists seven; the plan and chip
say seven, and seven are declared.

**Decided (code shape).**

- **Pieces carry their names as data**, `{ name, stickers }`, where plan 1.3 said names
  as comments. A piece's name gives its solved colours (each letter is the face of the
  sticker in that place), which the validator uses, and the tests compare the library's
  cubes against the names rather than a retyped table. Each entry is written as spec
  6.1 writes it, `piece('URF', 'U9 R1 F3')`, and `sticker('U9')` is exported for the
  tests.
- **`applyMoves` runs `validate`**, not only `toFacelets`, before the library. The chip
  asked for a throw when `toFacelets` is null. This throws then too, and also for a
  complete but impossible cube, which plan rule 13 says must never reach the library.
  The cost is one validation per move. `applyMove` is `applyMoves` with one move.
- **`FIXED_SCRAMBLE` and `undo(moves)` live in `moves.ts`**, shared by the slow test,
  the moves test, the fake solver and, from phase 4, the scenes.
- **The validator's order.** `validate` runs rules 2 to 5, then 6 to 12. Rule 1 runs
  only in `checkPartial`. On a complete cube, any colour off nine means one is over
  nine, so rule 1 first would make rule 7 unreachable. Rule 1's guard sentence comes
  from the same function as rule 7's: "There are ten red stickers. A cube has nine of
  each." It outlines every sticker of that colour.
- **Rule 4 names the two colours in the order of `FACES`** (U before D, R before L, F
  before B): "white and yellow", "red and orange", "green and blue".
- **Rule 7 lists the colours over nine first, then those under**, each group in the
  picker order, with counts as words up to twenty.
- **Rules 6, 7, 10, 11 and 12 outline no stickers** (`stickers: []`). No single sticker
  is wrong, and 48 red outlines on a blank cube would be noise. Rules 8 and 9 outline
  every place holding a doubled piece. Phase 2 decides what the screen does with them.
- **Rule 5 can never fire for an edge.** Once rules 3 and 4 pass, any two different,
  non-opposite colours are a real edge. The edge sentence is there because the spec
  has it; its test is the corner case.
- **The sticker colours live in `colours.ts`** (`hexOf`, plan 1.1), not in `index.css`.
  Its comment says why: they belong to the cube, not the theme. Phase 0's review said
  every colour is in `index.css`, and that is no longer true, on purpose.
- **`Speed` and `SPEEDS` are in a new `src/model/speeds.ts`**, the file phase 3 box 3.4
  fills with the speeds table.
- **`prefs.ts` exports the four helpers**, which the trainer keeps private, so
  `theme.ts` can use them. `useRemembered`'s `show` is kept, with its comment reworded
  (it spoke of a resumed chess game). Nothing uses `show` yet. The hooks return
  `{ speed, setSpeed }` and `{ cube, setCube }`, the trainer's hook shape.
- **The solver adapter** pairs replies with requests first in, first out, because a
  worker handles one message at a time. A solved cube resolves to `[]` without being
  sent, and `failed` rejects with "The solver found no solution." `solve` stays
  `Promise<string[]>` as spec 7.2 says; the provider turns the strings into moves in
  phase 3.
- **`worker.ts` reads `self`**, the worker's own global. Spec C17 names only
  `solver.ts`'s `Worker` as the exception; the worker file is the other side of it.
- **The tsconfig is unchanged.** `allowJs` without `checkJs` means `tsc` parses the
  vendored JavaScript and checks none of it, and `cube.d.ts` beside `cube.js` is what
  TypeScript imports read.

**The gate 0 follow-up** landed as its own commit, "Read and write the theme through
the storage helpers". `theme.ts` reads with `readOneOf(KEY, ['dark', 'light'], 'dark')`
and writes with `write`, so anything but `light` is still dark, as before. The shell
DOM test passes unchanged.

**Reuse review.**

- The piece tables exist once, in `geometry.ts`. The validator imports them, and the
  tests compare against their names.
- The colour letters exist once (`colours.ts`, used only by `cube-text.ts`). The face
  letters come from the scheme in one place (`facelets.ts`, through `faceOf`). The
  scramble is in `moves.ts` only, the solved facelets in `facelets.ts` only.
- **Two finds, fixed in their own commit.** `cube-text.test.ts` retyped the centre
  indices, and now imports `CENTRES`. (`cube.test.ts` keeps the literal numbers on
  purpose: it pins the spec's.) In `validate.ts` the two "same piece twice" sentences
  sat in an array beside `KINDS`, which also carried an unused `plural` field. The
  sentences moved into `KINDS` and `plural` went.
- Box 1.13: nothing in `src/model` imports React or touches `window`, `document` or
  storage (searched). In `src/solver` the only browser globals are `solver.ts`'s
  `new Worker` and `worker.ts`'s `self`.
- No em dashes under `src/`, the vendored files included.

**Asked of Nick.** Nothing.

**Left.** Nothing in phase 1. For the orchestrator: C5's two edit descriptions and its
"five members", and the `initSolver` time in spec C10 and CLAUDE.md's standing hazard.

### Gate 1 findings (orchestrator, 2026-09-12)

- **Verified from the repository, not from the notes.** `npx vitest run`: 15 files,
  95 passed, 2 skipped, 2.3 seconds warm (15 seconds on the first cold run, all of
  it jsdom starting, as `testing.md` warns). `tsc -b` clean, `npx oxlint` silent,
  `npm run build` 24 modules with no warning. No em dashes under `src/`. All seven
  commits carry the trailer and a body that says why.
- **The vendored files diff against the `npm pack` tarball exactly as the notes
  say**: two lines in `cube.js` (the exported wrapper and `return Cube;`), three in
  `solve.js` (the origin line, the `CubeLibrary` import and its assignment).
  `LICENSE` is byte-identical.
- **Both findings the builder raised were right, and are now corrected.** Spec C5's
  edit descriptions could not have compiled; C5 now describes the edits that do,
  and says seven members, not five. The start-up time is about a second here, not
  four to five: spec C5, C10 and 7.2, CLAUDE.md's hazard, `cube.d.ts` and
  `vendor.test.ts` now say so. The worker stays, for the reason the builder gave.
- **Read as code.** The validator's twelve rules match spec 6.4 sentence for
  sentence, and its orientation reading (clockwise steps from the Up-or-Down
  sticker; the first-named face for a middle edge) is the library's own, which is
  why the 200-cube property test can pass. `applyMoves` validating before every
  library call is stricter than the chip asked and is the right reading of rule 13.
  Pieces carrying their names as data is better than the plan's comments: the
  validator and the tests both read them. The `R` direction test pins the animation's
  reference for phase 3.
- **One thing to watch, not a fault.** `useRemembered` keeps the trainer's `show`
  helper and nothing uses it. If phase 3 does not use it, phase 3's reuse review
  removes it.
- **Passed.** Phase 2 is next; its chip follows this gate.

### Phase 2 - builder notes (2026-09-12)

**What is on screen.** The header (the name and version, Reset cube, Solve, the Hint
bulb, the theme toggle), the picker at the top right, the cube corner-on with its
centres filled in, "Show the other side" under it, the status line, and the box
saying "Press Solve and the steps appear here." Solve and Hint are there and
disabled, so the status line can say "Ready. Press Solve." while Solve does nothing.
That is one phase long, as the chip says.

**The view angles.** The chip's `rotateX(-28deg) rotateY(-38deg)` was kept: in the
pane the near view shows white on top, green at the front-left and red at the
front-right. The far view adds `rotateY(-90deg) rotateZ(180deg)` and shows yellow,
orange and blue. Read from the screen with `elementFromPoint`: D33 at the top, L40 at
the front-left, B49 at the front-right, which is `viewFaces('far')`.

**The cube did not fit its scene, so the divisor changed. This contradicts spec 4.1.**
Spec 4.1 says the cubie is the scene divided by 3.67. Measured in the pane at 800 by
1000, the cube's silhouette was 552 by 571 inside a 440 scene, 1.26 and 1.30 times too
big: it covered the view button and the status line. 3.67 is three cubies and their
gaps laid flat; turned corner-on behind a 1200 px perspective the cube needs about 30%
more. The divisor is now 4.8, which is 3.67 times that 1.30, and the cube measures 418
by 433 inside the 440 scene with 14 px clear above the view button. A 440 scene gives
a 91 px cubie, not spec 4.1's 120, and 91 px is still far more than the 36 px a finger
needs. The orchestrator should rule on spec 4.1's two numbers.

**The cube also hung low in its box**, by 22 px at a 91 px cubie: the tilt brings the
bottom corner towards the viewer and the perspective magnifies it. `Scene.tsx` lifts
the cube by a quarter of a cubie (`HANGS_LOW`) so the silhouette sits in the middle.
Both numbers carry their measurement in their comment.

**Measured in the pane.** The dev server on 5190, the header reading v0.1.0, so it was
this folder's code.

| Viewport | Scene | Cubie | scrollWidth against innerWidth |
|---|---|---|---|
| 800 by 1000 | 440 | 91 | 785 against 800 |
| 820 by 1180 | 440 | 91 | 820 against 820 |
| 1180 by 820 | 300 | 62 | 1180 against 1180 |

C20's two numbers hold at all three: nothing scrolls sideways and the scene is square
and never under 280. At 1180 by 820 the page is 846 tall against an 820 window, so it
scrolls down a little, which spec 4.1 allows.

**What was driven, with real clicks.** Painting with the picker and watching the
swatch counts; the mirrored URF corner (white on U9, green on R1, red on F3) showing
"That corner is not a real piece. Check its three colours." with those three stickers
outlined, and coming right when repainted; the right-click menu opening at the
pointer, painting blue, and closing; Escape closing it with nothing painted; a reload
keeping all four painted stickers and their counts; Reset arming to "Press again to
clear" with the cube untouched, then clearing to the blank cube with its centres, back
in the near view; the two movements with their sentences, the view button and the
stickers disabled while they played, then "Check the centres: they should match your
cube."; both themes. Screenshots were looked at in the pane, no files (rule 7). The
pane's storage was cleared afterwards and the viewport reset.

**A hazard met, and CLAUDE.md already names it.** The Browser pane was hidden, and a
hidden pane throttles animation. The first far-view check read the near view's faces
3.2 seconds in, and two screenshots half a second apart showed the cube in different
poses, although the provider's state and its sentences were right the whole time.
Fronting the tab and polling gave the right answer immediately. Nothing in the code
changed. For phase 3: the layer-turn animation cannot be judged in a hidden pane.

**The pane does not dispatch `resize` to the page.** Its viewport emulation changes the
window without one, so the scene kept its old size until a reload, which is why
1180 by 820 first measured 440. `useSceneSize` is right: a hand-dispatched
`window.dispatchEvent(new Event('resize'))` took the scene from 440 to 300 at once, and
a reload at that viewport gives 300 with a 62 px cubie. A later phase measuring the fit
rule in the pane must reload after resizing.

**Decided (code shape).**

- **The provider is two files.** `cube-state.ts` holds the durations, the shape of the
  state, the context and `useCube`; `cube-context.tsx` holds only `CubeProvider`. One
  file exporting both a component and a hook makes oxlint's `only-export-components`
  warn, and the chip's bar is a silent oxlint.
- **The problem, the status sentence and the outlined stickers are worked out during
  the render**, not held in state as the chip's 2.1 has them. They are a reading of the
  cube, and a stored reading can drift from the cube it describes.
- **`durations` gained `arm`** (3000 ms), so the reset test can watch the arming lapse
  without a fake timer.
- **A complete cube that breaks a whole-cube rule shows that rule's sentence**, not the
  count, which would say "48 of 48 done" and mean nothing. Its stickers are outlined
  from the same verdict.
- **Stickers are buttons**: they take a click, a right click and a long press, they are
  disabled while the view turns, and each is named "the top face, row 3, column 3,
  white" for a test and a screen reader.
- **Painting happens on the click, not on pointer-up.** Every browser and jsdom agree
  about clicks; the pointer events only notice a long press, and a press that opened
  the menu sets a flag that skips the click behind it.
- **The colour menu has no shadow.** A shadow colour would be a seventh colour, and
  `index.css` is a byte-identical copy this app must not add variables to (C16). A
  strong border does the same work.
- **The picker's "Colours" is a `<legend>`** at the top of the fieldset. The drawing has
  the word at the bottom right of the box; a legend is how a group of controls is
  named for a screen reader, and the chip asks for a fieldset.

**What jsdom could not test.** It has no layout and no CSS, so nothing about how the
cube looks is in the DOM tests: they drive the state and read the attributes
(`data-sticker`, `data-face`, `data-view`, `data-stage`, the accessible names, the
disabled flags). The transform strings are string-tested, the fit rule is string-tested
with the three viewports, and the look was checked in the pane. The long press is a
string-tested state machine; the DOM tests cover the right-click menu, which opens the
same component.

**Asked of Nick.** Nothing.

**Reuse review.** One `paint`, in the provider, reached by the click, the menu and the
long press alike. One `ColourMenu` for both openers. One `cubieTransform`, one
`stickerTransform` and one `viewTransform`, all in `transforms.ts`, with the
face-to-transform table written once. Colour literals live only in `index.css` (the
copy), `hexOf` and its test, and `--cube-body` in `scene.css`, which is the one new
literal the chip allows. No em dashes under `src/`. The review's find was the
provider file exporting a hook and a component together, split as above. Nothing else.

**Left.** For the orchestrator: spec 4.1's cubie divisor and its "cubie 120" line, now
measured wrong; and whether the picker's label should sit where the drawing has it.

### Gate 2 findings (orchestrator, 2026-09-12)

- **Verified from the repository and the pane, not from the notes.** `npx vitest run`:
  23 files, 126 passed, 2 skipped, 4.7 seconds. `tsc -b` clean, `npx oxlint` silent,
  `npm run build` 40 modules, no warning. No em dashes under `src/`. All three
  commits carry the trailer and a body that says why. Every phase 2 box is ticked.
- **Driven in the pane at 800 by 1000, the served header reading v0.1.0.** The near
  view's visible centres read U, F, R by `elementFromPoint` (white, green, red on
  screen); the far view's read D and B by the same test and yellow, orange, blue by
  eye, with "Show the first side" on the button. A click painted D1 red and the swatch
  read 2/9; a right click opened the menu at the pointer and Escape closed it; Reset
  armed to "Press again to clear" with the cube untouched, then cleared to the blank
  cube in the near view with the stored text
  `----w--------r--------g--------y--------o--------b----`. `scrollWidth` 785 against
  800 in both themes.
- **The pane's throttled transition is real and the builder's note is right.** The
  provider reached the far view in 2.8 seconds while the cube on screen was still
  turning for several seconds more; the computed transform caught up and the far
  view was then correct. Nothing in the code is wrong. Carried into CLAUDE.md's
  hazards, with the missing `resize` event.
- **Spec 4.1's cubie size was wrong, as the builder measured.** The spec now says the
  scene divided by 4.8 (91 px at 440), the quarter-cubie lift, and why. The
  builder's `fit.ts` and `Scene.tsx` comments already carry the measurements.
- **One fault found and fixed at the gate: the 4 px gap between cubies was a hole
  through the cube.** In the light theme the page ground showed through it as bright
  white lines across every face, which read as a wireframe rather than a cube. The
  gap is a number of mine (spec 4.1), so the fix is mine: `GAP` is 0, the dark
  plastic between stickers is each sticker's own 6 px inset, the transform test's
  numbers follow, and the spec's table says why. Looked at in both themes: a solid
  cube. Landed in this gate's commit.
- **The picker's label stays a legend at the top of the box.** The drawing has the
  word at the bottom right; a legend is how a group of controls gets its name for a
  screen reader, and the label's position inside its box is not the part of the
  drawing that carries the design. Nick can reverse this with a word.
- **The page scrolls 6 px at the Windows window size** (`scrollHeight` 1006 against
  1000). Spec 4.1 allows a downward scroll, but the window should open showing the
  whole page. Phase 4's layout pass (box 4.4) now says so: with the box holding
  five moves, either the window height in spec 11.1 or the gaps change so nothing
  scrolls at 800 by 1000.
- **Read as code.** One `paint` path, one `ColourMenu`, three transform functions in
  one file, the problem and the status worked out during the render rather than
  stored. The provider split into a state file and a component file is a fair answer
  to the lint rule. The long press as a state machine fed explicit times is exactly
  what the no-fake-timers rule wants.
- **Passed.** Phase 3 is next; its chip follows this gate.

### Phase 3 - builder notes (2026-09-12)

**What the app does now.** Solve sends the cube to the worker and writes every move into
the box with its letter and its sentence. The five controls walk the solution, the three
speeds set how fast, the cube turns with each move, Hint gives one move at a time and
Solve then shows the rest, the arrows and the space bar work, and painting during a
solution discards it.

**Measured.**

- The suite: 31 files, 166 passed and 2 skipped, 7.1 seconds. `tsc -b` clean, `npx
  oxlint` silent. `npm run build`: 49 modules, no warning, and the worker is now its own
  chunk, `worker-*.js` at 17.36 kB; the page is 251.01 kB (79.69 kB gzipped) with 6.82 kB
  of CSS.
- **The worker's warm-up, in the pane: 5.55 seconds** from navigation to Solve being
  enabled. That is the dev server, where the vendored solver is served unminified and
  the machine was also running the suite; the same work measured 1.05 seconds in node at
  phase 1. Worth re-measuring against the built app in phase 5. **The screen is not
  frozen while it happens**: the theme toggle answered during the wait, and Solve's
  tooltip reads "Getting ready...".
- **Solve, with the real solver in the pane: 102 ms** for the fixed scramble, and the
  answer is the same 19 moves phase 1 got from node:
  `D R' U2 F2 R2 U' R D L2 B2 U2 R2 L2 U F2 U R2 B2 U2`. The status line read "Solved in
  19 moves." and the box listed all nineteen with the first marked.
- The layout at 800 by 1000 with an 11-move solution in the box: `scrollWidth` 785
  against `innerWidth` 800, so nothing scrolls sideways; `scrollHeight` 1075 against
  1000, so the page scrolls 75 px downwards. Gate 2 sent the 6 px version of this to
  phase 4's box 4.4 and it is now 75 px with the box full. The box is 285 tall and the
  move list scrolls inside itself (134 px of a 337 px list), which is the five rows the
  design asks for.

**The six faces, and why the check moved out of the pane.**

The chip asks for every face to be watched turning, because a wrong sign shows as a jump
when the move commits. **The pane cannot do this.** Its animations do not run: with the
tab fronted, an animation reported `playState: "running"` with `currentTime: 0` after 200
ms of real time, and every `setTimeout` is clamped, so the provider's own commit timer
took seconds and then a minute. Two probe runs died on the tool's 45-second limit. This
is CLAUDE.md's throttling hazard in its strongest form.

What the pane did show, by driving each animation to its end by hand and comparing the
picture at 49 points across the cube before and after the move committed:

| Move | Keyframes | Cubies turning | Jump |
|---|---|---|---|
| U | `rotateY(0deg)` to `rotateY(-90deg)` | 9 | none |
| F2 | `rotateZ(0deg)` to `rotateZ(180deg)` | 9 | none |

So the answer is now a test instead, and it is a stronger one:
`src/ui/turn-direction.test.ts` takes each of the **eighteen** moves, rotates every
sticker's place and facing by the rotation `layerTurn` hands the browser, works out which
sticker it has become, and holds the library's own `applyMove` to putting that colour
exactly there. It also checks that nothing outside the layer moves. That is what "no
jump" means, said in arithmetic, and it covers R, L, U, D, F and B at once:

| Face | Clockwise quarter turn | Reading |
|---|---|---|
| R | `rotateX(90deg)` | carries every sticker where the model puts it |
| L | `rotateX(-90deg)` | the same |
| U | `rotateY(-90deg)` | the same, and seen in the pane |
| D | `rotateY(90deg)` | the same |
| F | `rotateZ(90deg)` | the same, and seen in the pane as F2 |
| B | `rotateZ(-90deg)` | the same |

**The physical cube has not been solved yet.** There is no cube in this session's hands,
which the chip allows for: Nick or the orchestrator does that at the gate. Everything
short of it is done, including the real solver answering in the pane and the screen cube
reaching a solved state by Jump to end.

**What else was driven in the pane.** The box with a solution in both themes (the marked
row in `--mark`, the letters in `--chip`, the holding line above them); the cube solid in
the light theme, so gate 2's gap fix holds with the box below it; the colour menu's Clear
during a solution, which emptied the box back to "Press Solve and the steps appear
here.", left the cube with its colours and one blank sticker, dropped green to 8/9 and
turned Solve off because the cube is no longer complete. The pane's storage was cleared
and the viewport reset afterwards.

**A consequence of spec C9 worth knowing.** On a complete cube every colour is already on
nine stickers, so the only paint that can change one is Clear: a tenth sticker of a
colour cannot be made. To correct a wrong colour on a finished cube, a person clears that
sticker and then paints it. That is the rule working as written, and it is what
`discard.dom.test.tsx` uses, but the spec does not say it anywhere.

**Two faults the tests found, both fixed.**

1. **A stale wait could wipe a sentence.** The view change leaves "Check the centres" up
   for two seconds, and that wait outlived its own change: pressing the button again
   inside those two seconds let the old wait clear the new change's first sentence. Each
   change now takes a number and every step of it checks that the number is still
   current. Found by the phase 2 view test going red when the timings shifted.
2. **Play kept its state in the wrong place.** The effect turned `playing` off on
   reaching the last move, which is a render asking for another render (oxlint's
   `set-state-in-effect`). Whether the cube is stepping is now worked out from the step
   and the solution, so reaching the end stops it with nothing to write down.

**Decided (code shape).**

- **Hint standing earlier in the solution steps forward** rather than doing nothing. The
  next move is already on the screen, and "just tell me the next move" is what the button
  is for (spec C13). Standing on the last move shown, it reveals one more, as the chip
  says.
- **"Done. Your cube is solved." appears when every move has been made**, not after the
  last move the box happens to be showing. The chip's wording says the latter, but in
  hint mode the cube is not solved, and saying so would be untrue.
- **The status line keeps the solver's last word** ("Solved in 19 moves.", "Your cube is
  already solved.", "The solver found no solution.") until the cube changes under it.
- **Solve and Hint have a third reason to be off**, beyond the validator's sentence and
  "Getting ready...": "Wait for the cube to stop turning." It is not in the spec.
- **The keyboard leaves space alone on a focused button.** A button answers the space bar
  itself, so pressing Solve with the mouse and then pressing space would both press Solve
  again and start playing. The arrows do nothing to a button, so they still pass, which
  is what keeps them working after a click. A radio group answers the arrows itself, so
  nothing passes from an input.
- **One `makeMove`** in the provider is the only path a move takes to the screen; step
  forward, step back and a hint all go through it.
- **The solver's answer is checked, not cast**: `isMove` in `moves.ts` says whether each
  string the worker sent back is one of the eighteen, and anything else is treated as no
  solution.
- **`Solver` gained `terminate()`**, and the provider stops the worker when it goes away.

**Reuse review.** Its finds: the three places that turned a layer and then committed the
move became one `makeMove`; `prefs.ts`'s `useRemembered` still had the trainer's unused
`show`, which gate 1 said to remove if phase 3 did not use it, and phase 3 does not.
Checked and already single: the speed numbers live only in `speeds.ts`, the keyframes
only in `turn-layer.ts`, the sentences only in `moveSentence`, the decision about which
controls are live in one place in `Controls.tsx`, and every transform string in
`transforms.ts`. No em dashes under `src/`.

**One flaky run, watched.** A full-suite run failed once while the dev server and the
pane were both busy; three targeted runs of the three timing-sensitive DOM files passed
3 of 3 afterwards, and every full run since has been green. If it returns, the files to
look at are `views.dom.test.tsx`, `keys.dom.test.tsx` and `solving.dom.test.tsx`, and the
answer is probably longer stage times rather than a `waitFor`.

**Asked of Nick.** Nothing.

**Left.** The physical cube (above), and for the orchestrator: the C9 consequence, the
"Wait for the cube to stop turning." sentence, and the 75 px downward scroll, which is
phase 4's box 4.4.

### Gate 3 findings (orchestrator, 2026-09-12)

- **Verified from the repository and the pane.** `npx vitest run`: 31 files, 166
  passed, 2 skipped, 7 to 11 seconds. `tsc -b` clean, `npx oxlint` silent, `npm run
  build` 49 modules with the worker in its own 17 kB chunk. No em dashes. All three
  commits carry the trailer. Every phase 3 box is ticked.
- **Driven in the pane at 800 by 1000 with the real solver, the tab in front.** The
  scrambled cube seeded through storage; Solve answered in 58 ms with the same 19
  moves; the first row marked; the box 283 px tall with the list scrolling inside
  it. At slow speed, Step forward ran nine web animations (233 ms of 900 when read)
  and the bottom layer was visibly part-turned in the screenshot; after the commit
  the second row was marked, the bottom row's colours had moved, and the stored
  text followed. Play at fast reached "Done. Your cube is solved." with the stored
  text all solved. Jump to start restored the entered cube. Nothing scrolled
  sideways; `scrollHeight` 1069 against 1000, which is box 4.4's.
- **The animations DO run in the pane when its tab is in front.** The builder's
  session had them stalled; this one did not. The builder's answer was right
  anyway: `turn-direction.test.ts` proves all eighteen turns in arithmetic, which is
  stronger than six eyes-on checks, and it stays.
- **The warm-up numbers were a background tab's.** On the built app served by `npm
  run preview` with its tab in front: ready 1.1 seconds after navigation, a solve in
  10 ms. The same page in a background tab: 4.8 seconds and 1.0 seconds, because a
  background tab throttles timers. Spec 7.2 now says so, and CLAUDE.md's hazards
  carry it.
- **One fix at the gate: the animation is cancelled in a layout effect.** It was a
  passive effect, whose cleanup runs after the browser paints, so the frame after a
  move committed could show the new colours still held in the old turned pose.
  `useLayoutEffect` cancels before paint. One word and a comment; the suite is
  unchanged (jsdom has no animations).
- **Rulings on what the builder left.** The C9 consequence is real and the rule is
  changed: painting over a filled sticker is always allowed, a blank sticker
  refuses a colour at nine, and phase 4 builds it as box 4.5. "Wait for the cube to
  stop turning." is now in spec 9.1. Hint standing earlier stepping forward, and
  "Done" only when every move is made, are the right readings and are now in spec
  9.3 and 8.
- **The physical cube is Nick's check.** No cube in either session's hands. It stays
  open here and is phase 5's box 5.6; Nick can do it now from `npm run dev`.
- **Read as code.** One `makeMove` for every move on screen, the play effect
  reading the live step each time, `stepping` derived rather than stored, the
  solver's answer checked with `isMove` rather than cast, `terminate` on unmount.
  The unused `show` helper is gone.
- **Passed.** Nick solved a real cube by following the screen on 2026-09-12, which
  closes phase 3's "Done when" (phase 5's box 5.6 repeats it on the installed app).
  Phase 4 is next; its chip follows this gate.
- **Raised by Nick at the same time: a second cube with non-standard colours.**
  Recorded in spec section 16 as a later phase with a design sketch; the decision
  to wait, and why, is there.
### Phase 4 - builder notes (2026-09-12)

Boxes 4.1 to 4.6 are ticked. Four commits: `9fd1304` painting over a filled sticker,
`86b91a2` the scenes, `cfa4aa2` the probe and London's `packaged-eval.mjs`, `a2ccebb`
the layout pass. The bar at the end: 33 files, 182 passed and 2 skipped in about 8
seconds, `tsc -b` clean, `npx oxlint` silent, `npm run build` clean, no em dashes
under `src/`.

**The probe, at the three viewports of spec 15.2.** Every number is
`scripts/probes/layout.js` run in the pane with the tab in front, after the layout
pass, on the `solution` scene (nineteen moves in the box), which is the tallest the
page gets. Boxes are `x, y, width, height`.

| | 800 by 1000 | 820 by 1180 | 1180 by 820 |
|---|---|---|---|
| `.app-header` | 40, 24, 720, 45 | 50, 24, 720, 45 | 254, 24, 672, 45 |
| `.picker` | 578, 73, 182, 151 | 588, 73, 182, 151 | 729, 73, 182, 151 |
| `.scene` | 200, 228, 400, 400 | 210, 228, 400, 400 | 443, 228, 280, 280 |
| `.status` | 289, 674, 221, 24 | 344, 674, 133, 24 | 513, 554, 140, 24 |
| `.box` | 40, 702, 720, 265 | 50, 702, 720, 265 | 254, 582, 657, 265 |
| `scrollWidth` / `innerWidth` | 800 / 800 | 820 / 820 | 1180 / 1180 |
| `scrollHeight` / `innerHeight` | 1000 / 1000 | 1180 / 1180 | 820 / 820 |
| `sceneSquare` | true | true | true |

The two numbers of C20 hold at all three: nothing scrolls sideways, and the scene is
square and never under 280. The page does not scroll at all at 800 by 1000: the
content comes to 991 in a 1000 window, nine to spare. At 1180 by 820 the page itself
still does not scroll, because the tall-window rule in `app.css` pins the shell and
lets `main` scroll inside it. `main` is 774 tall in 723, so 51 pixels scroll within
the shell, which is what that rule is for and what spec 4.1 allows.

Checked with the empty box as well (`blank`, `solved`, `mirrored`, `partial`): the box
is 220 rather than 265 and nothing else moves, at every viewport. Both themes at 800
by 1000, and the `scrambled` scene in both views, which load with no animation at all.
`view=far` comes up on the far side with the button already reading "Show the first
side", and the two cube transforms are exact opposites, as they should be.

**The layout pass took steps 1 and 2, not step 3.** It needed 75 pixels and found 84.

- Step 1, the gaps, 44: the header's rule 8 and 8 to 4 and 4 (8), `.screen`'s four
  gaps 8 to 4 (16), `.box` padding 12 to 8 top and bottom (8), the control row's rule
  8 and 8 to 4 and 4 (8), the holding line's margin 8 to 4 (4).
- Step 2, `SCENE_MAX` 440 to 400, 40. The cubie goes 91 to 83. Spec 4.1's table, its
  fit rule and spec 11.1 are updated.
- Step 3 was not needed. The box keeps every row it had, which matters because of the
  finding below.

**`fit.ts` was guessing, and that is why the window did not fit.** Its budget was five
estimates and three were wrong by a lot: the picker is 151 tall, not 92; the box with
a solution in it is 265, not 220; the header is 45, not 56. The estimates said a 440
scene fitted 1000 pixels of window. It did not, by 75. Every constant is now the
probe's number with the box it came from named beside it, and `fit.test.ts` carries
the numbers that budget now gives.

| | before | after | where the number comes from |
|---|---|---|---|
| `HEADER` | 56 | 45 | `.app-header` |
| `PICKER` | 92 | 151 | `.picker` |
| `VIEW_BUTTON` | 40 | 38 | the view button |
| `STATUS` | 24 | 24 | `.status` |
| `BOX_MIN` | 220 | 265 | `.box` with nineteen moves |
| `GAPS` | 40 | 20 | the header's margin and `.screen`'s four gaps |
| `SCENE_MAX` | 440 | 400 | the pass above |

**The bundle carries no scenes, and the static import was enough for most of it.**
`?scene=`, `mirrored`, `sceneCube` and `applyDevScene` are all absent from
`dist/assets/*.js` after `npm run build`. No dynamic import was needed for
`apply-scene.ts`: `App` reaches it only inside `import.meta.env.DEV`, and rollup drops
the whole module. `use-dev-scene.ts` was different, because `Shell` has to call a hook
every render, so a caller's guard would be a conditional hook. The guard went inside
instead, on the line the scene name is tested on, and what survives is an empty hook
of about ninety bytes: `useCube`, a `useRef`, and a `useEffect` with an empty body. No
scene word is in it. That is the smallest honest answer. A component rendered behind
the same constant would remove the ninety bytes and put a component in `src/dev/`,
which the chip does not want.

**What the mirrored scene shows.** Spec 15.1 says the URF corner is "rotated the wrong
way". A rotation is a twist: the corner is still a real corner, so on a complete cube
it is rule 10, "One corner is twisted", whose sentence carries no stickers to outline.
Swapping two of the three stickers instead gives the mirror image of a corner, which
is no piece in any turn, so rule 5 fires: "That corner is not a real piece. Check its
three colours.", with stickers 8, 9 and 20 outlined, which are exactly
`CORNERS[0].stickers`. Seen in the pane in both themes. The outline is a 2 px solid
rule in the theme's warning colour, and it reads clearly against every sticker colour.

**Box 4.5, painting over, seen in the pane.** On the scrambled scene, red selected,
one click on a blue sticker: the sticker went red, the status line read "There are ten
red stickers. A cube has nine of each.", ten stickers were outlined and all ten were
red, the picker showed red at 10/9 and blue at 8/9, and Solve went off. So
`checkPartial`'s rule 1 is now reachable on screen, which it never was before.

**A phase 2 fault, found by box 4.5's test and fixed with it.** A right click was
arming the flag that swallows the click a long press leaves behind. A right click
sends no click of its own, so the flag stayed armed and ate the user's next real click
on that sticker: right click a sticker, choose a colour, then click it, and nothing
happened. Only a press arms it now. The test that found it is in
`entering.dom.test.tsx` and it was shown red first.

**What was decided.**

- The refusal sentence, "Red is already on nine stickers.", lives beside `paint` in
  the provider rather than in `validate.ts`. `validate.ts` holds the rules about
  whether a cube is possible; this is the rule `paint` applies about what a click may
  do, and `paint` is the only place that refuses.
- The notice takes the status line above the solver's word and below a view change's
  sentence, and it is cleared by the next paint, Reset or view change.
- A swatch at nine keeps its count, in the faint colour, rather than losing it or
  being greyed. Grey said "you cannot have this", which is no longer true.
- `discard.dom.test.tsx` now paints with a click rather than using Clear, because the
  path it was written around (only Clear can change a complete cube) no longer exists.
- The three storage keys moved into `src/storage/prefs.ts`, which owns storage, so the
  scenes and `theme.ts` name them in one place.

**Two things the orchestrator may want to rule on.**

1. **Spec 4.1 promised five moves visible and the box shows 4.3.** `.moves` is capped
   at 8.4em, which was written for a 1.68em row; a row is actually 1.94em, because the
   move's letter is a monospace chip with a taller line box. So four rows show whole
   and a fifth shows about a third of itself. This is left as it is, and spec 4.1 now
   says so: the part row is a useful thing to see, because it says there is more, and
   making it a true five would have cost 21 more pixels the window does not have.
2. **The column is 720 wide under 900 px of window and 672 over it.** The tall-window
   rule adds `box-sizing: border-box` to `.app`, so above 900 by 700 the 720 maximum
   starts including the 24 padding on each side. It has been that way since phase 0
   and nothing looks wrong either way, but it is one name for two widths.

**Two smaller notes.** Solve's tooltip and the status line can describe the same cube
with different sentences: after painting red over blue, the line said rule 1 ("ten red
stickers") and the tooltip said rule 4 ("An edge cannot have red and orange"). Both are
true. The line reports the first thing wrong while entering, the tooltip reports what
`validate` says. And the nine pixels of headroom at 800 by 1000 were measured in a
browser; the Tauri window's 1000 may not all be page, so phase 5 should measure it
again before trusting it.

**A fourth pane lesson, and it is a nasty one.** After navigating to a URL that changes
the theme, the pane's screenshot kept showing the PREVIOUS page's frame, for minutes,
through scrolls and waits and repeated captures, while `getComputedStyle` said the page
was light. A real click on the theme toggle made it capture properly. So a screenshot
from this pane is not evidence on its own: read the computed styles as well, and if the
two disagree, believe the styles and force a repaint with a click.

**Phase 3's flaky test is understood and fixed, not re-run until green.** It failed
once here, in `keys.dom.test.tsx`, with the dev server and the pane both busy, and the
failing run took 2.9 seconds. The cause is `waitFor`'s default one-second ceiling. The
assertion waits for a whole nineteen-move solution to play, and although `speedScale`
is 0, each move is still a timer the effect sets, a turn that waits, and a render
between them: about forty turns of the event loop, a tenth of a second when the machine
is quiet. So the two tests that play a solution through now pass `PLAY_THROUGH` from
`src/test/dom.tsx`, which is five seconds with the reason written beside it. Nothing
pays that unless the machine is loaded, and a test that has really hung still fails.
Eight runs since, three of them the whole suite: all green.

**What was asked of Nick.** Nothing.

**The reuse and duplication review** found one fork and one judgement call. The fork:
`sceneFromLocation` needed "one of a fixed set of words, or a fallback", which
`readOneOf` already did for storage, so the pure half is now `oneOf` in `prefs.ts` and
both ask it. The judgement call: `applyMoves(solved(), FIXED_SCRAMBLE)` is written out
in six places, five of them phase 3 test files and the sixth `scenes.ts`. It was left
alone on purpose. It is not an algorithm forking, it is one call to two named exports,
and the only single home that would serve both would have `src/dev` importing test code
or the tests importing dev code. Either is worse than the line.

### Gate 4 findings (orchestrator, 2026-09-12)

- **Verified from the repository and the pane.** `npx vitest run`: 33 files, 182
  passed, 2 skipped, 9 to 11 seconds. `tsc -b` clean, `npx oxlint` silent, `npm run
  build` 52 modules with no warning, and `dist/assets/*.js` carries none of
  `scene=`, `mirrored`, `sceneCube`, `applyDevScene` or `useDevScene`. No em dashes.
  All five commits carry the trailer. `packaged-eval.mjs` diffs clean against
  London's with the origin line removed. Every phase 4 box is ticked.
- **The probe re-run at the three viewports gives the builder's table exactly.**
  With the `solution` scene at 800 by 1000: `scrollHeight` 1000 against 1000, the
  box 265 tall, nineteen rows, the list 134 of 581 tall with rows of 30.6 px. At
  1180 by 820 the page itself does not scroll and `main` scrolls 51 px inside the
  shell. At 820 by 1180 nothing scrolls. The scene is square and never under 280.
- **The scenes work as designed.** The `solution` scene presses Solve once the
  solver is ready (4.5 s on the dev server, which serves the solver unminified; 1.1
  s on the built app at gate 3). The `mirrored` scene shows "That corner is not a
  real piece. Check its three colours." with stickers 8, 9 and 20 outlined, in the
  light theme, which is the right reading of the spec's "rotated the wrong way";
  spec 15.1 is amended to say swapped. The `view=far` scene loads already turned
  with "Show the first side" on the button and no animation.
- **Rulings on the two things left.** Four rows and a part row is accepted, and the
  builder's spec 4.1 wording stands. The column's two widths were a real fault: the
  tall-window rule made it 672 above 900 px and 720 below. Fixed at the gate with
  one rule (`box-sizing: border-box` and a max-width of 720 plus the padding at
  every width, the media block's own `box-sizing` removed): the header and the box
  now measure 720 at all three viewports, and 800 by 1000 is unchanged. Spec 4.1's
  column row says so.
- **Two good finds by the builder.** The fit rule's budget was guesses, three of them
  wrong by a lot, and is now measured numbers with their source named. And a right
  click was arming the long press's click-swallowing flag, so the next real click on
  that sticker did nothing: a phase 2 fault, found by a phase 4 test shown red first.
- **Passed.** Phase 5 is next: the Windows app and the installer. Its chip follows
  this gate. Note for it: the nine pixels of headroom at 800 by 1000 were measured in
  a browser, and the Tauri window's 1000 may not all be page.

### Phase 5 - builder notes (2026-09-12)

Boxes 5.1 to 5.5, 5.7 and 5.8 are ticked. 5.6 is Nick's. Three commits: `7544785` the
wrapper and the hook, `8ad5de3` the icon and version 1.0.0, and the docs commit this
note is part of. The bar at the end: 33 files, 184 passed and none skipped in about 7
seconds, `tsc -b` clean, `npx oxlint` silent, `npm run build` clean, no em dashes
under `src/` or `src-tauri/`.

**What was built.** `src-tauri/` is the trainer's, with this app's names, no plugins
and one folder. The two plugin crates, the two `.plugin(...)` lines and every `fs:`
and `dialog:` permission are gone, because Cuber reads and writes no files: everything
it remembers is in `localStorage` inside the window's own WebView2 profile. The
capability file grants `core:default` and nothing else. The window is declared in
`tauri.conf.json` with `"create": false` and built in `lib.rs` from that same
declaration, which is what lets the profile sit in `%LOCALAPPDATA%\Cuber Data\WebView2`
rather than in a folder named after the bundle identifier.

**The installer.** `npm run tauri build`, with `%USERPROFILE%\.cargo\bin` put on the
path first. The Rust side compiled from scratch in 2 minutes 45 seconds.

| What | Where | Size |
|---|---|---|
| The installer | `src-tauri/target/release/bundle/nsis/Cuber_1.0.0_x64-setup.exe` | 1,163,504 bytes (1.11 MB) |
| The executable | `src-tauri/target/release/cuber.exe` | 3,111,424 bytes (2.97 MB) |

`Cargo.lock` is committed, as the trainer's is.

**The uninstall hook, all four cases.** `node scripts/check-uninstall-hook.mjs`
compiles the shipped macro text against a scratch folder and runs the program four
times:

```
      the program saw ticked=1 update=0
PASS  ticked, ordinary uninstall: wanted gone, got local=gone
      the program saw ticked=1 update=1
PASS  ticked, but an upgrade: wanted present, got local=present
      the program saw ticked=0 update=0
PASS  not ticked, ordinary uninstall: wanted present, got local=present
      the program saw ticked=0 update=1
PASS  not ticked, and an upgrade: wanted present, got local=present
All four cases behaved.
```

Only the ticked ordinary uninstall removes anything. The guard is what stops a version
bump from deleting the user's remembered cube.

**The built window, driven and measured.** Started with
`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS="--remote-debugging-port=9333"` and read
through `scripts/packaged-eval.mjs`.

- `document.title` is `Cuber`. `.app-version` reads `v1.0.0`.
- `innerWidth` 800 and `innerHeight` 1000 exactly. **The window's frame takes none of
  the 1000**, which was the open question phase 4 left: `outerHeight` is 1001 to
  `innerHeight`'s 1000, and Tauri's 800 by 1000 is the page. `devicePixelRatio` is
  1.5, because the display is at 150 per cent, and the CSS pixels are still 800 by
  1000. WebView2 is Edge 152.
- **The solver.** With a blank cube Solve stays off for a reason that is not the
  solver ("Fill in every sticker. 48 to go."), so readiness was measured with the
  scrambled cube seeded through `localStorage` and the page reloaded. The polling
  script attached 1295 ms after the page loaded and found Solve already enabled, so
  the solver was ready **within 1.3 seconds**, which is an upper bound and agrees
  with the 1.1 seconds measured at gate 3 in a fronted browser tab. Pressing Solve
  answered in **28 ms** with nineteen moves and "Solved in 19 moves.". The worker
  runs inside WebView2.
- **The layout probe in the installed window**, with those nineteen moves in the box
  (`x, y, width, height`):

| | the installed window |
|---|---|
| `.app-header` | 40, 24, 720, 45 |
| `.picker` | 584, 73, 176, 148 |
| `.scene` | 200, 225, 400, 400 |
| `.status` | 330, 670, 140, 24 |
| `.box` | 40, 698, 720, 263 |
| `scrollWidth` / `innerWidth` | 800 / 800 |
| `scrollHeight` / `innerHeight` | 1000 / 1000 |
| `sceneSquare` | true |

  C20 holds and the page does not scroll. The column is 985 tall in a 1000 page, so
  there are **fifteen pixels to spare**, six more than the browser's nine: WebView2
  draws the picker 148 rather than 151 and the box 263 rather than 265. The moves
  list shows 134 px of 588, which is the four rows and a part row that gate 4
  accepted. Spec 11.1 now carries these numbers.
- **The screenshot.** `packaged-eval.mjs --shot` wrote a 1200 by 1500 PNG (800 by
  1000 at 1.5) to the session's scratch folder, not committed. It shows the header
  with "Cuber v1.0.0", Reset cube, Solve, the bulb and the Light toggle; the picker
  with all six colours at 9/9 and red selected; the cube corner-on with no clipping;
  "Show the other side"; "Solved in 19 moves."; and the box with the five controls,
  the three speeds, the holding sentence and the moves, row 1 marked green. Nothing
  is cut off at the bottom but the fifth move row, by design.
- **The profile folder.** After the window closed, `%LOCALAPPDATA%\Cuber Data` holds
  exactly one thing, `WebView2`. That is `lib.rs`'s choice proved on disk: the folder
  is named for the app, not for the bundle identifier. The drive's `localStorage` was
  cleared before the window closed, so Nick's first run of the installed app starts
  from a blank cube rather than this session's scrambled one.

**Two contradictions found, both small, both decided here.**

1. **Spec 11.2 described the icon as "a corner-on cube of nine visible stickers in the
   six colours".** A corner-on cube shows twenty-seven stickers, nine on each of three
   faces, and three faces can show at most three colours. The chip asked for the
   twenty-seven: white on top, green on the left, red on the right. That is what was
   drawn, and spec 11.2 is reworded to say it. The six colours still appear on the
   cube the app draws, which is probably where the sentence came from.
2. **Spec 17's item 2 says "a tenth sticker of a colour is refused", which C9 half
   changed at gate 3.** A tenth is refused on a BLANK sticker and allowed over a
   filled one, which is what makes the validator's first rule reachable and lets a
   user correct a mistake by painting over it. `docs/acceptance.md` records item 2 as
   passed with that note rather than quietly rewording spec 17, because the spec's
   section 17 is Nick's acceptance list and the orchestrator owns it.

Also: the chip's step 5 named the acceptance items as "8's install and uninstall" and
"item 9, the iPad". Spec 17 has no iPad item, and it is item 9 that is Windows and
item 8 that is Remembered. The walk follows spec 17's real numbering.

**One more gap, left alone.** `.node-version` says 22.12.0 and `CLAUDE.md` repeats it,
but the node on this machine is 20.20.2, in both shells. Everything is green on it:
the suite, `tsc -b`, `npm run build` and the whole Tauri build. Changing either number
is a ruling rather than a repair, so both are left as they are and the fact is written
down here.

**What was decided.**

- The screenshot went to the session's scratch folder rather than `%TEMP%` itself.
  Both are temporary and neither is committed; the scratch folder is this session's
  and gets cleaned up with it.
- `build.rs` carries no `Origin:` line. It is three lines of Rust with no header
  comment, and C16's origin line goes at the top of a header comment. A comment added
  to say "this file is copied" would be half the file.
- The check script's fixture file is `settings.json` rather than the trainer's
  `progress.json`. It only has to exist, so it may as well name something this app
  could plausibly have written.

**What was asked of Nick.** Nothing.

**What is left.** Box 5.6, which is his: install, open, enter his son's cube, solve
it, close and reopen to see the cube remembered, then uninstall with the box ticked
and check that `%LOCALAPPDATA%\Cuber Data` has gone. His date goes in box 5.6 and in
`docs/acceptance.md` item 8.

**The reuse and duplication review** found one repeated literal and left it repeated on
purpose. `Cuber Data` is written out three times: `LOCAL_FOLDER` in
`src/storage/paths.ts`, `LOCAL_FOLDER` in `src-tauri/src/lib.rs`, and
`APP_LOCAL_FOLDER` in `src-tauri/installer-hooks.nsh`. Three languages, two of them
compiled separately and the third compiled by NSIS at install time, so there is no
single home they could share. What they get instead is a comment each naming the other
two, which is what the trainer does and is the reason its rename was survivable. The
hook's own comment says why it is not `${PRODUCTNAME}`: a deletion that followed a
renamed product would be a deletion of the wrong folder. Nothing else new is
duplicated; `packaged-eval.mjs` and `check-uninstall-hook.mjs` are copies of the
trainer's with their origin lines, and the probe is the one from phase 4, unchanged.

### Gate 5 findings (orchestrator, 2026-09-12)

- **Verified from the repository.** `npx vitest run`: 33 files, 184 passed, none
  skipped, 7.5 seconds. `tsc -b` clean, `npx oxlint` silent. Version 1.0.0 in all
  three files. No em dashes under `src/`, `src-tauri/` or `scripts/`. All three
  commits carry the trailer. Every wrapper file diffs against the trainer's as its
  origin line says: the names, no plugins, one folder, and comments rewritten for
  Cuber where they spoke of the trainer's data. `build.rs` is identical.
- **The uninstall check re-run here: all four cases behaved**, and only the ticked
  ordinary uninstall removed the scratch folder.
- **The built window driven from this session** with the debug port and
  `packaged-eval.mjs`: title `Cuber`, header `v1.0.0`, page 800 by 1000 at a device
  pixel ratio of 1.5, storage empty on open (the builder's clean-up held). With the
  scrambled cube seeded, Solve was enabled within the three seconds the script
  waited, answered in 28 ms with nineteen moves, and the probe gave the builder's
  table to the pixel: `scrollHeight` 1000 against 1000, the box 263, the scene 400
  square. The screenshot shows the whole screen with nothing clipped, the first row
  marked, and the fifth row part-shown. Storage cleared and the window closed;
  `%LOCALAPPDATA%\Cuber Data` holds only `WebView2`.
- **The icon** is the corner-on cube as drawn: white top, green left, red right, on
  the dark rounded ground. Spec 11.2's "nine visible stickers in the six colours"
  was wrong and the builder's rewording stands.
- **Rulings on what the builder left.** Spec 17 item 2 now says a tenth sticker is
  refused on a blank sticker and allowed over a filled one, which `acceptance.md`
  item 2 already recorded. `.node-version` stays at 22.12.0 (it is what Cloudflare
  Pages will read in phase 6 and matches the trainer's) and the local node 20.20.2
  is written into CLAUDE.md's toolchain line beside it, with the cargo PATH fact.
- **Passed, with box 5.6 open for Nick.** The steps are in the report below this
  gate and in `docs/acceptance.md` items 8 and 9. Phase 6 waits for his word. This
  repository has no remote: pushing to a private GitHub repository is his step
  (spec Q15) whenever he wants a copy off this machine.

### Phase 6 - builder notes (2026-09-12)

Boxes 6.1 to 6.5 and 6.7 are ticked. 6.6 is Nick's. Three commits: the icons, the
service worker with the update banner, and version 1.1.0, plus the docs commit
these notes are part of. The bar at the end: 36 files, 191 passed and none
skipped in 7.7 to 8.5 seconds, `tsc -b` clean, `npx oxlint` silent, `npm run
build` clean, no em dashes under `src/`.

**What was built.** `vite-plugin-pwa` in Conquest's shape writes the manifest and
a service worker that stores the whole app. `useUpdate.ts` is Conquest's byte for
byte: nothing in it was about Conquest. `updates.ts` is Conquest's cut to ONE
notice, because Conquest's second notice exists to warn that a game held in
memory will be lost and Cuber's cube is in storage (spec 10), so there is nothing
to warn about. `UpdateWatch` is new and is the only caller of `useUpdate`, so the
shell can leave the whole thing out inside the Tauri window with one condition on
the component rather than a condition inside a hook.

**The suite got slower by about half a second, and gained seven tests.** It was
33 files, 184 tests, 7.19 s before this phase and is 36 files, 191 tests, 7.7 to
8.5 s after it. Two runs back to back varied by 0.8 s, which is more than the
plugin costs, so the honest reading is that the plugin is not measurably slower
and the extra time is the extra tests. Well under the twenty-second rule either
way.

**The build, and the numbers box 6.4 asked for.**

| What | Value |
|---|---|
| Precache entries in `dist/sw.js` | 17, 332.78 KiB |
| Unique entries in the browser's cache | 11 |
| The solver's chunk | `assets/worker-D1sGLpjM.js`, 17.36 kB, in the precache |
| `dist/index.html` | carries `<link rel="manifest" href="/manifest.webmanifest">` |

Seventeen listed and eleven cached is not a fault. `includeAssets` names the
three icon files and the glob picks up the same files again, so six entries are
listed twice with the same revision and workbox keeps one of each. It would only
be an error if the same URL were listed with DIFFERENT revisions, which is what
workbox refuses. Conquest has the same shape. Left as it is rather than trimming
`includeAssets`, because the list is what makes the intent readable: these files
are wanted offline whether or not a glob happens to catch them.

**The offline proof, in the pane with the tab fronted.** `npm run preview` on
5191, the page opened, the worker registered, and after one reload
`navigator.serviceWorker.controller` was `http://localhost:5191/sw.js`. The
scrambled cube was seeded through `localStorage` and the page reloaded. Then the
server was **stopped** (`curl` to 5191 got nothing at all), and the page was
reloaded again:

- It opened. Title `Cuber`, header `v1.1.0`, 54 stickers drawn, the remembered
  cube on them.
- Solve was already enabled, so `initSolver` had run. **That is the part that
  matters**: the app opening offline only proves the HTML and the main bundle
  were stored, and Solve answering proves the solver's own chunk was too.
- Solve answered "Solved in 19 moves." with the nineteen rows, the first marked.
- Step forward moved the mark to row 2, turned the cube and wrote the new cube
  back to storage, all with no server.

Afterwards the pane's `localStorage` was cleared, the registration unregistered
and the caches deleted, so a later phase's drive does not meet this build.

**The banner, seen both ways and in both themes**, on the dev server at
`http://localhost:5190/?pretendUpdate`. A bar across the bottom of the page:
"A new version is ready" over "Your cube and settings are remembered, so loading
it loses nothing.", with "Not now" and "Load it" at the right.

- **Not now** removed the bar and did not reload. `.update-watch` stayed mounted.
- **Load it** reloaded the page, proved by a value stamped on `window` beforehand
  being gone afterwards. The theme came back from storage, which is the promise
  the words make. The bar came back too, because `?pretendUpdate` is still in the
  address: a real waiting version would be gone.
- The colours are this app's variables in both themes, read from
  `getComputedStyle` rather than from a picture: dark gives the bar `#1c1f24`
  (`--surface`) with a `#2a2e35` (`--line`) top edge, `#e6e6e6` (`--text`)
  heading, `#9aa0a6` (`--text-dim`) detail and a `#2f4a33` on `#4b7a52`
  (`--accent-solid` and `--accent-edge`) Load it. Light gives white, `#d8d4cc`,
  `#1f2124` and the pale `#dcecdd` accent.
- No service worker registers on the dev server at all (`getRegistrations()` was
  empty), which is `devOptions: { enabled: false }` doing its job.

**The layout probe at 800 by 1000 with the banner showing**, light theme,
nineteen moves in the box (`x, y, width, height`):

| | the browser at 800 by 1000 |
|---|---|
| `.app-header` | 40, 24, 720, 45 |
| `.picker` | 578, 73, 182, 151 |
| `.scene` | 200, 228, 400, 400 |
| `.status` | 330, 674, 140, 24 |
| `.box` | 40, 702, 720, 265 |
| `.update-bar` | 0, 925, 800, 75 |
| `scrollWidth` / `innerWidth` | 800 / 800 |
| `scrollHeight` / `innerHeight` | 1000 / 1000 |
| `sceneSquare` | true |

C20 holds and the page does not scroll, sideways or down, with the banner up. The
bar is `position: fixed`, so it takes none of the page's height and the fit rule
measures exactly what it measured before. The five column boxes are phase 4's
numbers unchanged, which is the point of recording them: the banner changed
nothing.

**What the bar does cover.** The box ends at 967 and the bar starts at 925, so
while the bar is up it hides the last 42 px of the box, which is the part-row of
the moves list. The controls are at the top of the box and are never covered, the
list scrolls inside itself, and "Not now" removes the bar. That is the trade a
fixed bar makes and it is the one Conquest makes too. It was measured rather than
assumed.

**Two small contradictions, both decided here.**

1. **Box 6.3 quotes the notice as "Your cube is remembered, so loading it loses
   nothing."** and the chip's "The pieces, exactly" says "Your cube and settings
   are remembered, so loading it loses nothing." The chip's wording is built,
   because it is the later and the more accurate of the two: the theme and the
   speed are remembered as well as the cube, and a promise that named only the
   cube would be a smaller promise than the app actually keeps.
2. **`virtual:pwa-register/react` cannot be imported under vitest here**, which
   the chip anticipated. Vitest resolved it to
   `file:///@vite-plugin-pwa/virtual:pwa-register/react` and then refused to load
   that as a filename. Because the shell reaches the import, this failed all
   FOURTEEN DOM test files, not just the ones about updating, which is worth
   knowing: a broken virtual module looks like the whole DOM suite breaking. The
   chip's `vi.mock` in `src/test/dom-setup.ts` fixes it, with a comment, and
   `docs/testing.md` now has a paragraph under "What is faked, and why" saying
   why the stand-in reports no update waiting.

**What was decided.**

- `make-icons.mjs` reads `public/icon.svg` and makes the square variant by
  replacing `rx="160"` with `rx="0"` in the SVG text, and throws if that string
  is not there. A string replacement is a blunt instrument, but the alternative
  was a second drawing of the cube, and a loud failure on a changed drawing is
  better than a silently rounded Apple icon nobody notices until it is on the
  Home Screen with its corners clipped twice.
- The icon script no longer writes `icon.svg`. Conquest's did, because Conquest's
  script DRAWS the icon. Cuber's icon was drawn at phase 5 and this script only
  resizes it, so writing over its own input would be a way to lose the drawing.
- `Cargo.lock` was re-synced by cargo rather than left at 1.0.0. Only the one line
  changed, and a lock that disagrees with its manifest until the next Windows
  build is a puzzle waiting for whoever runs that build.
- `UpdateBanner`'s `aria-label` is the notice's own heading rather than a second
  copy of the words, so a change to the heading cannot leave the label behind.
- The banner's CSS is in px rather than Conquest's rem, matching the rest of
  `app.css`, and the safe-area padding is kept: on an iPad the bar sits above the
  home indicator the way the page's own padding does (spec 4.2).

**What was asked of Nick.** Nothing.

**What is left.** Box 6.6, which is his, and it needs the site published first.
`docs/cuber-deploy.md` has his five steps in order: create the GitHub repository,
make the Cloudflare Pages project, add it to
the Home Screen, then aeroplane mode and a real cube. The date goes in box 6.6
and in `docs/acceptance.md` under "The iPad walk".

**The reuse and duplication review.** One notice (`updateNotice`), one banner
(`UpdateBanner`), one caller of `useUpdate` (`UpdateWatch`), one drawing of the
icon (`public/icon.svg`, resized here and by `npx tauri icon`, never redrawn).
The one repeated literal is the ground colour `#16181c`, now in three files:
`--ground` in `src/index.css`, the `theme-color` meta in `index.html`, and the
manifest's two colours in `vite.config.ts`. There is no single home available:
the meta is parsed before any CSS runs and the manifest is JSON written at build
time, so neither can read a variable. This is the same shape as phase 5's `Cuber
Data` in three languages and gets the same remedy, a comment in each naming the
others and saying what drift would look like. Nothing else new is duplicated.

### Gate 6 findings (orchestrator, 2026-09-12)

- **Verified from the repository.** `npx vitest run`: 36 files, 191 passed, 7.6
  seconds. `tsc -b` clean, `npx oxlint` silent. Version 1.1.0 in all three files. No
  em dashes. All four commits carry the trailer. `useUpdate.ts` diffs clean against
  Conquest's with the origin line removed. `npm run build` writes the manifest and
  `sw.js`, `index.html` links the manifest, and the precache names eleven distinct
  files (seventeen entries, six of them twice with the same revision, as the notes
  say), the solver's `worker-*.js` among them. The worker registers a navigation
  route bound to `index.html`, exactly as Conquest's does. The icons are the cube,
  the Home Screen one square-cornered. The deploy document is a faithful adaptation
  with every account step marked as Nick's, and it starts with creating the
  repository because there is no remote.
- **The offline proof, in this session's pane, was two-thirds reproducible and
  then the pane stopped cooperating.** With the worker in control (eleven cached
  entries) and the server process killed, fetches from inside the loaded page
  returned the main script, the stylesheet, the manifest and the solver's chunk
  from the worker, and a `Worker` started from the cached chunk answered `ready`
  with no server. So the mechanics that make the iPad work with no internet are
  proven here. The page entry itself (`/index.html`) failed to fetch in that run,
  and a reload with the server dead was refused at the pane's own level ("the last
  page load in this tab failed"). Attempts to isolate that met the pane in a state
  where a fresh tab registered no worker and reported itself hidden, so it is not
  known whether the page-entry failure was the worker or the pane. Two things
  weigh against it being the worker: the builder's session reloaded with the server
  stopped and solved, and the configuration is Conquest's, which is proven on a
  real iPad. **Nick's box 6.6 is the decisive test and is already the phase's "Done
  when".** If the app does not open in aeroplane mode, the first place to look is
  the `index.html` precache entry and its revision, and the check to make is
  `caches.match('index.html?__WB_REVISION__=<revision from sw.js>')` from the page.
- **A pane lesson, added to CLAUDE.md.** `preview_stop` and the pane's `navigate`
  both refuse a dead server, so an offline check has to stop the server process
  itself and reload from inside the page; and a pane that reports
  `document.visibilityState` as hidden registers no worker and stalls its timers.
- **Read as code.** One notice, one banner, one caller of the hook, rendered only
  off the desktop with a test for both sides; the `vi.mock` of the virtual module
  in `dom-setup.ts` with its reason; the icon resized from the one drawing and a
  loud failure if the drawing changes shape. The banner's shadow is a black at
  30 percent, which the phase 2 menu avoided as "a seventh colour"; accepted here,
  because a bar over content has to read as over it, and black is not a colour of
  the palette.
- **Passed for the build, with box 6.6 open for Nick**, whose steps are in
  `docs/cuber-deploy.md` in order: the repository, the Cloudflare project, the
  domain, the Home Screen, aeroplane mode.

### After phase 6 - the layer turned about the wrong point (2026-09-14)

**Nick, watching the solution play: "the rotating animations of the cube moves are
out of alignment with the cube."** He was right, and it had been wrong since phase
3. One line of CSS fixes it.

**What was wrong.** `.cube` is a zero-size point at the scene's centre and a
`.cubie` has no `left` or `top`, so a cubie's border box starts at that point and
runs one cubie down and right. Its default `transform-origin` is the middle of
that box, which is half a cubie away from the cube's own axes in both x and y.
`cubieTransform` puts the layer rotation first in the chain, so the nine cubies of
a turning layer swung about that displaced point: the layer arced off the cube and
came back, and the picture jumped when the move committed.

**Why nothing caught it.** Translations are unaffected by `transform-origin`, so
the cube at rest was drawn perfectly and every screenshot through phases 2 to 6
looked right. `transforms.test.ts` checks the transform STRINGS, which were
correct. `turn-direction.test.ts` checks the DIRECTION of all eighteen moves in
arithmetic, and it is correct too, but it turns each place about the cube's centre
and so quietly assumed the very thing that was untrue. The gap was not in any
file's logic: it was in a CSS default that no test in this project can see, since
jsdom has neither layout nor a cascade. The plan's rule 7 says to look at what a
person can see, and this is the shape of thing that rule exists for.

**Measured in the pane, at a 59 px cubie.** A turn about the cube's own axis must
map the nine places of a layer onto themselves. With the old origin the nine
landed 26 to 34 px from any real place, and two of them nearest the same place,
which no rotation about a real axis can do. With `transform-origin: 0 0` all three
axes give an exact permutation: nine cubies onto nine distinct places, worst miss
2.1 px, which is what perspective costs an axis-aligned bounding box of a
projected 3D box (the F layer, whose cubies all share a depth, misses by 0.00).

Seen as well as measured. Held at a full 90 degrees, the old origin shows the
bottom layer slid down and left with a dark band open between it and the middle
layer; the fix shows a solid cube, flush on every face, indistinguishable from a
settled one. That is what the end of a turn has to look like, because the next
thing that happens is the commit, and the commit is only invisible if the turned
pose already matches the drawing that replaces it.

**One thing that looks like a fault and is not.** Half way through a turn the
layer looks gappy, and you can see through it. That is spec C4 working as
designed: a cubie carries only the stickers on its OUTSIDE, so the faces that
turn to point outwards mid-turn do not exist, and `backface-visibility: hidden`
hides the ones now facing away. It is there with the fix and without it. Worth
knowing before someone "fixes" it by drawing the cube's inside.

**The fix.** `transform-origin: 0 0` on `.cubie` in `scene.css`, with a comment
saying what it is load-bearing for. `turn-direction.test.ts` gains a test that
reads `scene.css` and fails if the rule goes, because its own arithmetic depends
on it and nothing else in the suite can. That is a weak check of a strong
assumption, and better than the nothing that was there. Shown red against a
mutant that removed the line before it was trusted.

Nothing else changed. No direction, no sign, no transform string, and no
behaviour the model can see: the suite was green before and after, which is
itself the point. This was never a bug the tests could have had an opinion about.

### Phase 7 - three methods (2026-09-14, version 1.2.0)

Built from `chips/phase-7-three-methods.md` on `main`, five commits on top of
`8366511`. The suite went from 36 files and 191 tests to 40 files and 236 tests,
and from 7.7 to about 12 seconds, of which the 200-cube beginner run is four.

| Commit | What |
|---|---|
| `bfe707c` | Name the methods and widen the solver's reply |
| `8ffc032` | Find the fewest moves the two-phase method can |
| `ab1d5bf` | Solve layer by layer with the beginner method |
| `61efb5d` | Choose the method in the box, with stages |
| this one | Set version 1.2.0 with three solving methods |

**What the methods do, measured.** On the fixed scramble, which is ten turns: quick
19 moves, fewest 10, beginner 146. A three-turn scramble under fewest moves gives
exactly those three turns undone, `F' U' R'`. Ten random cubes under the beginner
method: 141 to 192 moves, 167 on average. The numbers are in `docs/acceptance.md`
under "Three methods".

**One thing the plan had wrong about the library.** The chip's verified facts said
`solve(maxDepth)` "returns the first solution found, or `''` when none fits". It does
not: when nothing fits it leaves its own `solution` null and then reads `.length` off
it, so a six-turn cube asked for a one-move answer throws a TypeError out of
`solveUpright`. The worker has caught that since phase 1 for exactly this reason, and
`tryDepth` in `fewest.ts` now catches it at the one place that can tell an empty depth
from a real fault: the quick call after the loop is deliberately not wrapped. The
three undo tests were red on this before the catch went in.

**Where the plan's shape did not fit: stage 7.** Spec 7.5 gives stages 4 to 7 the same
treatment, "twelve items of the stage's macro plus the three U turns". That works for
stages 4, 5 and 6. It cannot work for stage 7: four corners, each needing up to four
goes of the twist move with a turn of the top between them, is a sequence of up to
twenty items over five choices, and a breadth-first search of that does not finish in
any time worth waiting. The guide does not search either. So stage 7 is the guide's own
loop: twist the corner at the front-right until it is right, turn the top, and go again.
`solveStage` still does all the searching; it is just called five times rather than once.

The test for "right" is that the corner in that slot shows the top colour on top, and
that is safe on its own rather than by luck. The twist move leaves a BOTTOM corner in
that slot after an odd number of goes (verified: `URF<-DFR`), and no bottom corner
carries a top-colour sticker at all, so the test can only pass after whole pairs. That
is what the specification means by "done in pairs". The arithmetic also says why the
first two layers come back at the end and not before: each pair twists one top corner
and turns three of the lower edges, and the four top corners' twists add to a multiple
of three, so the total number of goes is a multiple of six and both effects cancel
exactly. The box's sentence, "the cube looks broken until the last corner; that is
normal", is the same fact in words.

**What made the search finish.** The first version was a plain breadth-first search
that looked at each whole cube once. It solved every cube, but about one cube in fifty sent the
fourth cross edge four or five moves deep, which is 18^5 sequences, and a 200-cube run
swung between 9 and 27 seconds. Two changes fixed it, both of which say something true
about cubes rather than being tricks:

1. **A goal knows what it can tell apart.** A stage about four edges cannot see the
   other sixteen pieces, so two cubes whose four edges sit the same way are the same
   cube as far as that stage goes, and a face turn keeps them the same, because a turn
   moves whole pieces and where a piece goes depends only on where it was. Marking the
   rest out bounds the search by the places four edges can be rather than by 18 to the
   power of the depth. 200 cubes went from 9 to 27 seconds to a steady 4.4, and the
   worst single cube from seconds to 98 ms.
2. **Two turns of one face in a row are one turn of that face**, so a shortest answer
   never has them. Skipping them took 4.4 seconds to 3.7. It applies to plain moves
   only: a named sequence beginning with the face the move before ended on is an
   ordinary thing to do.

The suite's test asserts the run is under eight seconds rather than the four it takes,
because it is a test about solving cubes and should not fail when the machine is busy.
The four is recorded here and in the test's own comment.

**The cube moved up beside the picker (Nick, 2026-09-14).** The Method fieldset does
not fit beside the buttons and Speed at 720 wide, so the control row wraps and the box
grew 51 pixels, which the 800 by 1000 window did not have: with a nineteen-move
solution the page scrolled by 42. Three ways out were put to Nick - a smaller cube, a
shorter list of moves, or a page that scrolls - and he asked a better question than any
of them: can the cube move up into the empty space to the left of the picker? It can.
The picker is 151 tall and the cube is never shorter than 280, so side by side the
picker costs the page no height at all, and `fit.ts` takes its width instead. Seeing
it, he then moved the "Show the other side" button from under the cube to under the
picker, which is the same trick again: it too now costs width rather than height.

Together those two give back 151 + 38 and two of the gaps. The Windows window has about
150 pixels spare where it had 9, and the cube is bigger at every viewport than it was
before the phase, not smaller: an iPad held sideways gets 375 where it used to get 280,
the smallest allowed, and no longer scrolls at all. The 400 cube in the Windows window
is now held there by spec 4.1's ceiling rather than by the room, so if anyone wants a
bigger cube, that ceiling is the number to argue about.

Spec section 4 was updated to match, drawing and all, rather than left to disagree with
what the app does: it is Nick's ruling, and a specification that says the button is
under the cube would send the next session to put it back.

The cube is not flush against the left edge, because `.scene` carries `margin: 0 auto`
from phase 2 and centres itself in the space the row leaves it. It looks balanced and
it was left alone, but it is worth knowing that the position is that margin's doing and
not the row's.

**Three gaps between the documents and what was built, none of them blocking.**

1. **"in five seconds" is not how long it waits.** A fully scrambled cube under fewest
   moves takes 7.8 seconds before the status line says "No shorter answer was found in
   five seconds, so this is the quick one." The budget is checked BEFORE each depth, as
   spec 7.4 says, so the depth already running when the clock passes five seconds runs
   to its end, and there is no way inside the library to stop a search part way. The
   sentence is the specification's words and was left as it is. If it bothers anyone,
   the honest fix is to change the words, not the clock.
2. **Stage 7's limit of twelve** in spec 7.5's table does not apply, for the reason
   above. The limits that are in force: stage 1, six moves per edge; stages 2 and 3,
   eight items per piece; stages 4 to 6, twelve items; stage 7, four goes of the twist
   move per corner and one turn of the top at the end. No cube of the 200 has ever come
   near any of them.
3. **"The white cross was already there"** is the specification's one example of a
   skipped stage's line. Generating that shape for all seven gives "The yellow corners
   in place was already there", which is not English. Each stage carries its own
   sentence instead: "The white corners were already in place", "The middle layer was
   already done", and so on. The words are in `WORDS` in `beginner.ts`.

**Decisions of code shape, taken here.**

- `beginner.ts` works in facelets, not in coloured cubes. A sticker is in place when
  its letter is the letter of the face it sits on, which is exactly the specification's
  "carries the colour of that sticker's face in the scheme" once colours have become
  letters, and `SOLVED_FACELETS` is that test one character at a time. The search turns
  a cube a few thousand times per solve and could not afford to go through colours and
  the validator each time.
- So `moves.ts` gained `turnFacelets`, and `applyMoves` now goes through it too: one
  home for turning a cube through the library (C6), with a facelet door on it. Nothing
  else in the app reaches the library's `move`.
- `Stage` in `src/solver/solver.ts` is the solver's stage; `Stage` in
  `src/ui/transforms.ts` is what the cube is turned to. The two files that handle both
  import the solver's as `SolutionStage`. The alternative was renaming a phase 2 type
  the chip put out of scope.
- The box's `.speeds` CSS became `.choices` and Method uses it too: the same fieldset
  twice is one home, not two.
- `Label` carries one string, "<name>: <letters>", as the protocol says. The box splits
  it at the first colon so the letters get the fixed-width look the moves have, and the
  colon is put back in CSS. A label with no colon renders as plain words.

**The reuse and duplication review.** Four things were folded together while the phase
ran rather than afterwards: `movesOf` (the library's answer split into moves) was
written twice, in the worker and in `fewest.ts`, and moved to `solver.ts` beside
`plainAnswer`; `turnFacelets` as above; the fieldset style as above; and the goals,
which started as six separate closures and became `allInPlace(names)` and
`goalOf(names, reached)`. What is left that repeats and has nowhere better to go: the
sentences of spec 7.5 appear once in `beginner.ts` and once in the specification, which
is the same shape as the move sentences and unavoidable; and the seven stage goals are
stated once in `beginner.ts` and once, independently and from the specification's table
rather than from the code, in `beginner.test.ts`, which is the point of that test.

**Left for Nick.** Following one beginner solution through on a real cube to the end.
The suite proves the moves solve the model, and the pane proves the box reads properly,
but only a person with a cube can say whether the stages teach the method.

### Gate 7 findings (orchestrator, 2026-09-14)

- **Verified from the repository.** `npx vitest run`: 39 files, 236 passed, 12
  seconds, four of them the 200-cube beginner run. `tsc -b` clean, `npx oxlint`
  silent, `npm run build` clean with the worker chunk now 25 kB. Version 1.2.0 in
  all three files. No em dashes. All six commits carry the trailer. Every phase 7
  box is ticked.
- **Driven in the pane at 800 by 1000 on the scrambled scene.** Quick solve 19 moves
  in 38 ms, fewest moves 10 in 126 ms, beginner method 146 in 59 ms, each with
  `scrollHeight` 1000 against 1000. The Method fieldset sits under Speed, the
  choice is remembered, and the beginner box shows the extra holding sentence, the
  stage heading with its sentence, and the rows under it. The cube beside the
  picker with the view button under it reads well and is Nick's own ruling.
- **The 1.1.1 hotfix of the same morning is reviewed with this gate**: one line,
  `transform-origin: 0 0` on `.cubie`, so a layer turns about the cube's centre
  and not the cubie's own, guarded by a test that reads the stylesheet. Correct,
  and the reason it was invisible until phase 3 is in its comment.
- **Read as code.** `fewest.ts` with its injected clock and the one caught call;
  `beginner.ts` working in facelets with `turnFacelets` as the single door to the
  library's `move`, the macros as data checked at import, the goals as
  `allInPlace` and `goalOf` with a `mark` that bounds the search by what the stage
  can tell apart. The builder was right that the chip's "returns an empty string"
  fact was wrong, right that stage 7 is the guide's loop rather than a search, and
  right that the skipped-stage sentences had to be written per stage. Spec 7.4's
  "in five seconds" describes the check and not the wait; left as the builder left
  it, with the builder's note as the record.
- **The installer for 1.2.0 was built at this gate**, by Nick's request:
  `src-tauri/target/release/bundle/nsis/Cuber_1.2.0_x64-setup.exe`, 1,223,151 bytes,
  the Rust side compiling in 1 minute 39 seconds. The built window driven over the
  debug port: `v1.2.0`, the remembered method Fewest moves, a solve of the scrambled
  cube in 93 ms with ten rows, the page 1000 in 1000, storage cleared afterwards.
- **Passed.** Nick reviews the whole of 1.2.0 himself and follows a beginner
  solution on a real cube, which is the last line of `docs/acceptance.md`'s "Three
  methods" section.
