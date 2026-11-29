# GhJSON Gap Analysis & Support Roadmap

> Status: living document. Last updated: 2026-11-24.
>
> Method: gap analysis performed against the latest `ghjson-dotnet` build running
> inside SmartHopper (Rhino 8, `net7.0-windows`). Each finding was verified live
> by placing objects on a Grasshopper document, serializing with `gh_get`, and
> re-placing with `gh_put`. Line references point at `ghjson-dotnet` sources.
>
> **Implementation status** (branch `feat/p0-p1-coverage` in `ghjson-spec` and
> `ghjson-dotnet`): §1.1 variable-parameter reconciliation, §1.2 generic state
> capture/restore, §1.3 `null:`/`unhandled:` markers + sparse-index preservation,
> §1.4 P1 data types (`transform`/`interval2d`/`datetime`/`guid`), §1.5
> `wireDisplay`, and §1.6 the typed capture-coverage audit are implemented and
> covered by unit tests (`GhJSON.sln` Debug: 170 Grasshopper + 704 Core tests
> green). A second batch adds `gh.colourwheel`, `gh.csharpscript` and
> `gh.legacyscript` extension handlers plus registered `gh.generic.state`
> contracts for Control Knob, Digit Scroller, Geometry Pipeline, Trigger and
> late-bound Expression/Calendar. **No live Rhino round-trip was run for the
> final P0/P1 batch** — the
> findings below were verified live *before* the change; post-change behavior is
> unit-tested only. Parameter `access`/`isOptional`/`description` on regular
> parameters were descoped during implementation: they are component-author
> defaults that ship with the component type, not user state that changes the
> definition's logic (script parameters already round-trip their own
> `access`/`description` through the script extensions). A third batch adds
> pre-plugin-support architecture fixes: §1.9 dependency attribution via the
> component server + `unresolvedDependencies` markers, §1.10 deterministic
> `connections` ordering preserving multi-source wire order, and §1.11 strict
> component identity on restore (`componentGuid` present but unresolvable →
> diagnostic, never a name-based substitute). Unit-tested (`GhJSON.sln` Debug:
> 246 Grasshopper + 706 Core tests green); no live Rhino pass run for this
> batch either. A fourth batch adds the third-party plugin survey (§5):
> `metahopper.selection` + `urbano.state` extensions and two MetaHopper late-bound
> contracts; Kangaroo2, Pufferfish and Elefront verified as needing no
> handler; Weaverbird and Karamba deferred (not installed). A fifth batch
> closes the remaining native items: the `complex:`/`matrix:`/`path:`/
> `culture:`/`char:` data-type serializers (§6), a verified built-in
> `gh.generic.state` contract for the Image Sampler (P2-18), and the Stream
> Gate re-verified against the installed assembly (P1-10 — no persisted
> gate-index member exists). Unit-tested (`GhJSON.sln` Debug: 340
> Grasshopper + 707 Core tests green; `matrix:` deserialization is
> Rhino-gated — `Rhino.Geometry.Matrix` requires `rhcommon_c` — so only its
> `IsValid`/prefix paths are covered). A sixth batch closes the remaining
> plugin gaps (§5): `wallacei.solver` (archive projection of the Wallacei X
> engine's eight run-results items — its archive contains no document
> links and no settings surface) and `karamba.state` (archive-delta
> projection of every Karamba3D component's non-standard items/chunks —
> async `ExecuteParallel`, `EvalUnits` unit menus, `ParamsHidden`, file
> paths, `GradientIndex`, `GuidGeneratorSeed`, `Legend_*`); Biomorpher
> verified as needing no handler (no document-object `Write`/`Read` — only
> a `GH_Goo` data type declares persistence), and Wallacei Analytics
> resolved via the user-object path. Remaining roadmap items are
> unchanged.

## Guiding principles for closing gaps

1. **Horizontal support.** When a feature is added it must land in all layers at
   once: spec (`docs/` + `schema/v1.0/`), serializer (`gh_get`), deserializer
   (`gh_put`), and — where needed — a new data type prefix. No half-features.
2. **Generic-first.** Prefer making the *generic* machinery wider so most
   components round-trip without a bespoke handler, instead of adding one
   extension per component. Dedicated `gh.*`/`<plugin>.*` extensions are reserved for state
   that has no clean property-level mapping (graph grips, gradient stops,
   sketch curves, embedded documents).
3. **Logic fidelity, not file fidelity.** GhJSON's scope is to capture the
   logic behind a definition and place components on the canvas — not to
   reproduce a `.gh` file byte-for-byte. Payloads that a human can trivially
   re-supply manually (referenced geometry, image files, Rhino object picks)
   may be declared-lost with an explicit marker and a warning, provided the
   reader can still understand what role the data played. Session-local
   object references are never emitted; opaque embedded chunks (`ghgoo:`,
   `onbase64:`) are deliberately deferred (see §4).

---

## 1. Confirmed weaknesses

### 1.1 Variable-parameter components do not reconcile (spec + impl) — **fixed**

`inputSettings`/`outputSettings` describe the desired parameter set, but
deserialization never grew or shrank parameters on
`IGH_VariableParameterComponent` objects — only script handlers called
`VariableParameterMaintenance()`.

Verified live (pre-fix): a `Merge` emitted with 4 `inputSettings` placed at the
default 2 inputs; wires to `paramIndex` 2–3 were dropped with
`"has no input parameter at index 3 (2 available)"`. Same for `Stream Filter`
(4 declared → 3 actual). This silently corrupted round-trips of the most common
components in any definition: **Merge, Entwine, Concatenate, Stream Filter,
Stream Gate, Explode Tree, Pick'n'Choose, Data Dam inputs** and third-party
variable components (Human UI, LunchBox…).

Implemented fix: `VariableParametersHandler` grows declared variable-parameter
sides (grow-only — existing parameters are never removed) before settings and
wires are applied; count mismatches surface as typed warnings. Ordinary
variable components bind `inputSettings`/`outputSettings` **by slot** after
maintenance; fixed components bind sparse settings by unique exact
`parameterName`.

### 1.2 `gh.generic.state` was write-only (impl) — **fixed, opt-in only**

`GenericStateHandler.Serialize` captured reflected public properties;
`GenericStateHandler.Deserialize` was a **no-op** — the captured state was never
reapplied. Every native stateful object without a dedicated handler lost all
custom state on `gh_put`:

- **Graph Mapper** → captured only `{ "Kind": "floating" }`; the graph itself
  was lost.
- **Gradient** → captured `Gradient` metadata (`GripCount`, `Locked`, `Linear`)
  but not the grips/colors.
- **Expression / Evaluate / F1–F3** → captured `Expression` string but never
  restored it.
- **MD Slider** → captured `Value`, `XInterval`/`YInterval`/`ZInterval`,
  `SliderMode` — all restorable via setters, previously dropped.
- **Geometry Pipeline** → captured `LayerFilter`, `NameFilter`, `TypeFilter`,
  `IncludeLocked`, `IncludeHidden`, `GroupByLayer`, `GroupByType` — restorable,
  previously dropped.
- **Digit Scroller, Control Knob, Colour Wheel, Calendar, Image Sampler,
  Trigger, Data Input/Output, Point List** — untested individually, same code
  path.

Implemented fix (deliberately *not* the originally sketched codec): the unsafe
broad public-writable-member reflection was replaced by an explicit, opt-in
**registered-member contract**. A component type declares an ordered member
list (`GenericStateMember`: name, value type, read/write accessors); capture
and restore iterate the *same* registered members in the *same* order, values
travel through the shared prefix codec, unknown keys and conversion failures
are reported as diagnostics. No arbitrary reflection, no JSON-triggered setter
discovery, no opaque capture. The registered and verified contracts now cover
the MD Slider (`SliderMode`, `XInterval`/`YInterval`/`ZInterval`, `Value`),
the Control Knob (`Minimum`/`Maximum`/`Range`/`Decimals`/`Limit`/`Value`),
the Digit Scroller (`Digits`/`Radix`/`Prefix`/`Suffix`/`Value` — the value
restores through the display-symmetric digit-buffer setter plus the private
`m_currentValue` sink so decimals stay idempotent), the Geometry Pipeline
(`LayerFilter`/`NameFilter`/`TypeFilter`/`IncludeLocked`/`IncludeHidden`/
`GroupByLayer`/`GroupByType`) and the Trigger (`Interval`/`LockTargets`),
plus late-bound contracts for the Expression (`Expression`) and Calendar
(`LocalDate`) components that resolve their CLR types from the loaded
AppDomain. Colour Wheel state is covered by the dedicated `gh.colourwheel`
extension instead (grip arrays have no property-level mapping). Data Input and
Data Output are covered by late-bound contracts (`SourceFile` +
`DelayOnSourceChange` as ticks; `Destination`). The Image Sampler is covered
by a built-in contract verified against the installed assembly
(`Grasshopper.Kernel.Special.GH_ImageSampler`): `ImageFilePath`,
`ImageSaveInFile`, `ImageAutoUpdate`, `SamplerInterpolate`,
`SamplerWrapMode`, `SamplerDomain` (as `interval2d:`) and `SamplerFilter` —
the members its native `Write()` persists. The embedded `LocalImage` bitmap
is a re-suppliable payload and is intentionally not captured; the derived
`ImageBitsLocked` flag has no writable member. Any remaining untested
components still need verified member contracts before they can claim
restore.

### 1.3 Data-tree items degraded to `text:` silently (spec + impl) — **fixed**

`InternalizedDataHandler` used to fall back to `text:{goo}` for any value type
with no serializer — a Curve param received a *text item*, worse than an
explicit loss. Three structural problems, all addressed:

- No `null` item representation → indices shifted. Now `null:` preserves the
  actual empty slot.
- No typed fallback → `unhandled:<clr-type>[:<summary>]` declares the loss;
  referenced Rhino geometry emits `unhandled:<goo-clr-type>:Referenced Rhino
  geometry` **with no object ID**.
- Deserializers never replaced markers with text or a default valid goo, and a
  tree is **not applied at all** when indexes cannot be preserved — no shifted
  or partial application.

### 1.4 Missing data types (spec + impl) — **P1 items fixed**

Only 15 prefixes existed. Under §principles-3 the ranking is by *logic value* —
types that carry definition logic rank first; opaque payload carriers
(`ghgoo:`, `onbase64:`) are deferred to §4.

| Priority | Type | Status |
|---|---|---|
| High | `transform:` (4×4) | implemented |
| High | `interval2d:` | implemented |
| High | `datetime:`/`date:` | implemented (`datetime:`) |
| High | `unhandled:` declared-loss marker | implemented |
| High | `null:` | implemented |
| Medium | `complex:` | implemented — `complex:re,im` on `Grasshopper.Kernel.Types.Complex` |
| Medium | `matrix:` | implemented — `matrix:RxC;v00,…` row-major on `Rhino.Geometry.Matrix`; deserialization is Rhino-gated (`rhcommon_c`) |
| Medium | `path:` | implemented — `path:{i;j;…}` on `GH_Path` (canonical `ToString`/`FromString` form; bare `i;j` and empty payloads accepted on read) |
| Low | `guid:` | implemented — ordinary UUID **value**, never a Rhino object reference |
| Low | `culture:`, `char:` | implemented — `culture:<name>` (empty = invariant) and `char:<c>` |

### 1.5 Param-level fields missing (spec + impl) — **partially fixed**

- `wireDisplay` (`Default`/`Hidden`/`Faint`) — implemented on both inputs and
  outputs.
- `access` on regular params — serialized only for script params
  (`ScriptIOHandler`); normal `GH_ParamAccess` is an author-declared default
  that ships with the component type, so it is intentionally not captured.
- `isOptional` — `GH_Param.Optional` is likewise author-declared at parameter
  registration and intentionally not captured. (`isRequired` exists but is
  scoped to variable-parameter declarations.)
- `iconDisplayMode` on components — **out of scope** for this roadmap; not
  pursued.

### 1.6 `thinComponents` audit under-reported (impl) — **fixed**

`CanvasReader` used to flag a component as thin only when
`isFromExternalPlugin && Extensions.Count == 0` — native objects were never
flagged and `gh.generic.state` counted as "handled".

Implemented fix: coverage is now classified once during capture and returned
through the typed operation boundary (`Serialize(..., out coverage)` →
`GhJsonCaptureIssue` records with `notAssessed`/`dedicated`/`partial`/
`uncovered`). `partial` = only `gh.generic.state` captured state; `dedicated`
= handler evidence exists (not a fidelity guarantee); `uncovered` = advisory
heuristic for non-Grasshopper-assembly objects without extensions.
`thinComponents` consumers filter `partial`/`uncovered` from the typed list —
warning prose is never parsed.

### 1.7 Document-level state absent (spec) — **rescoped to P3, no serialization**

`metadata` has no home for `GH_Document` canvas state: `PreviewMode`
(Disabled/Wireframe/Shaded/Selected) and `PreviewMeshParameters`. The previous
`gh.document` extension sketch also carried preview colour and the named
`ConstantServer` constants — both are **dropped** from scope.

P3 direction changed: preview mode and mesh handling are served by
**GhJSON.Grasshopper + SmartHopper MCP tooling** (a read/apply path around the
live document), not by serializing document state into GhJSON.

### 1.8 No nested-document mechanism (spec) — **specified, implementation pending**

Cluster, Cluster Input/Output could not be represented. The `gh.cluster`
extension now defines the shape (specification §7.8, extensions §5.14,
`gh.cluster.schema.json`): an embedded **full GhJSON document** (recursive —
clusters nest) plus ordered `inputs`/`outputs` hook declarations that match
the outer parameters (hook order = pivot Y, then X, then document order).
Hooks serialize as ordinary components inside `document`; `protected` and
`filePath` cover the password-protected and file-referenced cases whose
content is intentionally not captured. **Grasshopper-side handler
implementation is still pending** in ghjson-dotnet (`ClusterHandler` wraps
the rebuilt document via `GH_Cluster.CreateFromDocument`). Hops-style remote
definitions remain **out of scope** (third-party, not pursued).

### 1.9 Dependency attribution followed CLR assembly, not plugin registration (spec + impl) — **fixed**

`metadata.dependencies` listed the CLR assembly names of captured objects.
Hosted types defeat that: a component hosted inside another framework (e.g. a
Python component configured by a Ladybug Tools user-object package) carries
the *host* type's `ComponentGuid`, so CLR-assembly attribution named the
scripting host, not the product a user must install.

Implemented fix: attribution resolves each object's `ComponentGuid` through
the Grasshopper component server (`FindAssemblyByObject`), emitting
`GH_AssemblyInfo.Name` for non-core libraries — the same name shown in the
plugin installer. Objects whose GUID no registered library serves (missing
plugin, or user-object-only packages whose proxies are `Kind=UserObject`
rather than a compiled library) are recorded in
`metadata.unresolvedDependencies` as `{ componentGuid, name?, source? }`
markers deduplicated by GUID — the dependency signal is preserved without
inventing a library name. When the component server is not loaded (off-Rhino
hosts), the legacy CLR-assembly heuristic applies as a fallback.

### 1.10 Multi-source wire order was not preserved (spec + impl) — **fixed**

Grasshopper merges a parameter's sources in `IGH_Param.Sources` order — the
order wires were added. `connections` was emitted in extraction order
(iterating each object's output recipients), so wires into one destination
parameter could serialize in an order that did not match `Sources`; replay
rebuilt a different merge order for list-access inputs.

Implemented fix: `CanvasReader.ExtractConnections` captures each wire's
source index inside the destination parameter's `Sources` and emits the
array ordered by (`to.id`, `to.paramIndex`, source index). Since
`AddSource` appends, consumers replaying the array in document order rebuild
the captured order. Specification §4.6 now documents wire-order semantics.
Recipient→owner resolution also no longer depends on
`IGH_Param.Attributes` (null until `CreateAttributes` runs), so extraction
works for objects not yet added to a document.

### 1.11 Present-but-unresolvable `componentGuid` fell back to name matching (impl) — **fixed**

`ComponentInstantiator.Resolve` tried the GUID first but then fell through
to name/alias matching. A `componentGuid` that is present but unresolvable
on the target machine (plugin not installed) therefore produced a *different
component* chosen by name — the same silent-substitution class §3.4 warns
producers about when the GUID is simply wrong.

Implemented fix: a present `componentGuid` is treated as an assertion of
type identity. When `EmitObjectProxy(componentGuid)` yields no live proxy,
instantiation stops with a `component.unresolved-identity` diagnostic and
the component is left unplaced; name/alias matching only applies when
`componentGuid` is absent. Specification §3.4 documents the rule.

---

## 2. Prioritized roadmap

Priorities assume the SmartHopper use-case: AI generation (`gh_put`) and
fidelity for mixed human/AI documents (`gh_get`), with the generic-first
principle above.

### P0 — every definition is affected — **implemented (unit-tested, no live pass)**

| # | Item | Status |
|---|---|---|
| 1 | **Variable-parameter reconcile** for `inputSettings`/`outputSettings` | done — grow-only maintenance, slot binding for variable sides, unique-name binding for fixed, typed mismatch warnings |
| 2 | **Generic state round-trip** — explicit registered-member contract (same members both directions, shared prefix codec, diagnostics) | done — MD Slider only; registry is internal, no public third-party facade yet |
| 3 | Fix `thinComponents` audit | done — typed capture coverage at operation boundary |
| 4 | `wireDisplay` in `parameterSettings` | done |

### P1 — high-frequency stateful objects & data types — **implemented (unit-tested, no live pass)**

| # | Item | Status |
|---|---|---|
| 5 | **MD Slider** — `Value`, X/Y/Z intervals, `SliderMode` | done — registered contract, JSON round-trip tested |
| 6 | **Geometry Pipeline** — layer/name/type filters, include flags, group-by | done — registered `gh.generic.state` contract (7 verified members), JSON round-trip tested |
| 7 | **Digit Scroller** — value/min/max/decimals | done — registered contract (`Digits`/`Radix`/`Prefix`/`Suffix`/raw `Value`); restore writes the digit cells through the display-symmetric `GH_DigitNumber` setter plus `m_currentValue`, avoiding the asymmetric raw→display corruption the native `Read` path has |
| 8 | **Control Knob** — value/range/decimals | done — registered contract (`Minimum`/`Maximum`/`Range`/`Decimals`/`Limit`/`Value`), matching the native `DialData` archive items |
| 9 | **Expression / Evaluate / F1–F4** — expression text | done for `Component_Expression` (late-bound `Expression` contract); **Evaluate needs no handler** — its expression is a wired input param and its variable params reconcile via the P0 handler; **F1–F4 skipped** — obsolete+hidden, only a private cached-expression member exists |
| 10 | **Stream Gate / Stream Filter** — gate index + variable-param reconcile | done — **resolved, no handler needed**, re-verified by reflection + IL on the installed assembly: `GH_StreamGateComponent` declares **zero** instance fields/properties and does **not** override `Write`/`Read`, so native persistence carries only the standard `GH_Component` items (`PrincipalIndex`, `DataComparison`, params) — there is no gate-index member to capture; the gate selection is a wired input. The variable-param reconcile plus input/output wiring covers the whole state |
| 11 | `transform:` + `interval2d:` + `datetime:` data types | done |
| 12 | `unhandled:` declared-loss marker + `null:` item + index preservation | done — `guid:` shipped as ordinary UUID value |
| 13 | ~~`access` + `isOptional` on regular params~~ | descoped — author-declared defaults that ship with the component type |

P2 prerequisite: handler/member contracts require **official Grasshopper
documentation or Visual Studio object inspection** — property names, types and
setter semantics must be verified before registration; nothing is assumed.

### P2 — verified member contracts & remaining data types

| # | Item | Notes |
|---|---|---|
| 14 | `gh.graphmapper` — graph type + archive parameters + domain | **implemented** — `GraphMapperHandler` covers all eleven native `IGH_Graph` types (domains + `lockGrips` + the graph's own `GH_IO` archive chunk projected to JSON, transactional restore verified by re-writing the chunk); grip positions are derived state and no longer the payload — gaussian/perlin mirror grips cannot be replayed without losing parameters |
| 15 | `gh.gradient` — grip stops (position+color) | **implemented** — `GradientHandler` captures `GH_Gradient.Linear` + ordered grips (position + left/right `argb:` colors); strict `gh.gradient.schema.json`; verified with standalone SDK objects in unit tests, not live Rhino |
| 16 | `gh.colourwheel` — colour + wheel mode | **implemented** — dedicated `ColourWheelHandler` (the grip arrays have no property-level mapping); captures `style` + ordered `grips`/`luminance`/`saturation`/`ranges` through the native `ColourGrips` archive chunk; strict `gh.colourwheel.schema.json`; verified with standalone SDK objects in unit tests, not live Rhino |
| 17 | `gh.calendar` — selected date/time | **implemented via `gh.generic.state`** — late-bound `LocalDate` contract on `CalendarObject` uses the `datetime:` codec (P1-11); resolved when `MathComponents.gha` is loaded |
| 18 | `gh.imagesampler` — file ref + sampling settings | **implemented via `gh.generic.state`** — verified by reflection + native `Write`/`Read` IL against the installed assembly (`Grasshopper.Kernel.Special.GH_ImageSampler`, compile-time type in Grasshopper.dll): registered contract captures `ImageFilePath` (restored through the same `set_ImageFilePath` sink the native `Read()` uses, behind its `File.Exists` guard — a missing file reports `generic-state.write-failed` instead of silently dropping the path), `ImageSaveInFile`, `ImageAutoUpdate` (restored through the private `m_autoUpdate` field — the native `Read()` sink — so no file-watcher/`rhcommon_c` dependency is triggered), `SamplerInterpolate`, `SamplerWrapMode` (`WrapMode` enum name), `SamplerDomain` (`interval2d:` UVInterval) and `SamplerFilter` (`GH_SamplingFilter` enum name) — matching the native archive items `FilePath`/`SaveInFile`/`AutoUpdate`/`Interpolate`/`Wrap`/`Umin…Vmax`/`Filter`. The embedded `LocalImage` bitmap and derived `ImageBitsLocked` flag are intentionally not captured (re-suppliable payload; read-only derived state) |
| 19 | `gh.sketch` — sketch curves | curve payloads; benefits from `onbase64:` |
| 20 | `gh.pathmapper` — lexicon | **implemented** — `PathMapperHandler` captures ordered `GH_LexerCombo` source/target masks; strict `gh.pathmapper.schema.json`; verified with standalone SDK objects in unit tests, not live Rhino |
| 21 | `gh.trigger` — interval/enabled/schedule | **implemented via `gh.generic.state`** — `GH_Timer` contract captures `Interval` (≤0 = manual triggering) and `LockTargets`; the remembered interval and locked target list are not publicly writable and stay uncaptured |
| 22 | `gh.pointlist` | **resolved — no bespoke extension** — Point List is a viewport point-*index* display, not an editable list; its points/size arrive as ordinary inputs ([GH_PointListComponent](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.special.gh-pointlistcomponent/); [David Rutten on the display-only design](https://discourse.mcneel.com/t/has-point-list-in-gh-for-windows-been-deleted/72043)). No extra serializable state verified — revisit only if one is found |
| 23 | `gh.datainput`/`gh.dataoutput` | **implemented via `gh.generic.state`** — verified against the installed SDK: `IOComponents.DataIO.DataInputComponent`/`DataOutputComponent` (IOComponents.gha, `IGH_VariableParameterComponent`). Both are `.ghdata` file-exchange components whose only serializable state is config: Data Input keeps `SourceFile` + `DelayOnSourceChange` (native `UpdateDelay`, carried as `DelayOnSourceChangeTicks` — no `TimeSpan` codec), Data Output keeps `Destination` — both plain file paths chosen via a `*.ghdata` picker. The native archive's `RelativePath` flag is derived by the setters. `.ghdata` file **contents** are never serialized (§principles-3): Data Input's output-parameter topology comes from the file via `TopologyAdjustment`, so wiring to a source that does not exist on the target machine degrades to ordinary missing-parameter warnings |
| 24 | `complex:` + `matrix:` + `path:` data types | **implemented** — `complex:re,im` (`Grasshopper.Kernel.Types.Complex`), `matrix:RxC;v00,…` row-major (`Rhino.Geometry.Matrix`), `path:{i;j;…}` (`GH_Path` canonical form), plus `culture:<name>` and `char:<c>` promoted out of the §4 deferral (`guid:` done in P1); `matrix:` deserialization is Rhino-gated — `Rhino.Geometry.Matrix` construction requires `rhcommon_c`, so only `IsValid`/prefix paths are unit-tested |
| 25 | `gh.genepool` — Gene Pool values/bounds/count/decimals | **implemented** — `GenePoolHandler` against the surface verified in GalapagosComponents.gha (`GalapagosGeneListObject`): captures bounds/count/decimals plus the full ordered value list (midpoint-padded, clamped to range); all-or-nothing restore re-applied in the native `decimals → bounds → count → values` order with post-write verification; strict `gh.genepool.schema.json`; unit-tested on a stand-in type. *Correction (2026-12):* the real indexer is `[IndexerName("Value")]` (IL `set_Value`), so restore must rebuild `m_values` via `Clear()`/`Add()` exactly like the native `Read()` — the earlier `set_Item`-based surface failed closed against the live object |
| 26 | `gh.galapagos` — solver settings + genome/fitness links | **implemented** — `GalapagosHandler` projects the complete `GP_SolverSettings` surface to typed JSON (enum names verbatim, `Infinity`/`-Infinity`/`NaN` strings for non-finite doubles, coupling/coalescence/mutation tables) and resolves the genome-list/fitness references through the new `IDocumentLinkHandler` pass (guids → component ids on capture, resolved post-placement); restore validates everything, mutates a settings copy, then assigns via `Settings`; strict `gh.galapagos.schema.json`; unit-tested, not live Rhino |
| 27 | Fitness Landscape — colour/contour mode + remap flag | **implemented via `gh.generic.state`** — late-bound contract on `GalapagosComponents.GalapagosFitnessLandscape` captures the three members its native `Write()` persists (`_colourMode`/`_contourMode`/`_RemapLandscape`); the computed contour/peak run data is excluded |
| 28 | `octopus.solver` — Octopus solver links + GA scalar settings | **implemented** — `OctopusHandler` against the surface verified in Octopus.gha (`Iterator_Component`/`GA`): `genomes`/`objectives` document links plus `genomeSettings`/`objectiveSettings` wrapper lists (incl. `id: null` pseudo-objectives) and a 53-member scalar `GA` whitelist rebuilt onto a fresh `GA` instance; the native GZip+`BinaryFormatter` `gaByteArr` snapshot is intentionally not reproduced (declared-loss runtime state); strict `octopus.solver.schema.json`; unit-tested, not live Rhino |
| 32 | `metahopper.selection` — MetaHopper select-button family | **implemented** — `MetahopperHandler` against the surface verified in metahopper_0.gha: every `MetaHopper.MH_SelectButtonComponent` descendant (15 components incl. Bake Object, Get Selected Objects, Hide/Show, Set Panel/Scribble/Sketch) persists one `selection` document link list (active-first union), restored into the component's pending-guid list so the plugin's own `processGuids`/`isValidObject` path resolves it; companion types ride late-bound `gh.generic.state` contracts — `GroupToggler` (`Enabled`/`ToggleVisible`/`ToggleActive` private fields; native `Read()` uses strict `GetBoolean` so sparse-chunk replay would throw) and `InputNameComponent` (`HasNameParameter`). `MagicSwatch.Color` is session-only — its native `Write()` does not persist it — and is intentionally not captured; strict `metahopper.selection.schema.json`; unit-tested, not live Rhino |
| 33 | `urbano.state` — Urbano component items + input-param values | **implemented** — `UrbanoHandler` against the surface verified in the obfuscated Urbano.gha: `items` replays top-level archive strings (`Persona` on `ADPAbstractComponent` descendants, `AmenityCapacityData`) through `Read()` overlaid on the live archive whose TryGet semantics leave standard fields untouched (verified on the installed build); `parameters` restores each input param's `Value` item — `ga`-family multi-selects by remarking the public `Dictionary<string,bool>` option field (whole-set replace), `gd`-family toggles onto the public `Boolean` field plus its `Action<bool>` callback. Member names are obfuscation artifacts — detection is by field shape; strict `urbano.state.schema.json`; unit-tested, not live Rhino |

### P3 — structural, low urgency

| # | Item | Notes |
|---|---|---|
| 29 | **Cluster / nested documents** (`gh.cluster`) | **implemented** — `ClusterHandler` (priority 1200, above variable-parameter reconcile) wraps the rebuilt embedded document via `CreateFromDocument`, patches hook custom names/access from the ordered `inputs`/`outputs` declarations, and synthesizes hooks for signature-only payloads; verified with standalone SDK objects in unit tests — the `GH_Document` wrap itself is not exercisable off-Rhino |
| 30 | Document preview mode + mesh handling | via GhJSON.Grasshopper + SmartHopper MCP read/apply path — **no serialization** into GhJSON; colours and constant-server state dropped |
| 31 | `metadata.dependencies` | **retrieve only** — populated when `metadata` is included; attributed via the component server per §1.9 (hosted plugins resolve to the real product; unserved GUIDs surface in `metadata.unresolvedDependencies`). Surface as-is: no version-pinning promise and no broader plugin-validation claim |

Out of scope for this roadmap: Hops remote definitions, `iconDisplayMode`.

---

## 4. Deliberately deferred

Design decisions made against §principles-3 — revisit only if the scope
widens from logic fidelity toward file fidelity.

| Item | Rationale for deferral |
|---|---|
| `ghgoo:` (base64 `IGH_Goo` chunk) / `onbase64:` (OpenNURBS chunk) | Opaque payloads: a human can re-supply geometry manually; AI cannot author or reason over base64 anyway. The `unhandled:` marker (P1-12) covers the honest-loss contract. |
| `rhinoRef:` session-local object references | Out of scope by design — never emit session-local IDs. |
| AI-readable geometry summaries (type/bounds/counts for opaque chunks) | Only meaningful alongside an opaque chunk; revisit with `ghgoo:` if it ever lands. |
| Sketch curve payloads inside `gh.sketch` | Same class as geometry payloads; `gh.sketch` may still land as text/metadata-only if needed. |
| ~~`culture:` / `char:` serializers~~ | **Implemented** — promoted out of deferral; rare params but cheap to support (`culture:<name>`, empty = invariant; `char:<c>`). |
| ~~Wallacei optimizer (`gh.wallacei`)~~ | **Superseded** — a compiled plugin exists after all: `Wallacei_7WIP.gha` hosts the `Wallacei X` engine component, now covered by the `wallacei.solver` archive-projection extension (§5). The Wallacei *Analytics* `.ghuser` tools remain user objects and resolve via the user-object path; the earlier cluster-user-object reasoning applies only to them. |

---

## 3. Coverage snapshot (verified live pre-P0/P1, 2026-11-23)

> The snapshot below records the *pre-change* live verification. Post-P0/P1
> behavior is unit-tested only — a live Rhino pass is still owed before these
> claims are re-confirmed.

**Round-trips fully:** components with no custom state, Number Slider, Panel,
Value List, Scribble, Button, Boolean Toggle, Colour Swatch, File Path,
C#/Python3/IronPython/VB/GhPython scripts (incl. marshalling + out modifiers),
groups (name/color/members), param modifiers (mapping/simplify/reverse/
reparameterize/invert/unitize/principal/expression), nicknames, hidden/locked/
selected, internalized data for the supported types incl. `null:`/`unhandled:`
markers, runtime data (opt-in), warnings/errors/remarks.

**Expected to restore post-P0/P1 (unit-tested, pending live confirmation):**
variable-parameter count reconciliation on Merge/Stream Filter/Stream Gate/
Entwine/Concatenate/Pick'n'Choose and third-party variable components;
MD Slider registered state (`Value`, intervals, `SliderMode`); Control Knob,
Digit Scroller, Geometry Pipeline and Trigger registered state; Expression
and Calendar via late-bound contracts; Data Input (`SourceFile` +
`DelayOnSourceChangeTicks`) and Data Output (`Destination`) via late-bound
contracts; Colour Wheel via `gh.colourwheel`;
classic C# Script via `gh.csharpscript`, legacy C#/VB Script via
`gh.legacyscript`, and the obsolete VB Script variant via `gh.vbscript`.

**Optimizer plugins (unit-tested, pending live confirmation):** the bundled
Gene Pool (`gh.genepool`), the Galapagos solver (`gh.galapagos` — settings
projection plus genome/fitness document links), the Galapagos Fitness
Landscape (late-bound `gh.generic.state` contract), and the third-party
Octopus solver (`octopus.solver` — links, wrapper lists and the scalar `GA`
whitelist; the GZip+`BinaryFormatter` `gaByteArr` snapshot is declared-loss
by design). Wallacei is explicitly excluded — it ships no compiled plugin,
only `GH_Cluster` user objects that round-trip via `gh.cluster`.

**Still open:** `gh.generic.state` restores only registered contracts —
the Image Sampler contract is now registered and verified (P2-18). Third-party `IGH_Graph` implementations have no portable contract
(native types are all covered by `gh.graphmapper`). `complex:`/`matrix:`/
`path:`/`culture:`/`char:` data types are now implemented (P2-24); `matrix:`
deserialization is Rhino-gated (`rhcommon_c`). Document
preview state stays on the P3 tooling path.

**Declared-loss by design (§principles-3):** referenced Rhino geometry and
other opaque payloads need not round-trip — they emit `unhandled:` markers
(with no object ID) so the definition's logic stays readable and the user
knows to re-reference.

---

## 5. Third-party plugin coverage survey (2026-11-24)

Method: the installed plugin assemblies were probed by reflection — every
`GH_DocumentObject` descendant was scanned for `Write`/`Read` overrides,
persisted archive items (IL `ldstr` analysis), and public settable state —
to classify each plugin before deciding whether a bespoke extension was
warranted.

| Plugin | Verdict |
| --- | --- |
| **Ladybug Tools** | **covered via `gh.ghpython`** — verified against the installed `C:\Program Files\ladybug_tools\` layout: the 562 `.ghuser` files (ladybug 122, dragonfly 121, honeybee_* 299, fairyfly 20) are all pre-configured `ZuiPythonComponent` instances (BaseID `410755b1-224a-4c1e-a407-bf32fb45ea7e`), so the `gh.ghpython` extension captures the embedded script plus the new flag fields (`hideCodeInput`/`hideOutput`/`isAdvancedMode`/`inputIsPath`/`marshalOutGuids`) and the parameter signature. When the user object is installed, `GH_UserObjectProxy.CreateInstance` re-reads the `.ghuser` file and reinitializes the component — identity resolves as the user object. When absent but GhPython is installed, the extension's canonical-GUID fallback rebuilds the underlying `ZuiPythonComponent` with a `component.identity-fallback` diagnostic; when neither is installed, strict identity (§3.4) surfaces `component.unresolved-identity` and `metadata.unresolvedDependencies` carries `source: "userobject"` plus a `family` hint (the user object's declared category — `"Ladybug"`, `"Honeybee"`, `"Dragonfly"`, …). Two compiled plugins ship alongside: `ladybug_grasshopper_dotnet` hosts four utility components (ImageViewer with `Scale`/`DisableClickable`/`SaveImgWithCoords` — a late-bound `gh.generic.state` contract; FalseStartToggle/Samples/SortByLayers persist nothing custom); `ironbug` (OpenStudio HVAC, ~266 components) persists menu/field-set state — covered by **`ironbug.state`** (archive-delta projection, same replay contract as `karamba.state`): `InstanceVersion`/`IconDisplayMode` (base), `_dupNum` (HVAC duplicate-input flag → `AddDupParam()`), `DataFieldSetType` (ObjParams → rebuilds `FieldSet`), `_outputFrequency` (OutputParams), `OverrideMode`/`_writeMode` (SaveOSModel), `IsAirTerminalPriorToZoneEquipments`/`_allowMultiAirloops` (ThermalZone), `mapBranchToLoop` (PlantBranches), `_airloop` (VRF terminals). Caveat: `Ironbug_ObjParams`/`Ironbug_OutputParams` are `IGH_VariableParameterComponent` whose `CanInsertParameter` is always false (ObjParams `CreateParameter` throws) — their inputs restore via the components' own `AddFieldToParam`/`AddVariableToParam` APIs, not the generic reconcile; `Ironbug_PlantBranches`/`Ironbug_AirLoopBranches` are ordinary variable-param components and ride the generic path. |
| **Kangaroo2** | **resolved — no handler needed** — every goal component exposes a public `List<IGoal>` field and an `Instance:Guid`, but *zero* `Write`/`Read` overrides and no configuration properties: all state is wired parameters and round-trips through baseline machinery (same class as Point List). |
| **Pufferfish** | **resolved — no handler needed** — 523 document objects, zero persisted custom state found. |
| **Elefront** | **resolved — no handler needed** — `Write` overrides exist only on *obsolete* component variants; current components (bake, attributes, shortest-list) hold no persisted custom state beyond ordinary parameters — `ExtKey`/`ExtVal` public fields are session state even natively. |
| **Metahopper** | **implemented — `metahopper.selection` + `gh.generic.state` contracts** — the `MH_SelectButtonComponent` family (15 components) persists an ordered object-selection GUID list → `selection` document links; `GroupToggler` and `InputNameComponent` flags ride late-bound contracts. `MagicSwatch.Color` is session-only by native design. |
| **Urbano** | **implemented — `urbano.state`** — `Persona`/`AmenityCapacityData` archive items replayed through `Read()` overlaid on the live archive; input-param `Value` items (multi-select option CSVs, toggle booleans) restored onto the verified field shapes of the obfuscated build. |
| **Weaverbird** | **resolved — `gh.generic.state` late-bound contract** — reflection-probed the Yak install (`Weaverbird.Gh.CommonSdk.gha`, 48 document objects): the only custom persisted state is `ISubDBaseComponent` (abstract base of ~15 SubD/Smoothing components) writing `DynamicPreview` — a private field of nested enum type `DynamicPreviewMethods` {`Unset`, `BlockAndCancel`, `ContinueAnyways`, `LowerDown`} set through the "calculation-level" context menu. A shape-detected late-bound contract (`weaverbird-dynamic-preview`) writes the enum member by name. Other overrides (`IWbInsettingComponent`, `IWbThickeningComponent`, `EdgesComponent`, `VerticesComponent`) only re-persist standard `PrincipalIndex`/`DataComparison` items already covered by baseline machinery — no bespoke extension needed. |
| **Karamba3D** | **implemented — `karamba.state` archive-delta projection** — probed the installed 3.1.60921 build (net7.0-windows `Karamba.gha`, 367 document objects). ~106 component types persist custom archive content through the `Karamba.GHopper.Utilities.UIWidgets` bases (`GH_AsyncComponent`'s `ExecuteParallel` bool, `GH_SwitcherComponent`'s `EvalUnits` enabled-unit chunk, `GH_ReducibleComponent`'s `ParamsHidden`) plus ~15 direct components (CroSec table/selection, Export/Import, Legend, Report) with file-path/`GradientIndex`/`GuidGeneratorSeed`/`Legend_*`/`UseFuzzySearch` scalars — all scalars + the one `EvalUnits` chunk shape, self-contained `Write`/`Read` (no license or solve needed). The delta is captured verbatim (excluding the standard surface — `Hidden`/`Mutable`/`Locked` are `GH_ActiveObject` items owned by the core pipeline) and restored via `Read()` overlaid on the live archive. The ~40 `GH_Goo`/widget `Write`/`Read` types are not document objects and stay out of scope. |
| **Wallacei** | **implemented — `wallacei.solver` archive projection** — probed the installed `Wallacei_7WIP.gha` (obfuscated; item names are not persisted-visible until runtime). The Wallacei X engine (`31c3b95d-be66-41aa-9219-9fda28c0b847`) persists exactly eight custom top-level items — CSV run-results strings (`allFitness`/`allFrontIdx`/`allGenomes`/`curFrontIdx`/`curFrontIdxSave`/`popGen`/`total`) + `wlcDone` flag — captured verbatim and replayed through `Read()` overlaid on the live archive. Verified: **no instance GUIDs in the archive** — the slider/genepool gene links are not persisted (the plugin re-links via the wired `Genes` input + `wlc_` nicknames — baseline machinery), and solver *settings* are UI state outside the archive. The "Genomic Sequencing" helper (`f735c46c-…`, `gen`/`out` bools) stays uncovered — trivial two-flag surface, not the solver. Wallacei Analytics `.ghuser` tools resolve via the user-object path (same class as Ladybug). |
| **Docofossor** | **resolved — no handler needed** — ships as a single compiled-IronPython `.ghpy` (`Docofossor_0904.ghpy`) hosted by `GhPython.Assemblies.GhpyLoader`/`PythonInstantiatorProxy`: its df_* components are runtime-generated `DotNetCompiledComponent` descendants. The compiled member list contains `SolveInstance`/`RegisterInputParams`/`RegisterOutputParams`/`RunScript`/metadata getters but **no `Write`/`Read` overrides** — all state is wired parameters plus the standard `GH_Component` surface; componentGuid identity is generated per Python class and resolves through the component server. |
| **TreeFrog** | **resolved — no handler needed** — 4 components (tree path utilities shipping inside the Human folder), zero `Write`/`Read` overrides, no persisted custom state. |
| **Biomorpher** | **resolved — no handler needed** — the installed `Biomorpher.gha` (0.7.1, net48 — probed metadata-only) declares `Write`/`Read` on exactly one type, `Biomorpher.IGA.BiomorpherGoo` (a `GH_Goo` data type, not a document object). No component or parameter overrides persistence: solver state is port-driven and round-trips through baseline machinery. |
| **Wallacei Analytics** | **resolved — no handler needed** — ships as `.ghuser` user objects (`UserObjects\wallacei\Wallacei Analytics_*.ghuser`, `Wallacei_*.ghuser`), which resolve through the user-object path exactly like the Ladybug Tools packages; only the compiled `Wallacei X` engine and "Genomic Sequencing" helper live in `Wallacei_7WIP.gha`. |
| **Human** | **implemented — `human.valuelist` + `gh.generic.state` contracts** — `Human.GH_ValueList`/`Human.Deprecated.GH_ValueList_old` persist the list mode plus the ordered item list (name/expression[/selected]) → dedicated `human.valuelist` extension (same shape family as `gh.valuelist`, plus `selectedIndex` for the deprecated variant's `ListIndex`). Twenty-six companion components/params ride late-bound contracts: Bake (`DeleteOldBakes`/`PreserveTrees` fields — `PreviouslyBakedGuids`/`GuidsToDelete` Rhino-object refs excluded as session-local), `enableFullPath` prop family (CreateAttributes ×3, CreateModifyLayers, DeleteOnLayer), `explodeGeom` (BlockExplode ×2), DynamicPipeline (8 props + private `listenToAttributes` field), FilterByItem (`invert`), SelectedObjects (`liveMode`), ModifyViewport ×2 (`animateRestore`/`restoreFrames`), the screen-space family (`m_scWithvp` + `viewportFilter` on Curve/Point/Line/MeshToScreen; `viewportFilter`-only on the CustomPreview and ScreenOriented family), and ScreenToWorldTag (`scaleWithViewport`/`viewportFilter`/`endGlyph`/`drawMode` enums). Session state (`m_items` caches, `collectedData`, `doc`, `lastRestored`, `ViewportRefSize` settable-but-not-persisted) excluded. |
| **HumanUI** | **resolved — `gh.generic.state` contracts only** — nine state surfaces verified, all simple fields: `ButtonStyle`/`ClickMode`/`childStatus` plugin enums and `showLabel`/`DoVLChecking`/`enableHorizScroll`/`makeChild`/`AddEventsEnabled` booleans across ten type contracts covering the derived families by base-type walk. `SaveElementState_Component` is **excluded**: its persisted `stateSetChunk` dictionary is keyed by live WPF element instance GUIDs — session-local references that cannot resolve on restore (§principles-3). |
| **LunchBox** | **resolved — `gh.generic.state` contracts only** — eleven components persist a single mode member each: `Encryption`/`Format`/`serializer` string fields on the hash/guid/encrypt/serialize family (with the private `EnableEncryption`/`EnableSerializer`/`AssignMessage` recomputation hooks the native `Read()` invokes) and the `DataStruct` row/column boolean on the CSV/Excel/Text reader family (restored with its `_asColumns`/`_dataStruct`/`_asBlob` derived-field mirror). |
| **LunchBoxML** | **resolved — `gh.generic.state` contracts only** — `MLnodeNormalize` (`m_maxBins`/`m_useCDF` fields), `MLnodeGetColumnNames` (`columns` string array + `UpdateParamNames` output rebuild), and the three mode params (`NormalizeMode`/`ReplacementMode`/`KernelType` enum props on `*_Param` types). Public `*Int`/menu-mirror fields on trainer components are not persisted natively — excluded. |

Compiled-`.gha` plugins attribute automatically through component-server
resolution (§1.9); Ladybug-style user-object packages surface in
`metadata.unresolvedDependencies` with `source: "userobject"` and a `family`
hint (the user object's declared category, else its containing product
folder), and can still be reconstructed on a machine that has the base host
installed via the extension's canonical-GUID identity claim
(`component.identity-fallback`, §3.4).
