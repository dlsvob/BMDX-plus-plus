# BMDExpress-3: Java to C++ Porting Strategy

## Project Snapshot

| Metric | Value |
|--------|-------|
| Java files | 555 |
| Lines of code | ~109K |
| Build system | Maven / Java 21 |
| GUI | JavaFX + FXML + ControlsFX |
| Charts | JFreeChart (104 files, dual backend) |
| Comms | Guava EventBus (71+ event types) |
| Serialization | Jackson JSON + Java Serializable (.bm2) |
| Math | JAMA, Apache Commons Math3, ToxicR (JNI) |
| Architecture | MVP + services + event bus |
| Tests | None |

---

## C++ Technology Stack

| Java Dependency | C++ Replacement | Why |
|---|---|---|
| JavaFX + ControlsFX + FXML | **Qt 6** (Widgets + .ui files) | Cross-platform, mature, signals/slots built in |
| JFreeChart + jfreechart-fx + jfreesvg | **Qt Charts + Qt SVG** | One framework replaces 3 Java libraries |
| Guava EventBus (71+ event classes) | **Qt Signals/Slots** | Type-safe, built-in, eliminates all event classes |
| Jackson JSON | **nlohmann/json** | Header-only, intuitive, widely used |
| JAMA | **Eigen3** | Industry standard C++ linear algebra |
| Apache Commons Math3 | **Eigen3 + Boost.Math** | Distributions, special functions |
| Apache Commons CLI | **CLI11** | Header-only, modern |
| SLF4J + Logback | **spdlog** | Fast, similar API |
| Apache Commons IO | **std::filesystem** (C++17) | Standard library |
| Apache Commons Lang3 | **std::string + fmt** | Standard library + formatting |
| ToxicR (via JNI) | **Direct C++ linkage** | Already C++ — eliminates JNI entirely |
| Maven | **CMake** | De facto C++ standard |
| (no package manager) | **vcpkg** | Simplest C++ package manager |

---

## Key Java-to-C++ Conceptual Shifts

### 1. No garbage collector — ownership must be explicit
```
Java:  StatResult r = new HillResult();  // GC handles cleanup
C++:   auto r = std::make_unique<HillResult>();  // unique_ptr handles cleanup
```
Rule: `unique_ptr` by default, `shared_ptr` only when genuinely shared. Never raw `new`/`delete`.

### 2. Header/source split
Every class has a `.h` (declarations) and `.cpp` (definitions). The header is what other files `#include`.

### 3. Collections mapping
| Java | C++ |
|---|---|
| `ArrayList<T>` | `std::vector<T>` |
| `HashMap<K,V>` | `std::unordered_map<K,V>` |
| `HashSet<T>` | `std::unordered_set<T>` |

### 4. Interfaces → abstract classes with pure virtual methods
```cpp
class IStatModelProcessable {
public:
    virtual ~IStatModelProcessable() = default;
    virtual double getResponseAt(double d) const = 0;  // = 0 means abstract
};
```

### 5. Enums → `enum class`
### 6. Generics → templates (similar syntax for container usage)
### 7. No reflection — annotation-based patterns must be redesigned manually

---

## What NOT to Port (Redesign Instead)

1. **EventBus system** (71+ event classes) — replace with Qt signals/slots (each event becomes a one-line signal declaration)
2. **Jackson annotations** (`@JsonTypeInfo`, `@JsonSubTypes`) — replace with explicit `to_json`/`from_json` functions and factory methods for polymorphic types
3. **Java Serializable** (`.bm2` format) — JSON only; write a one-time Java converter if old file support needed
4. **Dual chart backend** (JavaFX-native + JFreeChart, 104 files) — single Qt Charts backend halves the charting code
5. **Reflection-based filter framework** (`@Filterable` annotation) — use explicit registration pattern
6. **Legacy code** (`org.ciit`, `org.hamner`, 17 files) — old format readers; don't port
7. **Singleton services** — use dependency injection (construct in `main()`, pass to presenters)
8. **Empty catch blocks** — replace with `std::optional` or explicit NaN checks

---

## Phased Porting Strategy

### Phase 0: Environment Setup & C++ Learning (2-4 weeks)
- Install IDE (CLion or VS Code + C++ extension), CMake, vcpkg
- Practice: class with header/source split, inheritance, smart pointers, STL containers
- Practice: nlohmann/json serialization, basic Qt window with signals/slots, Eigen3 matrix ops
- Set up project structure and test framework (Catch2 or Google Test) from day one
- **Deliverable:** Can build and run a "hello world" Qt app with JSON and Eigen3

### Phase 1: Core Data Models (4-6 weeks)
Port the 82 model classes with no UI dependencies, in dependency order:
1. Enums → `enum class`
2. Simple models: `Treatment`, `Probe`, `ProbeResponse`, `DoseGroup`, `ChipInfo`
3. Gene models: `ReferenceGene`, `EntrezGene`, `ReferenceGeneAnnotation`
4. Base classes: `BMDExpressAnalysisRow`, `BMDExpressAnalysisDataSet`
5. Stat results: `StatResult` → `HillResult`, `PolyResult`, `PowerResult`, `ExponentialResult`, etc.
6. Result containers: `ProbeStatResult`, `BMDResult`, prefilter results, category results
7. Top-level: `DoseResponseExperiment`, `BMDProject`
8. JSON `to_json`/`from_json` for every class, with round-trip tests
- **Deliverable:** Can serialize/deserialize a BMDProject to/from JSON

### Phase 2: Statistical & Algorithmic Core (6-8 weeks)
1. Stats utilities: Fisher's exact, FDR, chi-square, ANOVA (use Eigen3/Boost.Math)
2. ToxicR direct integration (no JNI — link the C++ library directly)
3. BMD analysis tools: `BMDSTool`, `BMDSMATool`, model fitting threads
4. Prefilter analysis: ANOVA, Williams trend, Oriogen, CurveFit
5. Category analysis: GO, pathway, gene-level, defined category tools
6. Annotation tools: file/array annotation, chip info reader
- **Deliverable:** Can run full analysis pipeline programmatically (no GUI)

### Phase 3: Services & CLI (3-4 weeks)
1. Port 9 service interfaces and implementations
2. Port CLI config classes and runners (replace Commons CLI with CLI11)
3. Port file I/O utilities (use `std::filesystem`)
- **Deliverable:** Working command-line application matching Java CLI mode

### Phase 4: Filter Framework (2 weeks)
- Redesign `@Filterable` annotation system as explicit field registration
- Port `DataFilter`, `DataFilterPack`, `NumberFilter`, `StringFilter`
- **Deliverable:** Programmatic filtering of analysis results

### Phase 5: Qt GUI (8-12 weeks)
1. Main window + menu bar + project tree + data table
2. Analysis dialogs (ANOVA, Williams, BMD, Category)
3. Charts using Qt Charts (scatter, histogram, bar, line, heatmap, PCA, etc.)
4. Custom widgets for violin plots and Venn diagrams (no Qt Charts equivalent)
5. SVG/PDF export via `QSvgGenerator`
6. Replace EventBus with signals/slots throughout
- **Deliverable:** Full GUI application

### Phase 6: Integration & Validation (4-6 weeks)
1. Numerical validation: same inputs → same outputs as Java version
2. Performance benchmarking (expect significant speedup, especially ToxicR calls)
3. Cross-platform packaging (CMake + CPack or Qt Installer Framework)
- **Deliverable:** Production-ready application

---

## Project Structure

```
BMDX++/
├── CMakeLists.txt
├── vcpkg.json
├── src/
│   ├── core/                  # Phase 1: data models (no Qt dependency)
│   │   ├── model/
│   │   │   ├── stat/          # StatResult, HillResult, etc.
│   │   │   ├── prefilter/     # PrefilterResult, ANOVA, Williams
│   │   │   ├── category/      # CategoryAnalysisResult, GO, Pathway
│   │   │   ├── probe/         # Probe, ProbeResponse, Treatment
│   │   │   └── refgene/       # ReferenceGene, EntrezGene
│   │   ├── serialization/     # JSON to_json/from_json
│   │   └── enums.h
│   ├── analysis/              # Phase 2: algorithms (no Qt dependency)
│   │   ├── bmds/              # BMDSTool, fit threads
│   │   ├── toxicr/            # Direct ToxicR C++ integration
│   │   ├── prefilter/         # ANOVA, Williams, Oriogen
│   │   ├── category/          # Category analysis tools
│   │   └── stat/              # Statistical utilities
│   ├── service/               # Phase 3: service layer
│   ├── cli/                   # Phase 3: CLI interface
│   ├── filter/                # Phase 4: data filtering
│   └── gui/                   # Phase 5: Qt GUI
│       ├── presenters/
│       ├── views/
│       ├── charts/
│       └── resources/
├── tests/                     # Unit tests from day one
└── cmake/
```

Key architectural improvement: `core` and `analysis` have **no Qt dependency**, so the CLI executable links only non-GUI libraries. The GUI is a separate target.

---

## Milestones (Testable Checkpoints)

| # | Week | Checkpoint |
|---|------|-----------|
| M1 | 6-10 | JSON round-trip of BMDProject works |
| M2 | 12-18 | Can run a Hill model fit on a single probe from C++ |
| M3 | 15-22 | Full CLI pipeline: load → ANOVA → BMD → category → export |
| M4 | 25-36 | GUI opens, loads data, runs analyses, shows charts |
| M5 | 29-42 | Numerical parity with Java version confirmed |

**Total estimated timeline: 7-10 months** (full-time, learning C++ along the way). 5-7 months for an experienced C++ developer.

---

## Key Advantages of the Port

1. **ToxicR direct linkage** — eliminates JNI overhead, JSON string parsing of results, and the `fixNonNumerics` hack
2. **Qt replaces 7 Java dependencies** — one framework for widgets, charts, SVG, icons, events
3. **71 event classes → signal declarations** — dramatic simplification
4. **Dual chart backend eliminated** — single Qt Charts backend
5. **Native performance** — no JVM overhead, better memory layout for large matrices
6. **Tests from day one** — the Java project has zero tests; the C++ port fixes this

---

## Risk Areas

1. **ToxicR API surface** — verify it has a usable C++ API (not just C). May need a wrapper.
2. **Violin plots / Venn diagrams** — need custom Qt widget implementations (~500 lines each)
3. **Sciome Commons Math** — proprietary library; must examine what's actually used and reimplement
4. **File format compatibility** — decide early if `.bm2` support is needed (recommend JSON-only + one-time converter)
5. **Learning curve** — C++ has a steeper learning curve than Java; Phase 0 is critical
