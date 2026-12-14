# Checkpoint 1a: Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Boot the game through the new architecture. The Boot scene starts one entry point, which builds the app by hand, loads the save file, and runs a state machine between a Main Menu and a Hangar screen made with UI Toolkit. It shuts down cleanly.

**Architecture:** A single `GameEntryPoint` MonoBehaviour creates `App`. `App` builds its services (`SaveService`, `UiService`) in order and hands them to `GameFlow`, which owns a `GameStateMachine` of plain C# states. States build presenters over UXML screens and tear them down with a `DisposableStack`. Nothing in a scene starts itself, and nothing is wired by hand in the Inspector except data (the UI screen catalog, and the Boot scene context's references to its own scene).

**Tech Stack:** Unity 6.7 (6000.7.0f1), C#, UI Toolkit runtime binding, Unity Test Framework (edit and play mode), Newtonsoft JSON (`com.unity.nuget.newtonsoft-json`), Unity CLI with the Pipeline package for compiling and running tests.

**Spec:** [docs/architecture.md](../architecture.md) (§1, §3, §4, §7.2, §8, §9, §10), which builds on [docs/game-design.md](../game-design.md). Executors read both.

**Checkpoint 1 is split into three plans:**
- **1a Foundation** (this plan): scaffolding, app lifecycle, state machine, saving, UI screens.
- **1b Simulation core**: content definitions, `SimWorld`, systems, physics, all tested without visuals.
- **1c Run and presentation**: the remaining services (content with Addressables, input, settings, audio, scene loading with scene contexts for additive scenes), the visual layer, HUD, the Run and Results states, removal of the legacy code, the Windows build and README.

The checkpoint rule (working build, README, nothing half-built) applies at the end of 1c, not between sub-plans.

## Prerequisites (do before Task 1)

- The working tree on `master` has uncommitted changes (Unity 6.7 upgrade, `docs/`, `CLAUDE.md`). **Ask the user** to commit them, or get their go-ahead to commit them. Then create the branch `checkpoint-1` and do all work there.
- The Unity Editor must be open on this project with the Pipeline package. Check with `unity status --project-path F:\UnityProjects\SpaceShooter --format json` (`state` must be `ready`).

## How to compile and run tests

All commands run from the repo root. Add `--caller plugin --skill unity-cli` when running them as an agent.

- **Compile:** `unity recompile --project-path F:\UnityProjects\SpaceShooter --format json`. Passed means `success: true` with no compile errors.
- **Edit-mode tests:** `unity command test run --mode editor --filter-type Assembly --filter SpaceShooter.Tests.EditMode --project-path F:\UnityProjects\SpaceShooter --format json`. Add `--filter-type TestName --filter <name>` to run one test.
- **Play-mode tests:** `unity command test run --mode playmode --async-tests true --filter-type Assembly --filter SpaceShooter.Tests.PlayMode --project-path F:\UnityProjects\SpaceShooter --format json`, then poll `unity command test status --project-path F:\UnityProjects\SpaceShooter --format json` until it reports finished.
- **Scenes and assets:** create and edit them in the live Editor with `unity command script eval`. Never hand-edit `.unity` or `.asset` YAML.

## Global Constraints

- No singletons, no static mutable state, no DI framework, no `FindObjectOfType`-style global lookups in game code (tests may use them). Dependencies go through constructors.
- Assets and the Inspector hold data only. No UnityEvents, no references dragged between scene objects. The one allowed exception is a scene context referencing objects in its own scene (architecture §4.1a).
- Only `GameEntryPoint` receives Unity's `Update`. No other class has an update loop.
- Code style follows the existing code and the `.editorconfig` from Task 1: tabs, braces on their own lines, `camelCase` private fields without prefixes, `PascalCase` types, methods and properties, one type per file.
- Namespaces match assembly names: `SpaceShooter.App`, `SpaceShooter.Presentation`, `SpaceShooter.Persistence`, `SpaceShooter.Editor`, `SpaceShooter.Tests.EditMode`, `SpaceShooter.Tests.PlayMode`.
- Code lives in `Assets/Scripts/<AssemblyName without the SpaceShooter. prefix>/`, for example `Assets/Scripts/App/`.
- Assembly references follow architecture §3: Presentation and Persistence never reference App.
- Nullable reference types are on in Persistence (via `csc.rsp`).
- Save location: `Path.Combine(Application.persistentDataPath, Application.isEditor ? "EditorSaves" : "Saves")`, file name `save.json`.
- Currency is shown to the player as "Scrap" (GDD §11).

## Review Focus

- **The player double-clicks a button.** Expected: one transition. A second change request during a transition is refused with a warning. Pinned in Task 2 (`ChangeState_WhileTransitioning_ReturnsFalseAndKeepsFirstTransition`).
- **The game quits while a state is still loading.** Expected: no errors, and everything the entering state built is disposed. Pinned in Task 2 (`Dispose_DuringEnter_CancelsTokenAndDisposesEnteringState`).
- **The save file is from a newer version of the game** (for example after downgrading). Expected: no crash, the file is backed up, and the game starts fresh. Pinned in Task 4 (`Load_WhenVersionIsNewerThanSupported_BacksItUpAndReturnsDefaults`).
- **The save folder doesn't exist yet** on a fresh install. Expected: the first write creates it. Pinned in Task 4 (`Write_WhenDirectoryMissing_CreatesIt`).
- **Play-mode tests run while "always start from Boot" is on.** Expected: the test runner's own scene loads, not Boot. Pinned in Task 6 (Step 7 checks the play-mode tests still pass with the redirect on).

---

### Task 1: Scaffolding and `DisposableStack`

**Files:**
- Move: every folder and script under `Assets/Scripts/` → `Assets/Scripts/Legacy/` (keep `.meta` files; do it with `AssetDatabase.MoveAsset` through `script eval` so GUIDs survive)
- Create: `.editorconfig` (repo root)
- Create: `Assets/Scripts/App/SpaceShooter.App.asmdef` (no references yet)
- Create: `Assets/Scripts/App/DisposableStack.cs`
- Create: `Assets/Scripts/Tests/EditMode/SpaceShooter.Tests.EditMode.asmdef` (editor platform only, test assembly: references `SpaceShooter.App`, `UnityEngine.TestRunner`, `UnityEditor.TestRunner`, `nunit.framework.dll` via precompiled references, `defineConstraints: ["UNITY_INCLUDE_TESTS"]`)
- Test: `Assets/Scripts/Tests/EditMode/DisposableStackTests.cs`

**Interfaces:**
- Produces: `public sealed class DisposableStack : IDisposable` in `SpaceShooter.App`, with `T Push<T>(T disposable) where T : IDisposable` (returns its argument), `void Push(Action disposeAction)`, `void Dispose()`.

- [ ] **Step 1: Move the legacy code and confirm it still compiles**

Move all of `Assets/Scripts/*` into `Assets/Scripts/Legacy/` in the live Editor. The old `Editor` folder becomes `Assets/Scripts/Legacy/Editor` and keeps working as a special folder. Run Compile. Expected: success. Open `Assets/Scenes/Game.unity`, enter Play mode, and confirm the legacy game still runs (ship moves, asteroids spawn).

- [ ] **Step 2: Write `.editorconfig`**

Capture the existing style for `*.cs`: `indent_style = tab`, `csharp_new_line_before_open_brace = all`, private fields `camelCase` with no prefix, types, methods and properties `PascalCase`, `charset = utf-8-bom` to match the existing files, `end_of_line = crlf`.

- [ ] **Step 3: Write the failing tests**

```csharp
[Test] public void Dispose_DisposesInReverseOrderOfPushing()
// push A, B, C (each appends its name to a shared list on dispose) → list == ["C", "B", "A"]

[Test] public void Dispose_CalledTwice_DisposesEachItemOnce()
// counter per item == 1 after two Dispose() calls

[Test] public void Dispose_WhenOneItemThrows_LogsAndStillDisposesTheRest()
// push A, Throwing, C; LogAssert.Expect(LogType.Exception, new Regex("boom")) → list == ["C", "A"]

[Test] public void Push_AfterDispose_ThrowsObjectDisposedException()

[Test] public void Push_ReturnsTheSameInstance()
```

- [ ] **Step 4: Run them to verify they fail**

Run Compile. Expected: fails because `DisposableStack` doesn't exist.

- [ ] **Step 5: Implement `DisposableStack` in `Assets/Scripts/App/DisposableStack.cs`**

A `List` used as a stack. `Dispose` pops from the end, catching each exception and reporting it with `Debug.LogException`, so one failing item can't stop teardown.

- [ ] **Step 6: Run the edit-mode tests to verify they pass**

Expected: 5 passed, 0 failed.

- [ ] **Step 7: Commit**

```bash
git add .editorconfig Assets/Scripts
git commit -m "Move stub code to Legacy, add editorconfig and DisposableStack"
```

---

### Task 2: `GameStateMachine`

**Files:**
- Create: `Assets/Scripts/App/IGameState.cs`
- Create: `Assets/Scripts/App/GameStateMachine.cs`
- Create: `Assets/Scripts/App/AwaitableExtensions.cs`
- Test: `Assets/Scripts/Tests/EditMode/GameStateMachineTests.cs`
- Test helper: `Assets/Scripts/Tests/EditMode/FakeGameState.cs`

**Interfaces:**
- Consumes: nothing from earlier tasks.
- Produces (all in `SpaceShooter.App`):
  - `public interface IGameState : IDisposable` with `Awaitable EnterAsync(CancellationToken cancellationToken)`, `void Tick(float deltaTime)`, `Awaitable ExitAsync(CancellationToken cancellationToken)`. `Dispose()` is the synchronous last-resort teardown, used when the app quits mid-state. It must be safe to call after `ExitAsync` has run.
  - `public sealed class GameStateMachine : IDisposable` with `IGameState? Current { get; }`, `bool IsTransitioning { get; }`, `Awaitable<bool> ChangeStateAsync(IGameState next)`, `void Tick(float deltaTime)`, `void Dispose()`.
  - `public static class AwaitableExtensions` with `static void Forget(this Awaitable awaitable)`. It runs the awaitable without awaiting it and reports any exception with `Debug.LogException`. Used where an event handler starts async work.

**Behaviour to implement:**
- `ChangeStateAsync`: returns `false` and logs a warning if a transition is running or the machine is disposed. Otherwise: `IsTransitioning = true`, await `Current.ExitAsync`, `Current = null`, await `next.EnterAsync`, `Current = next`, `IsTransitioning = false`, return `true`.
- If `EnterAsync` throws: dispose `next`, leave `Current == null`, clear `IsTransitioning`, rethrow.
- `Tick` calls `Current.Tick` only when not transitioning.
- `Dispose`: cancels the token passed to the running transition, disposes the state being entered (if any) and `Current` (if any), and refuses later changes. An `OperationCanceledException` from a cancelled transition is swallowed, not logged.

- [ ] **Step 1: Write `FakeGameState`**

A test state that records `"<name>.Enter"`, `"<name>.Exit"`, `"<name>.Dispose"` and `"<name>.Tick"` into a shared `List<string>`. It optionally holds its `EnterAsync` open on an `AwaitableCompletionSource` until the test releases it, and can be told to throw from `EnterAsync`.

- [ ] **Step 2: Write the failing tests**

```csharp
[Test] public async Task ChangeState_FromNone_EntersNextState()
// Current == a; log == ["A.Enter"]

[Test] public async Task ChangeState_ExitsCurrentBeforeEnteringNext()
// after A then B: log == ["A.Enter", "A.Exit", "B.Enter"]

[Test] public async Task ChangeState_WhileTransitioning_ReturnsFalseAndKeepsFirstTransition()
// A's enter held open; second ChangeStateAsync(b) returns false; LogAssert.Expect(LogType.Warning, ...);
// release A → Current == a, "B.Enter" never logged

[Test] public async Task Tick_ForwardsOnlyToCurrentStateAndNotDuringTransition()
// Tick during held enter → no "A.Tick"; after release, Tick → one "A.Tick"

[Test] public void ChangeState_WhenEnterThrows_RethrowsDisposesStateAndLeavesNoCurrent()
// Assert.ThrowsAsync<InvalidOperationException>; Current == null; IsTransitioning == false; log contains "A.Dispose"

[Test] public async Task Dispose_DuringEnter_CancelsTokenAndDisposesEnteringState()
// A's enter held open; Dispose(); A observed cancellation; log contains "A.Dispose"; LogAssert.NoUnexpectedReceived()

[Test] public async Task Dispose_DisposesCurrentStateAndRejectsFurtherChanges()
// after A entered: Dispose() → "A.Dispose"; ChangeStateAsync(b) returns false (warning expected)
```

If `Awaitable` continuations don't complete synchronously in edit mode, convert the affected tests to `[UnityTest]` coroutines that yield until the awaitable completes. The assertions stay the same.

- [ ] **Step 3: Run Compile to verify the tests fail to build**

Expected: fails because `GameStateMachine` and `IGameState` don't exist.

- [ ] **Step 4: Implement `IGameState`, `GameStateMachine` and `AwaitableExtensions`**

- [ ] **Step 5: Run the edit-mode tests to verify they pass**

Expected: all `GameStateMachineTests` and `DisposableStackTests` pass.

- [ ] **Step 6: Commit**

```bash
git add Assets/Scripts/App Assets/Scripts/Tests
git commit -m "Add GameStateMachine with cancellable, single-flight transitions"
```

---

### Task 3: Safe file writing and versioned save upgrades

**Files:**
- Add package: `com.unity.nuget.newtonsoft-json` (latest version Unity offers, added through the Pipeline `package add` command or Package Manager, never by hand-editing `manifest.json` while the Editor is open)
- Create: `Assets/Scripts/Persistence/SpaceShooter.Persistence.asmdef` (references `Unity.Newtonsoft.Json` through `overrideReferences` + `precompiledReferences: ["Newtonsoft.Json.dll"]`)
- Create: `Assets/Scripts/Persistence/csc.rsp` containing `-nullable:enable`
- Create: `Assets/Scripts/Persistence/SafeFileWriter.cs`
- Create: `Assets/Scripts/Persistence/ISaveUpgradeStep.cs`
- Create: `Assets/Scripts/Persistence/SaveUpgrader.cs`
- Create: `Assets/Scripts/Persistence/SaveFormatException.cs`
- Modify: `Assets/Scripts/Tests/EditMode/SpaceShooter.Tests.EditMode.asmdef` (add `SpaceShooter.Persistence` and `Newtonsoft.Json.dll`)
- Test: `Assets/Scripts/Tests/EditMode/SafeFileWriterTests.cs`, `Assets/Scripts/Tests/EditMode/SaveUpgraderTests.cs`

**Interfaces:**
- Produces (all in `SpaceShooter.Persistence`):
  - `public static class SafeFileWriter` with `static void Write(string path, string contents)` and `static string? ReadOrNull(string path)`. `Write` creates the directory if needed, writes `path + ".tmp"`, then uses `File.Replace(tmp, path, path + ".bak")` if `path` exists, otherwise `File.Move(tmp, path)`.
  - `public interface ISaveUpgradeStep` with `int FromVersion { get; }` and `void Upgrade(JObject save)`. A step upgrades the JSON from `FromVersion` to `FromVersion + 1`.
  - `public sealed class SaveUpgrader` with constructor `SaveUpgrader(IReadOnlyList<ISaveUpgradeStep> steps, int currentVersion)` and `JObject Upgrade(JObject save)`. It reads the integer `version` field, applies steps in order up to `currentVersion`, and sets `version` after each step. It throws `SaveFormatException` when `version` is missing or not an integer, is greater than `currentVersion`, or has no step for some version in between.
  - `public sealed class SaveFormatException : Exception` with constructor `SaveFormatException(string message)`.

- [ ] **Step 1: Write the failing tests**

Each test uses a fresh temp directory, `Path.Combine(Path.GetTempPath(), "SpaceShooterTests", Guid.NewGuid().ToString())`, deleted in `[TearDown]`.

```csharp
// SafeFileWriterTests
[Test] public void Write_WhenDirectoryMissing_CreatesItAndWritesFile()
[Test] public void Write_WhenFileExists_ReplacesItAndKeepsPreviousAsBak()   // .bak holds old contents
[Test] public void Write_LeavesNoTempFile()                                  // no "*.tmp" remains
[Test] public void ReadOrNull_WhenFileMissing_ReturnsNull()

// SaveUpgraderTests (fake steps append their FromVersion to a JArray "log")
[Test] public void Upgrade_RunsStepsInOrderFromSavedVersionToCurrent()
// save {version:1}, steps 1→2, 2→3, current 3 → version == 3, log == [1, 2]
[Test] public void Upgrade_WhenAlreadyCurrent_ReturnsSaveUnchanged()
[Test] public void Upgrade_WhenStepMissing_ThrowsSaveFormatException()        // steps only 2→3, save v1, current 3
[Test] public void Upgrade_WhenVersionMissing_ThrowsSaveFormatException()
[Test] public void Upgrade_WhenVersionNewerThanCurrent_ThrowsSaveFormatException()
```

- [ ] **Step 2: Run Compile to verify the tests fail to build**

Expected: fails because the Persistence types don't exist.

- [ ] **Step 3: Add the Newtonsoft package and the Persistence assembly, then implement the types listed in Interfaces**

- [ ] **Step 4: Run the edit-mode tests to verify they pass**

Expected: all tests pass, including the earlier tasks' tests.

- [ ] **Step 5: Commit**

```bash
git add Packages Assets/Scripts/Persistence Assets/Scripts/Tests
git commit -m "Add safe file writes and versioned save upgrade chain"
```

---

### Task 4: `SaveData` and `SaveService`

**Files:**
- Create: `Assets/Scripts/Persistence/SaveData.cs`, `SettingsData.cs`, `StatisticsData.cs`
- Create: `Assets/Scripts/Persistence/SaveService.cs`
- Test: `Assets/Scripts/Tests/EditMode/SaveServiceTests.cs`

**Interfaces:**
- Consumes: `SafeFileWriter`, `SaveUpgrader`, `SaveFormatException` (Task 3).
- Produces (all in `SpaceShooter.Persistence`):
  - `public sealed class SaveData` with `const int CurrentVersion = 1`, properties `int Version`, `int Currency`, `List<string> UnlockedContentIds`, `SettingsData Settings`, `StatisticsData Statistics`, and `static SaveData CreateDefault()`.
  - `public sealed class SettingsData` with `float MasterVolume = 1f`, `float MusicVolume = 0.8f`, `float SfxVolume = 0.8f`.
  - `public sealed class StatisticsData` with `int RunsPlayed`, `int RunsWon`.
  - `public sealed class SaveService` with constructor `SaveService(string saveDirectory, SaveUpgrader upgrader)`, `SaveData Data { get; }` (throws `InvalidOperationException` before `Load`), `SaveData Load()`, `void Write()`.

**Behaviour to implement:**
- JSON uses camelCase property names (`CamelCasePropertyNamesContractResolver`) and is indented, so save files are readable.
- `Load`: no file → `CreateDefault()`. Otherwise parse to `JObject`, run `upgrader.Upgrade`, then deserialize. On any `JsonException` or `SaveFormatException`: move the file to `save.corrupt.json` in the same folder (replacing an older one), log a warning naming the reason, and return `CreateDefault()`.
- `Write`: sets `Data.Version = SaveData.CurrentVersion`, serializes, and writes through `SafeFileWriter.Write`.
- The upgrader the game uses is `new SaveUpgrader(Array.Empty<ISaveUpgradeStep>(), SaveData.CurrentVersion)`. Version 1 has no upgrade steps yet.

- [ ] **Step 1: Write the failing tests**

```csharp
[Test] public void Load_WhenNoFile_ReturnsDefaults()
// Currency == 0; Version == 1; Settings.MasterVolume == 1f; UnlockedContentIds empty

[Test] public void WriteThenLoad_RoundTripsAllFields()
// set Currency 42, UnlockedContentIds ["scatter-gun"], MusicVolume 0.5f, RunsWon 3 → new SaveService loads equal values

[Test] public void Write_StampsCurrentVersionInCamelCase()
// file JSON contains "\"version\": 1" and "\"currency\""

[Test] public void Load_WhenFileIsCorrupt_BacksItUpAndReturnsDefaults()
// write "{ not json"; LogAssert.Expect(LogType.Warning, new Regex("save")); save.corrupt.json == "{ not json"; Currency == 0

[Test] public void Load_WhenVersionIsNewerThanSupported_BacksItUpAndReturnsDefaults()
// write {"version": 99, "currency": 5}; warning expected; save.corrupt.json exists; Currency == 0

[Test] public void Write_WhenDirectoryMissing_CreatesIt()

[Test] public void Data_BeforeLoad_ThrowsInvalidOperationException()
```

- [ ] **Step 2: Run Compile to verify the tests fail to build**

- [ ] **Step 3: Implement the save types and `SaveService`**

- [ ] **Step 4: Run the edit-mode tests to verify they pass**

Expected: all edit-mode tests pass.

- [ ] **Step 5: Commit**

```bash
git add Assets/Scripts/Persistence Assets/Scripts/Tests
git commit -m "Add SaveService with versioned, corruption-safe save files"
```

---

### Task 5: UI service, view-models and the Main Menu and Hangar screens

**Files:**
- Create: `Assets/Scripts/Presentation/SpaceShooter.Presentation.asmdef` (references: `Unity.Properties` is part of the engine; no game assemblies yet)
- Create: `Assets/Scripts/Presentation/UI/UiScreenCatalog.cs`
- Create: `Assets/Scripts/Presentation/UI/UiService.cs`
- Create: `Assets/Scripts/Presentation/UI/ViewModelBase.cs`
- Create: `Assets/Scripts/Presentation/UI/HangarViewModel.cs`
- Create: `Assets/Scripts/Presentation/UI/MainMenuPresenter.cs`
- Create: `Assets/Scripts/Presentation/UI/HangarPresenter.cs`
- Create: `Assets/UI/Screens/MainMenu.uxml`, `Assets/UI/Screens/Hangar.uxml`, `Assets/UI/Screens/Screens.uss`
- Create (in the Editor): `Assets/UI/UiScreenCatalog.asset` referencing both UXML files
- Create: `Assets/Scripts/Tests/PlayMode/SpaceShooter.Tests.PlayMode.asmdef` (test assembly: references `SpaceShooter.Presentation`, `SpaceShooter.App`, `SpaceShooter.Persistence`, `UnityEngine.TestRunner`, `nunit.framework.dll`; `defineConstraints: ["UNITY_INCLUDE_TESTS"]`)
- Test: `Assets/Scripts/Tests/PlayMode/PresenterTests.cs`, helper `Assets/Scripts/Tests/PlayMode/UiTestUtility.cs`

**Interfaces:**
- Produces (all in `SpaceShooter.Presentation`):
  - `public sealed class UiScreenCatalog : ScriptableObject` with serialized `VisualTreeAsset mainMenu`, `VisualTreeAsset hangar` and read-only properties `MainMenu`, `Hangar`. `[CreateAssetMenu]`.
  - `public sealed class UiService : IDisposable` with constructor `UiService(UIDocument document)`, `VisualElement GetScreen(VisualTreeAsset asset)` (clones the asset once, adds it to the document root hidden with `style.flexGrow = 1`, and returns the cached instance afterwards), `void Show(VisualElement screen)`, `void Hide(VisualElement screen)`. `Dispose` removes every screen it created.
  - `public abstract class ViewModelBase : INotifyBindablePropertyChanged, IDataSourceViewHashProvider` with `event EventHandler<BindablePropertyChangedEventArgs> propertyChanged`, `long GetViewHashCode()` (returns a counter bumped on each change), and `protected bool SetField<T>(ref T field, T value, [CallerMemberName] string propertyName = "")`.
  - `public sealed class HangarViewModel : ViewModelBase` with `[CreateProperty] string CurrencyText { get; }` and `void SetCurrency(int amount)`. Text format: `$"Scrap: {amount}"`.
  - `public sealed class MainMenuPresenter : IDisposable` with constructor `MainMenuPresenter(VisualElement screen)` and events `event Action PlayRequested`, `event Action QuitRequested`. It wires the buttons named `play-button` and `quit-button`, and unwires them in `Dispose`.
  - `public sealed class HangarPresenter : IDisposable` with constructor `HangarPresenter(VisualElement screen, HangarViewModel viewModel)` and event `event Action BackRequested`. It sets `screen.dataSource = viewModel` and wires `back-button`.
- UXML element names: Main Menu has `play-button` ("Play") and `quit-button` ("Quit"). Hangar has `currency-label`, bound to `CurrencyText` in UXML with `<ui:DataBinding property="text" data-source-path="CurrencyText" binding-mode="ToTarget" />`, and `back-button` ("Back"). Both reference `Screens.uss`. The look is minimal: centred column, readable font size.

- [ ] **Step 1: Write `UiTestUtility`**

`static void Submit(Button button)`: sends a `NavigationSubmitEvent` to the button (`using var e = NavigationSubmitEvent.GetPooled(); e.target = button; button.SendEvent(e);`). Verify once that this fires `Button.clicked`. If it doesn't, use the input system's UI test helpers instead and note the change in the plan.

`static UIDocument CreateDocument()`: creates a GameObject with a `UIDocument` and a runtime-created `PanelSettings` (`ScriptableObject.CreateInstance<PanelSettings>()`). The test destroys both in teardown.

- [ ] **Step 2: Write the failing tests**

```csharp
[UnityTest] public IEnumerator MainMenu_PlayButton_RaisesPlayRequested()
// screen built in code: VisualElement with Button{name="play-button"} and Button{name="quit-button"}, attached to document root

[UnityTest] public IEnumerator MainMenu_AfterDispose_ButtonsNoLongerRaiseEvents()

[UnityTest] public IEnumerator Hangar_ShowsCurrencyFromViewModel()
// Label{name="currency-label"} with a DataBinding to CurrencyText added in code; SetCurrency(7); yield a frame → label.text == "Scrap: 7"

[UnityTest] public IEnumerator UiService_GetScreen_ReturnsSameInstanceAndStartsHidden()
// asset = ScriptableObject.CreateInstance<VisualTreeAsset>() (an empty tree is enough); GetScreen twice → same instance;
// its parent is the document root; resolvedStyle.display == DisplayStyle.None until Show

[UnityTest] public IEnumerator UiService_Dispose_RemovesCreatedScreens()
```

- [ ] **Step 3: Run Compile to verify the tests fail to build**

- [ ] **Step 4: Implement the Presentation types, write the UXML/USS files, and create `UiScreenCatalog.asset` in the Editor**

- [ ] **Step 5: Run the play-mode tests to verify they pass**

Expected: all `PresenterTests` pass.

- [ ] **Step 6: Commit**

```bash
git add Assets/Scripts/Presentation Assets/Scripts/Tests Assets/UI
git commit -m "Add UiService, view-model base and Main Menu and Hangar screens"
```

---

### Task 6: App composition, Boot scene and the boot flow

**Files:**
- Modify: `Assets/Scripts/App/SpaceShooter.App.asmdef` (add references `SpaceShooter.Presentation`, `SpaceShooter.Persistence`; add `InternalsVisibleTo` for `SpaceShooter.Tests.PlayMode` through an `AssemblyInfo.cs`)
- Create: `Assets/Scripts/App/AssemblyInfo.cs`
- Create: `Assets/Scripts/App/BootSceneContext.cs`
- Create: `Assets/Scripts/App/AppServices.cs`
- Create: `Assets/Scripts/App/GameFlow.cs`
- Create: `Assets/Scripts/App/States/MainMenuState.cs`
- Create: `Assets/Scripts/App/States/HangarState.cs`
- Create: `Assets/Scripts/App/App.cs`
- Create: `Assets/Scripts/App/GameEntryPoint.cs`
- Create: `Assets/Scripts/Editor/SpaceShooter.Editor.asmdef` (editor only; references `SpaceShooter.App`, `UnityEditor.TestRunner` for the test-run callbacks)
- Create: `Assets/Scripts/Editor/PlayModeStartScene.cs`
- Create (in the Editor): `Assets/Scenes/Boot.unity`, and Build Settings with `Boot` first and the legacy `Game` second
- Test: `Assets/Scripts/Tests/PlayMode/BootFlowTests.cs`

**Interfaces:**
- Consumes: `DisposableStack`, `IGameState`, `GameStateMachine`, `AwaitableExtensions.Forget` (Tasks 1–2); `SaveService`, `SaveUpgrader`, `SaveData` (Tasks 3–4); `UiService`, `UiScreenCatalog`, `MainMenuPresenter`, `HangarPresenter`, `HangarViewModel` (Task 5).
- Produces (all in `SpaceShooter.App`):
  - `public sealed class BootSceneContext : MonoBehaviour` with serialized `UIDocument uiDocument`, `UiScreenCatalog screens`, properties `UiDocument`, `Screens`, and `void Validate()`, which throws `InvalidOperationException` naming every missing reference.
  - `public sealed class AppServices` with constructor `AppServices(SaveService save, UiService ui, UiScreenCatalog screens, Action quitApplication)` and matching read-only properties `Save`, `Ui`, `Screens`, `QuitApplication`.
  - `public sealed class GameFlow : IDisposable` with constructor `GameFlow(AppServices services)`, `IGameState? CurrentState`, `Awaitable GoToMainMenuAsync()`, `Awaitable GoToHangarAsync()`, `void Quit()`, `void Tick(float deltaTime)`. Each `GoTo…` creates the new state with `services` and `this`, then calls `ChangeStateAsync` on its `GameStateMachine`.
  - `public sealed class MainMenuState : IGameState` with constructor `MainMenuState(AppServices services, GameFlow flow)`. Enter: get and show the Main Menu screen, create `MainMenuPresenter`, and route `PlayRequested` → `flow.GoToHangarAsync().Forget()` and `QuitRequested` → `flow.Quit()`. Everything goes onto a `DisposableStack`. Exit: hide the screen and dispose the stack.
  - `public sealed class HangarState : IGameState` with constructor `HangarState(AppServices services, GameFlow flow)`. Same pattern. The view-model's currency comes from `services.Save.Data.Currency`, and `BackRequested` → `flow.GoToMainMenuAsync().Forget()`.
  - `public sealed class App : IDisposable` with constructor `App(BootSceneContext context, string saveDirectory, Action quitApplication)`, `internal GameFlow Flow`, `Awaitable StartAsync()`, `void Tick(float deltaTime)`. `StartAsync` builds, in this order: `SaveService` (then `Load`), `UiService`, `AppServices`, `GameFlow`, then awaits `GoToMainMenuAsync`. `Dispose` tears down in reverse through a `DisposableStack`.
  - `public sealed class GameEntryPoint : MonoBehaviour` with `[RequireComponent(typeof(BootSceneContext))]` and `internal App? App { get; }`. `Start`: `context.Validate()`, create `App` with the save location from Global Constraints and a quit action (`Application.Quit()`, or `EditorApplication.ExitPlaymode()` under `#if UNITY_EDITOR`), then `StartAsync().Forget()`. `Update`: `App?.Tick(Time.deltaTime)`. `OnDestroy`: `App?.Dispose()`.
- Boot scene contents: one GameObject `Boot` with `UIDocument` (panel settings `Assets/UI/Panel Settings.asset`, no source asset), `BootSceneContext` (references that `UIDocument` and `Assets/UI/UiScreenCatalog.asset`) and `GameEntryPoint`. Plus a camera, so the Game view isn't blank (no script references it yet).
- `PlayModeStartScene` (`[InitializeOnLoad]`, in `SpaceShooter.Editor`): sets `EditorSceneManager.playModeStartScene` to `Assets/Scenes/Boot.unity`. A menu item **SpaceShooter → Always Start From Boot** toggles it, stored in `EditorPrefs`, default on. It clears `playModeStartScene` while a test run is active, using `TestRunnerApi.RegisterCallbacks` with `RunStarted` and `RunFinished`.

- [ ] **Step 1: Write the failing tests**

```csharp
// BootFlowTests: each test loads "Boot" with SceneManager.LoadScene(LoadSceneMode.Single),
// finds GameEntryPoint with Object.FindFirstObjectByType (allowed in tests), and waits (up to 5 s) for the expected state.

[UnityTest] public IEnumerator Boot_ShowsMainMenu()
// Flow.CurrentState is MainMenuState; play-button is displayed (resolvedStyle.display == Flex)

[UnityTest] public IEnumerator MainMenuPlay_OpensHangarShowingSavedCurrency()
// Submit(play-button) → HangarState; currency-label.text == $"Scrap: {App.Services.Save.Data.Currency}" (read-only, never writes the save)

[UnityTest] public IEnumerator HangarBack_ReturnsToMainMenu()

[UnityTest] public IEnumerator DoubleSubmitPlay_TransitionsOnce()
// two Submits in the same frame → exactly one HangarState entered; the refused-transition warning is expected with LogAssert

[UnityTest] public IEnumerator UnloadingBoot_DisposesAppWithoutErrors()
// hold a reference to the Main Menu screen element; load an empty scene in Single mode;
// screen.parent == null (UiService disposed it) and no errors or exceptions were logged
```

Expose `internal AppServices Services` on `App` for these tests.

- [ ] **Step 2: Run Compile to verify the tests fail to build**

- [ ] **Step 3: Implement the App types and `PlayModeStartScene`**

- [ ] **Step 4: Create the Boot scene and Build Settings in the Editor**

Use `script eval`: create the scene, add the GameObjects and components, assign `BootSceneContext`'s two references through `SerializedObject`, save to `Assets/Scenes/Boot.unity`, and set Build Settings scenes to `[Boot, Game]`. Read the components back with `script eval` to confirm both references are non-null.

- [ ] **Step 5: Run the play-mode tests to verify they pass**

Expected: all `BootFlowTests` and `PresenterTests` pass.

- [ ] **Step 6: Run the full edit-mode suite**

Expected: all pass.

- [ ] **Step 7: Check the play-from-Boot redirect by hand**

With **Always Start From Boot** on, open the legacy `Game` scene and press Play. Expected: the Main Menu appears. Play → Hangar shows "Scrap: 0" (on a fresh editor save). Back → Main Menu. Quit → Play mode ends. The console shows no errors or warnings. Then rerun the play-mode tests with the redirect still on. Expected: they pass, which proves the redirect steps aside during test runs.

- [ ] **Step 8: Commit**

```bash
git add Assets/Scripts Assets/Scenes/Boot.unity Assets/Scenes/Boot.unity.meta ProjectSettings/EditorBuildSettings.asset Assets/UI
git commit -m "Boot through GameEntryPoint into Main Menu and Hangar states"
```
