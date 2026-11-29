# GhJSON Extensions

GhJSON supports **extensions** to allow new object-handler features to evolve without breaking the core specification.

Extensions are used for both:

- Native Grasshopper-specific component state (under the reserved `gh.*` namespace).
- Third-party tools and plugins (under a `<plugin>.<topic>` namespace).

Extensions are intentionally constrained to avoid schema fragmentation:

- Extensions MAY only appear under:
  - `metadata.extensions`
  - `components[].componentState.extensions`
- Extensions MUST NOT change the meaning of core properties.

## 1. Goals

- Allow vendors/tools to add extra metadata for advanced reconstruction.
- Keep the base schema stable and easy to validate.
- Avoid introducing new top-level properties that would require schema version bumps.

## 2. Extension shape

An extension container is an object where:

- Each key SHOULD be namespaced, e.g.:
  - `gh.panel`
  - `gh.scribble`
  - `gh.valuelist`
  - `octopus.solver`
- Each value MUST be an object.

**Naming convention.** Extension keys follow the `plugin.topic` format —
a plugin short name plus a capability topic describing what the extension
captures. The `gh.` prefix is **reserved** for objects that ship with
Grasshopper/Rhino itself (for example `gh.valuelist`, `gh.ghpython`,
`gh.galapagos`); third-party plugins MUST NOT use it and instead publish
keys such as `octopus.solver`, `metahopper.selection` or
`smarthopper.state`.

Example:

```json
{
  "metadata": {
    "title": "Example",
    "extensions": {
      "gh.panel": {
        "text": "Hello World",
        "multiline": true,
        "wrap": true,
        "alignment": "Left",
        "bounds": ["150x100"]
      }
    }
  },
  "components": [
    {
      "name": "Panel",
      "id": 1,
      "componentState": {
        "extensions": {
          "gh.panel": {
            "text": "Hello World",
            "multiline": true,
            "wrap": true,
            "alignment": "Left",
            "bounds": ["150x100"]
          }
        }
      }
    }
  ]
}
```

## 3. How extensions relate to object handlers

In implementations, extensions typically map to **object handlers**:

- A handler MAY emit an extension block when serializing.
- A handler MAY consume an extension block when deserializing.
- Handlers SHOULD ignore unknown extension keys.

This creates a stable contract:

- Core properties remain portable.
- Optional extra fidelity is available when the corresponding handler/plugin is installed.

The `gh.*` namespace is reserved for native Grasshopper-specific extension keys — objects that ship with Grasshopper/Rhino itself — that are broadly useful but would otherwise make the base schema large and hard to maintain. Third-party plugin extensions use `<plugin>.<topic>` keys instead (see §2).

## 4. Where to place extension specifications in the ghjson-spec repo

Keep the base spec readable by placing extension specifications under a dedicated folder:

- `docs/extensions/`
  - `index.md`
  - `gh.panel.md`
  - `gh.scribble.md`
  - `gh.valuelist.md`
  - `gh.vbscript.md`
  - `gh.ghpython.md`
  - `gh.numberslider.md`
  - `vendor.<name>.<feature>.md`

`docs/extensions.md` should remain the entry point describing the extension mechanism, while each extension file documents its payload.

## 5. Officially documented extension payloads

All examples below live under `components[].componentState.extensions`.
Sections §5.1–§5.16 and §5.21 cover native Grasshopper objects (`gh.*`
keys); §5.17–§5.20 cover third-party plugins (`<plugin>.<topic>` keys).

### 5.1 `gh.panel`

```json
{
  "componentState": {
    "extensions": {
      "gh.panel": {
        "text": "Hello World",
        "multiline": true,
        "wrap": true,
        "alignment": "Left",
        "bounds": ["150x100"]
      }
    }
  }
}
```

Panel data semantics (matching `GH_Panel`):

- `multiline` maps to the panel's *Multiline Data* property: when `true`, the
  whole `text` is emitted downstream as **one** item; when `false` (the
  default), each line of `text` is emitted as a **separate** item.
- Panels have no persistent parameter store. An `internalizedData` (or
  `runtimeData`) tree on the panel's `outputSettings` maps to newline-separated
  `text` — one line per item — with `multiline: false` so the items emit
  individually. When the `gh.panel` extension also specifies `text` or
  `multiline`, the extension values win.

### 5.2 `gh.scribble`

Corners A, B, D are stored as offsets relative to the component pivot. Corner C is derived as `B + D - A` (parallelogram rule). See [specification §7.7](specification.md#77-scribble) for details.

```json
{
  "componentState": {
    "extensions": {
      "gh.scribble": {
        "text": "Design Notes",
        "fontFamily": "Arial",
        "fontSize": 14,
        "bold": true,
        "italic": false,
        "corners": ["0,0", "200,0", "0,100"]
      }
    }
  }
}
```

### 5.3 `gh.valuelist`

```json
{
  "componentState": {
    "extensions": {
      "gh.valuelist": {
        "listMode": "DropDown",
        "items": [
          { "name": "Option A", "expression": "0", "selected": true },
          { "name": "Option B", "expression": "1" },
          { "name": "Option C", "expression": "2" }
        ]
      }
    }
  }
}
```

### 5.4 `gh.vbscript`

```json
{
  "componentState": {
    "extensions": {
      "gh.vbscript": {
        "vbCode": {
          "imports": "Imports System.Math",
          "script": "A = Sin(x)",
          "additional": "' Helper functions here"
        }
      }
    }
  }
}
```

### 5.5 `gh.ghpython`

Used for old GhPython script components (`ZuiPythonComponent` from `GhPython.dll`).
This covers the generic **GhPython Script** component, **Ladybug Tools**, **Honeybee**, **Dragonfly**, and any other plugin that ships pre-configured `ZuiPythonComponent` instances.

Unlike Rhino 8 script components (`gh.csharp`, `gh.python`, `gh.ironpython`) which implement `IScriptComponent`, old GhPython components do not expose that interface. The `IScriptComponent` marshalling options are therefore **not applicable**; `marshalOutGuids` is the ZuiPython-specific output-GUID marshalling flag persisted privately by the component instead.

```json
{
  "componentState": {
    "extensions": {
      "gh.ghpython": {
        "code": "import rhinoscriptsyntax as rs\nimport ghpythonlib.components as ghcomp\n\na = x + y",
        "hideCodeInput": true,
        "hideOutput": true,
        "isAdvancedMode": false,
        "marshalOutGuids": false
      }
    }
  }
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `code` | string | **Yes** | Python (IronPython) script code |
| `showStandardOutput` | boolean | No | Whether the `out` standard output parameter is visible. Not applicable to `ZuiPythonComponent` — use `hideOutput` instead |
| `hideCodeInput` | boolean | No | Whether the built-in `code` input parameter is hidden — Ladybug-style user objects ship with it hidden |
| `hideOutput` | boolean | No | Whether the built-in `out` standard output parameter is hidden |
| `isAdvancedMode` | boolean | No | Advanced editor mode (shows the code input parameter and related UI) |
| `inputIsPath` | boolean | No | In advanced mode, whether the code input parameter takes a file path instead of literal code |
| `marshalOutGuids` | boolean | No | ZuiPython output-GUID marshalling flag (native archive item `MarshalOutGuids`) |
| `outModifiers` | object | No | Modifiers on the `out` parameter (same shape as other script extensions) |

> **Note:** For Ladybug/Honeybee components, the `code` property captures the embedded script
> for documentation and AI understanding. During deserialization on a machine where the plugin
> is installed, `AddedToDocument` may reinitialize the component from the plugin's own script files.
> The `gh.ghpython` key itself is an identity claim for `ZuiPythonComponent`
> (`410755b1-224a-4c1e-a407-bf32fb45ea7e`): when the user-object package is absent but GhPython
> is installed, a deserializer MAY rebuild the base type from this payload plus the captured
> parameter signature and report a `component.identity-fallback` diagnostic (see §3.4 of the
> specification).

### 5.6 `gh.numberslider`

```json
{
  "componentState": {
    "extensions": {
      "gh.numberslider": {
        "value": "5.5<0~10>",
        "rounding": "Float"
      }
    }
  }
}
```

### 5.7 `gh.generic.state`

The fallback capture for objects without a dedicated extension. Emitters write
it only when no specialized extension was produced; its presence signals
*partial* coverage, so audits SHOULD report such objects as thin. Verified
built-in contracts: the MD Slider, the Control Knob, the Digit Scroller, the
Geometry Pipeline, the Trigger, the Image Sampler (`ImageFilePath`,
`ImageSaveInFile`, `ImageAutoUpdate`, `SamplerInterpolate`,
`SamplerWrapMode` as a `WrapMode` enum name, `SamplerDomain` as
`interval2d:`, `SamplerFilter` as a `GH_SamplingFilter` enum name — the
members its native `Write()` persists; the embedded `LocalImage` bitmap and
derived `ImageBitsLocked` flag are intentionally not captured), plus
late-bound contracts for the Expression
(`Expression` string) and Calendar (`LocalDate` as `datetime:`) components,
for the Data Input (`SourceFile` path plus `DelayOnSourceChangeTicks` — the
file-watcher debounce encoded as `TimeSpan` ticks) and Data Output
(`Destination` `.ghdata` file path) components, and for the Galapagos
Fitness Landscape (private `ColourMode`/`ContourMode` enum names plus the
`Remap` flag — the members its native `Write()` persists).
Additional component types require an explicit registration before they can
use this extension.

```json
{
  "componentState": {
    "extensions": {
      "gh.generic.state": {
        "properties": {
          "Value": "pointXYZ:0.25,0.75,0.5",
          "SliderMode": "_3d",
          "XInterval": "interval:0<1",
          "YInterval": "interval:0<1",
          "ZInterval": "interval:0<1"
        }
      }
    }
  }
}
```

- `properties` maps **registered member names** to captured values — an
  explicit, per-object-type allowlist, not arbitrary public members. The
  contract is opt-in only: a component type must be registered with a fixed
  ordered member list before it can emit or restore this extension. There is
  no JSON-triggered setter discovery, no reflection over public writable
  members, and no opaque capture.
- The codec is typed: JSON primitives stay primitive, enums and strings stay
  strings, and Grasshopper/Rhino values use the shared prefixed formats (§6 of
  the specification — `pointXYZ:`, `interval:`, `datetime:`, `guid:`, …).
  `null:` marks an explicitly absent value.
- Capture and restore are **bidirectional through the same registered
  members**: the serializer reads each registered member through its declared
  accessor and the deserializer writes it back through its declared mutator,
  in the same registered order. Unknown property keys are ignored and SHOULD
  be reported as diagnostics; values that fail conversion are reported, never
  silently dropped.
- Members are applied after the core handlers have run, so restored values
  land on an already-configured object.

### 5.8 `gh.gradient`

Component: `Gradient` (`GH_GradientControl`). Captures the gradient's linear
flag and every grip in index order. Only `GH_Gradient.Linear` and the grips'
parameter position plus left/right colors are portable state — locked state,
the selected grip, presets, and the color-picker UI are intentionally not
captured.

```json
{
  "componentState": {
    "extensions": {
      "gh.gradient": {
        "linear": true,
        "grips": [
          {
            "position": 0,
            "left": "argb:255,0,0,0",
            "right": "argb:255,0,0,0"
          },
          {
            "position": 1,
            "left": "argb:255,255,0,0",
            "right": "argb:255,0,0,255"
          }
        ]
      }
    }
  }
}
```

- `linear` is a boolean; `grips` is an ordered array.
- `position` is a finite JSON number; implementations SHOULD NOT impose a
  `[0,1]` range unless the underlying SDK requires it.
- `left`/`right` are `argb:<a>,<r>,<g>,<b>` strings decoded through the
  shared color codec (§6 of the specification). A grip whose left and right
  colors differ is a bicolor (discontinuous) grip.
- Restore is transactional: the full payload is validated before any mutation,
  a `GH_Gradient` replacement is staged, and it is assigned to the control
  exactly once. Malformed payloads leave the live gradient untouched and
  SHOULD be reported with a `gradient.invalid-state` diagnostic.

SDK references:
[GH_GradientControl.Gradient](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.special.gh-gradientcontrol/),
[GH_Gradient](https://developer.rhino3d.com/api/gh1/type/grasshopper.gui.gradient.gh-gradient/),
[GH_Grip](https://developer.rhino3d.com/api/grasshopper/html/T_Grasshopper_GUI_Gradient_GH_Grip.htm).

### 5.9 `gh.pathmapper`

Component: `Path Mapper` (`GH_PathMapper`). Captures the ordered list of
lexer rules; each rule is the source mask and target mask of a
`GH_LexerCombo`. Mask strings keep Grasshopper path-expression semantics —
implementations MUST NOT evaluate scripts or load data/files, only parse the
mask into `GH_Lexer` objects.

```json
{
  "componentState": {
    "extensions": {
      "gh.pathmapper": {
        "rules": [
          {
            "source": "{A;B}",
            "target": "{B;A}"
          }
        ]
      }
    }
  }
}
```

- `rules` is an ordered array; `source` and `target` are nonempty mask
  strings. An empty `rules` array explicitly clears all existing rules.
- Restore is transactional: every rule is validated (nonblank masks, both
  `GH_Lexer` paths resolve) before `GH_PathMapper.Lexers` is cleared and
  replaced. Malformed payloads leave the existing rules untouched and SHOULD
  be reported with a `pathmapper.invalid-state` diagnostic.

SDK references:
[GH_PathMapper.Lexers](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.special.gh-pathmapper/),
[GH_LexerCombo](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.data.gh-lexercombo/),
[GH_Lexer](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.data.gh-lexer/).

### 5.10 `gh.graphmapper`

Component: `Graph Mapper` (`GH_GraphMapper`). Captures the graph kind, the
container's X/Y domains, the container's `LockGrips` flag, and the graph's
own persisted parameter set. All eleven native `IGH_Graph` implementations
shipped in `Grasshopper.dll` are supported; third-party implementations are
reported as capture warnings and never emit a payload, and a mapper without
a configured container emits nothing.

```json
{
  "componentState": {
    "extensions": {
      "gh.graphmapper": {
        "graphType": "linear",
        "xDomain": "interval:0<10",
        "yDomain": "interval:-1<1",
        "lockGrips": false,
        "parameters": {
          "items": {
            "A": 0.8,
            "B": -0.1,
            "x0": 0.15,
            "x1": 0.85,
            "y0": 0.02,
            "y1": 0.58
          },
          "chunks": []
        }
      }
    }
  }
}
```

- `graphType` is one of `linear`, `bezier`, `sine`, `double-sine`, `conic`,
  `gaussian`, `parabola`, `perlin`, `power`, `sinc`, `square-root` (mapping
  to `GH_LinearGraph`, `GH_BezierGraph`, `GH_SineGraph`,
  `GH_DoubleSineGraph`, `GH_ConicGraph`, `GH_GaussianGraph`,
  `GH_ParabolaGraph`, `GH_PerlinGraph`, `GH_PowerGraph`, `GH_SincGraph`,
  `GH_SquareRootGraph`). Implementations MUST NOT resolve graph types from
  CLR names or `System.Activator` — the allowlist is fixed.
- `xDomain`/`yDomain` are `interval:T0<T1` strings (§6 codec); reversed
  intervals (`interval:10<0`) are preserved. Domains must be finite and
  non-degenerate.
- `lockGrips` mirrors `GH_GraphContainer.LockGrips` (the native "Lock
  Grips" editor flag persisted in `.gh` files). Readers SHOULD tolerate its
  absence as `false`.
- `parameters` is the graph's own `GH_IO` archive chunk — the same
  `items`/`chunks` the graph's `IGH_Graph.Write` emits for `.gh` files —
  projected to JSON verbatim. **This, not the grip list, is the
  authoritative state**: every native graph regenerates its
  `GH_GraphGrip` list from these parameters on read, and several types
  (`gaussian`, `perlin`) expose redundant mirror grips whose positions
  cannot be replayed one-by-one without losing parameter state.
  - `parameters.items` maps each archive item name to a finite number
    (unindexed item) or an array of finite numbers (indexed items, array
    position = item index). Only `gh_double` items are representable;
    producers MUST NOT emit the extension for a graph whose archive
    contains other item types, unnamed items, index runs that do not start
    at zero, or a name shared by indexed and unindexed items.
  - `parameters.chunks` is an ordered array of nested chunks
    `{ "name": string, "index"?: integer, "items": {...}, "chunks": [...] }`;
    `index` is present only when the native chunk carries one (e.g. the
    two `Equation` chunks of `double-sine`). The sine-family graphs nest
    their coefficients in an `Equation` chunk; most graphs have `chunks`
    equal to `[]`.
- The parameter names are the native archive field names — e.g. `linear`
  writes `A`/`B`/`x0`/`x1`/`y0`/`y1`, `bezier` writes `cpx`/`cpy` control
  point arrays, `gaussian` writes `factor`/`mean`/`sdev`, `perlin` writes
  `amplitude`/`decay`/`frequency`/`x_offset`/`y_offset`. The set is
  whatever the native writer emits — no renaming, no reordering.
- Restore is transactional: the payload is fully validated, an archive
  chunk is rebuilt from `parameters` and fed to the factory graph's native
  `Read` + `PrepareForUse`, and the rebuilt graph MUST persist back exactly
  the documented parameters — verified by re-writing its archive chunk —
  and report `IsValid` before a detached `GH_GraphContainer` is assigned
  to `GH_GraphMapper.Container` once. A document claiming values the graph
  does not persist back (extra items, missing items, recomputed
  coefficients) is inconsistent, not merely malformed: the container stays
  untouched and a `graphmapper.invalid-state` diagnostic SHOULD be
  reported.

SDK references:
[GH_GraphMapper.Container](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.special.gh-graphmapper/),
[GH_GraphContainer](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.graphs.gh-graphcontainer/),
[IGH_Graph](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.graphs.igh-graph/),
[GH_GraphGrip](https://developer.rhino3d.com/api/gh1/type/grasshopper.kernel.graphs.gh-graphgrip/).

### 5.11 `gh.colourwheel`

Component: `Colour Wheel` (`GH_ColourWheel`). Captures the wheel style and
every colour-grip parameter that defines the generated palette: the ordered
grip angles, the two luminance stops, the two saturation stops and the
per-grip angle ranges. Editor-only state (dragging, wheel geometry) is not
captured. Values travel through the same `ColourGrips` archive chunk the
native `GH_ColourWheelState` uses for `.gh` files, so capture and restore
stay aligned with the official persistence contract.

```json
{
  "componentState": {
    "extensions": {
      "gh.colourwheel": {
        "style": "Triad",
        "grips": [0.0, 2.094, 4.189],
        "luminance": [0.0, 1.0],
        "saturation": [0.0, 1.0],
        "ranges": [0.0, 0.0, 0.0]
      }
    }
  }
}
```

- `style` is a `GH_ColourWheelStyle` name (`Monochromatic`, `Bichromatic`,
  `Complementary`, `Trichromatic`, `Triad`, `Tetrachromatic`, `Tetrad`).
- `grips`, `luminance`, `saturation` and `ranges` are ordered arrays of
  finite numbers — grip/range values are angles in radians.
- Restore is transactional: the payload is fully validated before the live
  `GH_ColourWheelState` is mutated through its native `Read` path. Malformed
  payloads leave the live state untouched and SHOULD be reported with a
  `colourwheel.invalid-state` diagnostic.

### 5.12 `gh.csharpscript`

Component: `C# Script` — the hidden classic C# editor
(`Component_CSNET_Script`, and its superseded `*_OBSOLETE` variant) that
Grasshopper still ships for backward compatibility with pre-Rhino-8
definitions. Captures the same `ScriptSource` sections as `gh.vbscript`
under a `csCode` object. Unlike VB Script the component keeps its fixed
`out`/`A` outputs, so no `showStandardOutput` option exists.

```json
{
  "componentState": {
    "extensions": {
      "gh.csharpscript": {
        "csCode": {
          "imports": "using System.Math;",
          "script": "A = Math.Sin(x);",
          "additional": "// Helper functions here"
        }
      }
    }
  }
}
```

### 5.13 `gh.legacyscript`

Component: legacy `C# Script` / `VB Script` (`ComponentLegacyCsScript` /
`ComponentLegacyVbScript`) instantiated from pre-Rhino-8 definitions. Their
source lives in a `ScriptUserData` object with plain string fields;
`language` distinguishes the two component kinds. These components implement
the old `IGH_VarParamComponent` interface rather than
`IGH_VariableParameterComponent`, so their saved input/output parameter
settings are matched by name and there is no variable-parameter grow path.

```json
{
  "componentState": {
    "extensions": {
      "gh.legacyscript": {
        "language": "csharp",
        "source": "A = x + y;",
        "extra": "// helper declarations",
        "references": ["MyAssembly.dll"]
      }
    }
  }
}
```

- `language` is `csharp` or `vb`; a payload whose language does not match
  the live component SHOULD be reported and not applied.
- `source` is the main code; `extra` is the auxiliary code section;
  `references` lists additional assembly references when non-empty.

### 5.14 `gh.cluster`

Component: `Cluster` (`GH_Cluster`, componentGuid
`f31d8d7a-7536-4ac8-9c96-fde6ecda4d0a`, Params ▸ Util). A cluster owns an
**embedded document** — a self-contained Grasshopper definition — plus two
special floating parameters that live *inside* that document: the
`Cluster Input` hook (`GH_ClusterInputHook`, componentGuid
`448de216-3a12-43cf-a135-e3bfafc87744`) and the `Cluster Output` hook
(`GH_ClusterOutputHook`, componentGuid `a4b285fe-2e13-4204-b65c-189aa6704da5`).
Each hook produces exactly one outer parameter on the cluster component.

```json
{
  "componentState": {
    "extensions": {
      "gh.cluster": {
        "inputs": [
          { "id": 3, "name": "x", "description": "first operand", "access": "item" },
          { "id": 4, "name": "y", "nickName": "Y", "access": "list" }
        ],
        "outputs": [
          { "id": 5, "name": "r", "access": "tree" }
        ],
        "document": {
          "components": [
            { "name": "Cluster Input", "componentGuid": "448de216-3a12-43cf-a135-e3bfafc87744", "id": 3, "pivot": "60,80" },
            { "name": "Cluster Input", "componentGuid": "448de216-3a12-43cf-a135-e3bfafc87744", "id": 4, "pivot": "60,160" },
            { "name": "Addition", "id": 2, "pivot": "220,120" },
            { "name": "Cluster Output", "componentGuid": "a4b285fe-2e13-4204-b65c-189aa6704da5", "id": 5, "pivot": "380,120" }
          ],
          "connections": [
            { "from": { "id": 3, "paramIndex": 0 }, "to": { "id": 2, "paramIndex": 0 } },
            { "from": { "id": 4, "paramIndex": 0 }, "to": { "id": 2, "paramIndex": 1 } },
            { "from": { "id": 2, "paramIndex": 0 }, "to": { "id": 5, "paramIndex": 0 } }
          ]
        }
      }
    }
  }
}
```

- `document` is a **complete GhJSON document** — the same shape as a root
  document, validated against `ghjson.schema.json`. Hooks appear as ordinary
  components; wiring between hooks and inner objects uses ordinary
  `connections` with `paramIndex`/`paramName`. Clusters nest recursively: a
  component inside `document` MAY itself carry `gh.cluster`. The key is
  absent when the content is password-protected, when a file-referenced
  document could not be loaded, or when only the signature is declared.
- `inputs` / `outputs` are **required** ordered arrays matching the outer
  parameters one-to-one. Order equals the outer parameter order, which
  Grasshopper derives from the hooks sorted by pivot Y, then X, then
  document order. Each entry carries `name` (required) and optional `id`
  (the hook component's `id` inside `document`), `nickName`,
  `description`, and `access` (`item`/`list`/`tree`).
- `protected` (optional, default `false`) marks a password-protected
  cluster: `document` is absent and the content can neither be captured nor
  restored. Passwords and protected content are out of scope.
- `filePath` (optional) records the referenced `.gh`/`.ghx`/`.ghcluster`
  path of a file-referenced cluster. It is informational; when `document`
  is absent consumers MAY load the file to rebuild the cluster.

Deserialization semantics:

- When `document` is present, consumers place its objects into a new
  internal document and wrap it via the cluster's own
  `CreateFromDocument` — outer parameters are rebuilt from the hooks found
  inside (typed duplicates of their recipients, or generic parameters).
- Declared `inputs`/`outputs` entries patch the matched hooks' display
  contract (`name`/`nickName`/`description` → the hook's *custom* values)
  before wrapping, and `access` applies to both the hook and the produced
  outer parameter. Matching is by `id` first, then by hook sort order.
- When `document` is absent but `inputs`/`outputs` are declared, consumers
  SHOULD synthesize one hook per entry so the outer signature still
  materializes (an empty cluster exposing the declared parameters).
- `protected: true` content is never read or written; consumers report it
  and leave the cluster empty.

### 5.15 `gh.genepool`

Component: `Gene Pool` (`GalapagosComponents.GalapagosGeneListObject`,
componentGuid `21553c44-ea62-475e-a8bb-62b2a3ee5ca5`, Galapagos ▸ Gene Pool —
ships inside Grasshopper's GalapagosComponents.gha). The pool is a decimal
list: bounds, entry count, decimal places, and the ordered values.

```json
{
  "componentState": {
    "extensions": {
      "gh.genepool": {
        "count": 4,
        "decimals": 2,
        "minimum": -10.0,
        "maximum": 10.0,
        "values": [1.5, 0.0, 0.0, 10.0]
      }
    }
  }
}
```

- `count`, `decimals`, `minimum`, `maximum` mirror the pool's editable
  bounds — all five keys are always emitted.
- `values` always carries `count` entries; on capture, slots beyond the
  stored list are padded with the bound midpoint (matching the pool's own
  value-extension semantics) and out-of-range entries are clamped.
- Decimals that cannot round-trip through a JSON number are emitted as
  invariant-culture strings; consumers MUST accept both forms.

Deserialization semantics:

- Apply `decimals` → `minimum`/`maximum` → `count` → values in order —
  this order mirrors the native `Read()` path. `Read()` rebuilds the
  private `m_values` list (`Clear()` then `Add()` per index, range
  midpoint when the archive carries no item) rather than writing through
  the indexer: the indexer's IL accessor is `set_Value`
  (`[IndexerName("Value")]`) and each write re-runs `FixValueList`, so a
  direct list rebuild is the correct — and cheaper — mirror.
- Validation is all-or-nothing: a payload whose bounds or count are
  malformed leaves the pool untouched and reports a diagnostic.

### 5.16 `gh.galapagos`

Component: `Galapagos` (`GalapagosComponents.GalapagosObject`, componentGuid
`e6dd2904-14bc-455b-8376-948bf2e3a7bc`, Galapagos ▸ Galapagos). The solver
references other document objects — the parameters it drives and the object
whose output feeds the fitness function — and owns a `GP_SolverSettings`
bag.

```json
{
  "componentState": {
    "extensions": {
      "gh.galapagos": {
        "genomes": [5, 6],
        "fitness": 9,
        "settings": {
          "solver": "GA",
          "target": "Infinity",
          "threshold": "NaN",
          "gaInitialSize": 50,
          "gaMinimumSize": 20,
          "gaInitialBoost": 2,
          "gaFruitlessLimit": 50,
          "gaInbreedingFactor": 75,
          "gaMaintainPercentage": 5,
          "gaCoupling": [
            { "algorithm": "biased", "bias": 2, "inclusionFactor": 10 }
          ],
          "gaCoalescence": [
            { "algorithm": "preference", "preferenceFactor": 80 }
          ],
          "gaMutations": [
            { "algorithm": "point", "frequency": 5, "pointRange": 1 }
          ],
          "saInitialEnergy": 100,
          "saEnergyDecay": 0.95,
          "saDriftRate": 25
        }
      }
    }
  }
}
```

- `genomes` lists the component ids of the driven parameters (gene pools and
  number sliders); `fitness` is the component id of the object feeding the
  fitness function — `null` when unlinked. Like connections, these are
  document-local ids, not instance GUIDs; links to objects not in the
  document are dropped (or nulled) with a warning.
- `settings` projects `GP_SolverSettings` to typed JSON: `solver` is the
  `GP_SolverSettings.SolverType` enum name (`None`/`GA`/`SA`/`LS`), the
  `gaCoupling`/`gaCoalescence`/`gaMutations` tables carry their
  `*Algorithm` enum names verbatim, and non-finite `target`/`threshold`/
  `saEnergyDecay` values serialize as `"Infinity"`/`"-Infinity"`/`"NaN"`
  strings. The projection is the complete persistent surface — the member
  set the plugin's own `Serialize()`/`Deserialize()` pair round-trips —
  minus derived/cached data.

Deserialization semantics:

- Settings apply all-or-nothing onto a *copy* of the live settings object:
  validate every entry (enum names included) before any member is written,
  then assign the rebuilt object back through the component's `Settings`
  property. A malformed payload leaves `Settings` untouched and reports a
  diagnostic; absent `settings` keeps the current solver configuration.
- Links resolve in a post-placement pass: `genomes` replaces the solver's
  input list in order, `fitness` assigns the single output link. Unresolved
  ids are skipped with diagnostics; explicit `null` fitness clears the link.

### 5.17 `octopus.solver`

Component: `Octopus` (`Octopus.OctopusOriginalComponent` /
`Octopus.Iterator_Component`, componentGuid
`f0913905-0d71-4c22-b63d-60d6e6cf4cf6` — third-party Octopus plugin).
Octopus drives an ordered list of genome parameters and reads an ordered
list of objective/constraint objects; its `GA` object carries the solver
state plus one `GHGA_ParameterWrapper` per genome and one
`GHGA_NumParameters` per objective.

```json
{
  "componentState": {
    "extensions": {
      "octopus.solver": {
        "genomes": [3],
        "objectives": [7],
        "settings": {
          "populationSize": 42,
          "mutationRate": 0.15,
          "keepExtremes": true
        },
        "genomeSettings": [
          {
            "id": 3,
            "paramType": 1,
            "poolIndex": 2,
            "name": "pool",
            "minSlider": -5.0,
            "maxSlider": 5.0,
            "minSliderSet": -4.0,
            "maxSliderSet": 4.0,
            "value": 1.5,
            "modify": false
          }
        ],
        "objectiveSettings": [
          {
            "id": 7,
            "objType": "GH",
            "name": "fitness",
            "givenName": "mass",
            "listIndex": 0,
            "canvasName": "Fit",
            "checkMax": true,
            "maxVal": 99.5,
            "forceDiversity": true,
            "modify": false,
            "showOnAxes": [true, false, true, false, true]
          },
          {
            "id": null,
            "objType": "GeneticDiversity",
            "name": "diversity",
            "listIndex": 1
          }
        ]
      }
    }
  }
}
```

- `genomes` / `objectives` are ordered component-id lists — the solver's
  gene parameters and its objective/constraint recipients respectively
  (component ids like connections, never instance GUIDs).
- `settings` is the *persistent scalar whitelist* of the `GA` object (see
  `octopus.solver.schema.json` for the full key list — population/archive
  sizes, rates, probabilities, export and history flags). The native
  archive additionally stores a GZip-compressed `BinaryFormatter` snapshot
  of `GA` which is intentionally **not** reproduced — runtime caches,
  populations and meshes never serialize.
- `genomeSettings` mirrors the `GA.Inputs` wrapper list in order:
  `paramType` distinguishes driven number sliders (`0`) from gene pools
  (`1`, with `poolIndex`), the `minSlider`/`maxSlider`/`minSliderSet`/
  `maxSliderSet` pairs carry the wrapped parameter's range and the solver's
  recorded range, `value` is the current slider position, and `modify`
  marks user-edited entries.
- `objectiveSettings` mirrors `GA.Outputs` in order: `id` is the component
  id of the linked object, or `null` for Octopus's built-in
  pseudo-objectives (`objType` `GeneticSimilarity`/`GeneticDiversity`);
  `showOnAxes` carries the five parallel-coordinate visibility flags.

Deserialization semantics:

- Links resolve in a post-placement pass into the component's gene/objective
  guid lists; unresolved ids are skipped with diagnostics.
- When any of `settings`/`genomeSettings`/`objectiveSettings` is present, a
  detached `GA` is constructed, populated (scalars first, then both wrapper
  lists — wrappers bind the resolved parameter/objective objects), and
  assigned to the component so the solver rebuilds its connectivity from it.
  Validation is all-or-nothing: a malformed payload leaves the component
  untouched. A links-only payload never resets an existing `GA`.

### 5.18 `metahopper.selection`

Component family: any `MetaHopper.MH_SelectButtonComponent` descendant from
the third-party MetaHopper plugin — Bake Object (`db1bf041-cb53-3a34-809e-d3dcc0009d9d`),
Best Practicizer (`c2f0599b-6fc3-3c7f-97e9-61923ce839fc`),
Control Wire Display (`0e4cb275-959b-374f-9fbc-2f1d0b5b3d24`),
Enable/Disable Object (`67e10e5b-9539-352e-b5de-5016c974b420`),
Expire Object (`2e211f71-bdc2-3e17-b4f5-c016e89a63af`),
Get Selected Objects (`210eeeee-c755-3b82-bf79-7e34623f3c9c`),
Hide/Show Object (`5e55d1e9-cdf6-3583-ab7d-90c0ee7275fa`, deprecated
`8a042660-fb83-37d9-a6db-7e91c0e7df1d`), Label Groups
(`156794f8-661f-36c4-9b76-28daaae54282`), Move Object
(`3139d99d-2464-36d6-bb85-7dba0a2d967f`), Rename Object
(`acf93372-9778-3a11-8f60-51220c69893a`), Set Group
(`102ed55e-d9eb-38b1-922e-f0aa31f6b38a`), Set Panel
(`9d504613-aa69-3624-95d9-655982087452`), Set Scribble
(`9cde6805-cedc-3ea9-bde3-cf27aecd2a4b`), Set Sketch
(`f507b80f-6fd2-3013-a8c4-5244b53004c5`). Detection is by the
`MetaHopper.MH_SelectButtonComponent` full type name in the base-type chain,
not by component GUID, so the family covers future members automatically.

The family's only persisted state is the **ordered list of canvas objects the
component acts on**, which the native archive stores as `Object[i]` GUID
items plus `ObjectCount`/`AllObjects` markers. GhJSON serializes them as
document-object links — component ids, never instance GUIDs:

```json
{
  "componentState": {
    "extensions": {
      "metahopper.selection": {
        "selection": [5, 6, 12]
      }
    }
  }
}
```

- `selection` lists the component ids of the held objects — active objects
  first, then inactive, mirroring the native union order. Links to objects
  not in the document are dropped with a warning.
- The component's behavior itself (bake, rename, hide…) is fixed by its
  type; the selection list is the complete custom state.

Deserialization semantics:

- Links resolve in a post-placement pass: each resolved object's
  `InstanceGuid` is appended to the component's pending-guid list — the same
  private list its native `Read()` fills — and the plugin's own processing
  pass (`processGuids`, invoked by `BeforeSolveInstance` or immediately when
  reachable) resolves it into the active/inactive sets through
  `isValidObject` filtering. Unresolved ids are skipped with diagnostics.
- Companion types ride late-bound `gh.generic.state` contracts, not this
  extension: `MetaHopper.GroupToggler` (`Enabled`/`ToggleVisible`/
  `ToggleActive` — private fields; its native `Read()` uses strict
  `GetBoolean` so a sparse-chunk replay would throw) and the
  `MetaHopper.InputNameComponent` family (`WrapDataN`/`WrapList`;
  `HasNameParameter`). `MetaHopper.MagicSwatch`'s `Color` is session-only —
  its native `Write()` does not persist it — and is intentionally not
  captured.

### 5.19 `urbano.state`

Component family: the third-party Urbano urban-analytics plugin (an
obfuscated .NET assembly — type and member names are obfuscation artifacts
of the installed build). Two persisted surfaces exist:

- `ADPAbstractComponent` descendants persist a `Persona` archive string —
  the newline-joined activity-demand entries — and `AmenityCapacityComponent`
  persists `AmenityCapacityData`. Both `Read()` overrides use `TryGet`
  semantics, so replaying only these items restores them without disturbing
  standard fields.
- Urbano input parameters persist a custom `Value` item: the `ga`-family
  multi-select params (e.g. "Load ADP Data"; backed by a public
  `Dictionary<string,bool>` option field) carry a comma-separated list of
  selected option keys, and the `gd`-family toggle params carry a boolean
  (backed by a public `Boolean` field plus an optional `Action<bool>`
  change callback).

```json
{
  "componentState": {
    "extensions": {
      "urbano.state": {
        "items": {
          "Persona": "Work,0.5\nHome,0.7"
        },
        "parameters": {
          "Load ADP Data": "Manhattan, NYC - Weekday (24hr),Walkscore",
          "Normalize": true
        }
      }
    }
  }
}
```

- `items` maps top-level archive item names to the verbatim string the
  component's `Write()` produced. Keys outside the known set are ignored
  with a diagnostic.
- `parameters` maps input-parameter names to their persisted `Value`:
  string for `ga`-family multi-selects (CSV of selected option keys —
  note option keys may themselves contain commas; the CSV is the native
  join and is stored verbatim), boolean for `gd`-family toggles. Names
  matching no input parameter are skipped with diagnostics.

Deserialization semantics:

- `items`: replay the listed items through the component's native `Read()`,
  overlaid on the live archive as described for `karamba.state` (§5.23) —
  the replay chunk is seeded from the target object's own `Write()` output,
  then payload-supplied items are removed (`RemoveItem` — GH_IO `Set*`
  throws on duplicate names) and re-applied. The `TryGet` reads restore the
  custom state while leaving standard fields (`NickName`, etc.) and the
  parameter list untouched — verified against the installed build.
  Components whose type cannot provide the items report a diagnostic.
- `parameters`: match input parameters by name. For `ga`-family params,
  replace the selection set — reset every entry in the option dictionary,
  then mark each CSV key selected; for `gd`-family params, assign the
  boolean field and invoke the `Action<bool>` callback when present. Because
  member names are obfuscation artifacts, consumers SHOULD detect the
  families by field *shape* — a public `Dictionary<string,bool>` field marks
  a multi-select, a public `Boolean` field beside an `Action` field marks a
  toggle — rather than by member name. Values that match neither shape are
  skipped with diagnostics.

### 5.20 `human.valuelist`

Component family: the third-party Human plugin's own value-list parameter
objects in `human.gha` — `Human.GH_ValueList` (componentGuid
`8fb691ed-7c6a-43ce-b0eb-d68bcca03c14`) and the deprecated
`Human.Deprecated.GH_ValueList_old`
(`890b246e-52d7-4ffa-b58c-04111ae8bbe8`). Both are
`GH_Param<IGH_Goo>` descendants whose whole custom state is the list mode
plus the ordered item list — the same conceptual surface as the native
Value List (`gh.valuelist`), on a plugin-owned type:

- `Human.GH_ValueList` persists `ListMode` (a
  `Grasshopper.Kernel.Special.GH_ValueListMode` int) plus `ListCount` and
  one `ListItem` chunk per entry (`Name`/`Expression`/`Selected`).
- `Human.Deprecated.GH_ValueList_old` persists `UIMode`, `ListIndex`
  (single-selection index) plus `ListCount` and `ListItem` chunks
  (`Name`/`Expression` only — no per-item selection).

```json
{
  "componentState": {
    "extensions": {
      "human.valuelist": {
        "listMode": "CheckList",
        "items": [
          { "name": "First", "expression": "1", "selected": true },
          { "name": "Second", "expression": "2", "selected": false }
        ]
      }
    }
  }
}
```

- `listMode` is the `GH_ValueListMode` enum name — identical enum and
  semantics to `gh.valuelist`.
- `items` preserves native order; `selected` is the current variant's
  per-item flag and is omitted on the deprecated variant.
- `selectedIndex` carries the deprecated variant's `ListIndex` (a single
  selected position); it is omitted or `null` on the current variant.

Deserialization semantics:

- Restore mirrors each type's native `Read()`: on `Human.GH_ValueList`
  assign `ListMode`, clear `m_userItems`, then append rebuilt
  `GH_ValueListItem(name, expression)` objects with `Selected` applied; on
  `GH_ValueList_old` assign `UIMode` and `m_index`, clear `m_values`, then
  append `AH_ValueListItem(name, expression)` objects. Unknown enum names
  and malformed items are skipped with diagnostics — never partially
  applied where the native read is atomic.
- Every other Human component with persisted state rides late-bound
  `gh.generic.state` contracts, not this extension — see
  [gap-analysis §5](gap-analysis.md#5-third-party-plugin-coverage-survey-2026-11-24)
  for the member inventory. The `PreviouslyBakedGuids`/`GuidsToDelete`
  Rhino-object references on the Bake components are session-local and are
  intentionally never captured (§principles-3).

### 5.21 `gh.toggle`

Component: `Boolean Toggle` (`Grasshopper.Kernel.Special.GH_BooleanToggle`,
componentGuid `2e78987b-9dfb-42a2-8b76-3923ac8bd91a`, Params ▸ Input). The
toggle's only custom state is the current boolean value; it rides the same
floating-parameter `outputSettings` plumbing as every `IGH_Param`.

```json
{
  "componentState": {
    "extensions": {
      "gh.toggle": {
        "value": true
      }
    }
  }
}
```

- `value` is the toggle's current state — always emitted; required.

Deserialization semantics:

- `value` assigns `GH_BooleanToggle.Value` directly. A boolean-parseable
  string (`"true"`/`"false"`) is accepted as a tolerance; anything else
  leaves the toggle untouched.

### 5.22 `wallacei.solver`

Component: the Wallacei X evolutionary engine (`componentGuid`
`31c3b95d-be66-41aa-9219-9fda28c0b847`, `Wallacei_7WIP.gha` — an obfuscated
.NET assembly, so member-level contracts are impossible). The component's
native `Write()` persists exactly eight custom top-level archive items —
seven CSV strings carrying run results and counters plus a run-completed
boolean (the "purple logo" stored-data flag):

- `allFitness`, `allFrontIdx`, `allGenomes`, `curFrontIdx`,
  `curFrontIdxSave`, `popGen`, `total` — CSV strings; `allGenomes`/
  `allFitness` may hold the whole generation history and can be large —
  captured faithfully, exactly as `.gh` stores it.
- `wlcDone` — boolean; marks a component that holds run results.

```json
{
  "componentState": {
    "extensions": {
      "wallacei.solver": {
        "items": {
          "allFitness": "3,3",
          "allFrontIdx": "7",
          "allGenomes": "",
          "curFrontIdx": "7",
          "curFrontIdxSave": "7",
          "popGen": "-1,-1",
          "total": "0",
          "wlcDone": false
        }
      }
    }
  }
}
```

- `items` maps the verified archive item names to their verbatim scalar
  values. Keys outside the verified set are ignored on restore with a
  diagnostic.

Deserialization semantics:

- Replay the listed whitelisted items (`SetString`/`SetBoolean`) through
  the component's native `Read()`, overlaid on the live archive as
  described for `karamba.state` (§5.23): the replay chunk is seeded from
  the target object's own `Write()` output, then payload-supplied
  chunks/items are removed (`RemoveChunk`/`RemoveItem` — GH_IO `Set*`
  throws on duplicate names) and re-applied from the delta. The `TryGet`
  reads restore the run-results surface while leaving standard fields
  (`NickName`, pivot, parameter signature) untouched — verified against
  the installed build. A native `Read()` failure (malformed CSV — e.g.
  non-numeric `allGenomes` values) reports `wallacei.invalid-state` and
  leaves the component in its default state.
- The engine parses each CSV and re-emits its own formatting, and it
  validates the replayed result arrays for consistency with `popGen`/
  `total`: an inconsistent set is silently discarded by the native
  `Read()` (the counters and `wlcDone` still apply). Real captures are
  internally consistent, so a faithful replay restores the run state.

**What is intentionally not captured:** solver *settings* (population
size, mutation rates, crossover options) are not persisted by the native
`Write()` at all — they live in the Wallacei editor window's own state,
not in the document archive. Gene links (the `List<GH_NumberSlider>` /
gene-pool association) are likewise absent from the archive: Wallacei
re-establishes them from the wired `Genes` input parameter plus the
`wlc_` nickname convention — both covered by baseline `connections` and
`nickName` capture. The companion "Genomic Sequencing" helper component
(`f735c46c-e49c-44de-b953-116d86999da2`, persists only `gen`/`out`
booleans) is not covered by this extension.

### 5.23 `karamba.state`

Component family: Karamba3D components (`Karamba.gha`) whose native
`Write()` persists custom archive content beyond the standard
`GH_DocumentObject`/`GH_Component`/`GH_ActiveObject` surface. The
persisted surface is an **archive delta** — non-standard scalar items
and non-standard child chunks, verified live against the installed build
(3.1.60921):

- `ExecuteParallel` (bool) — every `GH_AsyncComponent` descendant; the
  menu's parallel-execution flag.
- `EvalUnits` chunk — every `GH_SwitcherComponent`/`GH_AsyncSwitcherComponent`
  descendant (CroSec families, CodeChecker plugin sets, algorithm
  pickers): `{count: i32, unit[i]: {name: string}}` — the enabled
  evaluation-unit list.
- `ParamsHidden` (bool) — `GH_ReducibleComponent` collapsed-params flag.
- Component items — `ExportFilePath`/`ExportPath`/`ImportPath`/
  `TablePath`/`ReportFilePath` (strings), `GradientIndex`/
  `GuidGeneratorSeed`/`Legend_Position`/`Legend_Justification`
  (integers), `Legend_HasHeader`/`UseFuzzySearch` (booleans).
- Standard items written by the base chain (`Hidden`, `Mutable`,
  `Locked`, `PrincipalIndex`, `DataComparison`, …) are **excluded** —
  owned by the core pipeline (`componentState.hidden` etc.).

```json
{
  "componentState": {
    "extensions": {
      "karamba.state": {
        "items": {
          "ExecuteParallel": true,
          "GuidGeneratorSeed": 313614065
        },
        "chunks": [
          {
            "name": "EvalUnits",
            "items": { "count": 4 },
            "chunks": [
              { "name": "unit", "index": 0, "items": { "name": "LineToBeam" }, "chunks": [] },
              { "name": "unit", "index": 1, "items": { "name": "LineToTruss" }, "chunks": [] }
            ]
          }
        ]
      }
    }
  }
}
```

- `items` maps non-standard top-level item names to typed scalars:
  string → `gh_string`, boolean → `gh_bool`, integer → `gh_int32`,
  `{"i64": n}` object → `gh_int64`, number → `gh_double`; an array marks
  an indexed item series.
- `chunks` carries non-standard child chunks recursively —
  `{name, index?, items, chunks}` — preserving the archive's chunk
  ordering and indexes.

Deserialization semantics:

- Replay the delta through the component's native `Read()` on top of the
  object's own live archive: a compliant deserializer MUST seed the
  replay chunk from the target object's `Write()` output — a complete,
  identity-faithful archive including the real `ParameterData` — remove
  the child chunks and items the payload re-supplies (`RemoveChunk`/
  `RemoveItem`; GH_IO `Set*` throws on duplicate names), then overlay the
  listed items and chunks. A sparse payload can then only override what
  it lists; everything else keeps the live values. This is a stronger
  guarantee than a bare sparse chunk, where `GH_Component.Read` resolves
  missing `ParameterData` through `FindChunk` (auto-created empty on
  `GH_LooseChunk`) and `Params.Read` applies zero/default param counts —
  unregistering or re-stamping the live parameter list. Item/chunk names
  colliding with the standard archive surface are skipped with a
  diagnostic so a crafted payload cannot re-stamp standard fields.
  Karamba `Read()` implementations do not require a license or a solve —
  the replay restores menu/widget selections only.
- `ParameterData` is standard surface and MUST NOT appear in the delta
  (param counts, identity, settings and source wiring are owned by
  `inputSettings`/`outputSettings`/`connections` and the variable-param
  reconcile); it flows through the seeded live archive, never the
  payload.

### 5.24 `ironbug.state`

Component family: Ironbug components (`Ironbug.Grasshopper.gha` — the
Ladybug Tools family OpenStudio/EnergyPlus HVAC plugin) whose native
`Write()` persists custom archive items. Verified against the installed
1.22.0.0 build (assembly `Ironbug.Grasshopper`, ~266 document objects —
the `Write` surface lives on shared base classes):

- `InstanceVersion` (string) + `IconDisplayMode` (int32) — every
  `Ironbug_Component` descendant; version stamp and the *global* icon
  display preference.
- `_dupNum` (bool) — every `Ironbug_HVACComponent` descendant; the
  "Duplicate Number Input" menu flag whose `Read()` calls `AddDupParam()`
  to register the `DuplicateNumber_` integer input.
- `DataFieldSetType` (string) — `Ironbug_ObjParams`; the
  `IB_*_FieldSet` type name that rebuilds the component's `FieldSet`
  (basic/master field lists) on `Read()`.
- `_outputFrequency` (int32) — `Ironbug_OutputParams`;
  `IB_OutputVariable.TimeSteps` (Hourly/Daily/Monthly/RunPeriod).
- `OverrideMode` (bool) + `_writeMode` (int32) — `Ironbug_SaveOSModel`
  (and its obsolete variants).
- `IsAirTerminalPriorToZoneEquipments` + `_allowMultiAirloops` (bools) —
  `Ironbug_ThermalZone` zone-wiring options.
- `mapBranchToLoop` (bool) — `Ironbug_PlantBranches`.
- `_airloop` (bool) — `Ironbug_ZoneHVACTerminalUnitVariableRefrigerantFlow`
  (+`_Adv`).

```json
{
  "componentState": {
    "extensions": {
      "ironbug.state": {
        "items": {
          "InstanceVersion": "1.22.0.0",
          "IconDisplayMode": 1,
          "DataFieldSetType": "Ironbug.HVAC.LoopObjs.IB_FanConstantVolume_FieldSet"
        }
      }
    }
  }
}
```

Item encoding and restore semantics are identical to `karamba.state`
(§5.23): the archive delta is replayed through the native `Read()` on
top of the object's own `Write()` output, with payload-supplied
chunks/items removed then overlaid; standard surface names are never
emitted and never replayed — `ParameterData` included (it is standard
surface, flowing through the seeded live archive so sparse payloads
cannot unregister or re-stamp parameters).

**Variable-input caveat (normative):** `Ironbug_ObjParams` and
`Ironbug_OutputParams` implement `IGH_VariableParameterComponent` but
`CanInsertParameter` always returns false (`ObjParams.CreateParameter`
throws `NotImplementedException`; `OutputParams.CreateParameter` returns
null). Their inputs are NOT growable by the generic variable-parameter
reconcile — a compliant deserializer MUST instead, after the archive
delta re-establishes `FieldSet`, recreate each declared `inputSettings`
entry through the components' own APIs:

- `Ironbug_ObjParams`: find the `IB_Field` in `FieldSet` whose `FullName`
  matches the declared parameter name and invoke the component's
  `AddFieldToParam(field)` — it registers the correctly typed param
  (`Param_Integer`/`Param_String`/`Param_Number`/`Param_Boolean`/
  `Param_GenericObject` by `field.DataType`) at the sorted position.
- `Ironbug_OutputParams`: invoke `AddVariableToParam(name)` per declared
  input — registers a `Param_GenericObject` named after the EnergyPlus
  output variable.

`Ironbug_PlantBranches`/`Ironbug_AirLoopBranches` are ordinary
variable-parameter components (functional input-side `CreateParameter`)
and reconcile through the generic path; `mapBranchToLoop`/`_dupNum` flags
ride the archive delta.

## 6. Publishing public extensions

To enable interoperability between tools, extensions SHOULD:

- Use a stable `<plugin>.<topic>` namespace (do not rename keys lightly); the `gh.` prefix is reserved for objects that ship with Grasshopper/Rhino.
- Publish:
  - The JSON shape for your extension values.
  - Supported versions and migration notes.
  - Any assumptions (e.g., requires a specific plugin installed).

Extension values SHOULD be **forward-compatible** (add new optional fields instead of changing meaning).

## 7. Official extension schemas (automated validation)

The GhJSON specification MAY publish official JSON Schemas for well-known extension keys.

In `schema/v1.0/`, the extension registry schema lives at:

- `extensions/extensions.schema.json`

This registry schema:

- Defines schemas for known keys (e.g., `gh.panel`).
- Allows unknown keys, but requires their values to be objects.

The main GhJSON schema references this registry at `metadata.extensions` and `components[].componentState.extensions`, so validators that validate a document against `ghjson.schema.json` automatically apply the official extension schemas.

## 8. Runtime registration

The GhJSON specification does not mandate a specific runtime registration mechanism.

At runtime, implementations that support a given extension key typically provide an object handler responsible for reading and writing:

- `metadata.extensions["your.namespace"]`
- `componentState.extensions["your.namespace"]`

The base schema guarantees that the extension container exists only in supported locations.
