# TextureBudget Studio — browser-verified

[Download verified ZIP](TextureBudgetStudio-v0.1.0-dev.zip) · [SHA-256](TextureBudgetStudio-v0.1.0-dev.zip.sha256)

[日本語](README.md) · [MIT](LICENSE)

**Plan simultaneous texture residency before choosing declared texture settings.** A local synthetic-asset planning studio for small games and creative projects. It combines per-mip integer logical payload accounting, deduplicated scene unions, explicit per-profile format/option constraints, finite optimum, baseline and reviews.

**Verified deliverable.** [Official real Chromium acceptance passed](https://github.com/Masanori-Spec/texture-budget-studio/actions/runs/52309110301) ([job](https://github.com/Masanori-Spec/texture-budget-studio/actions/runs/52309110301/job/161774911018), commit 14a23d3ce640826046c0282683b89c8b0fe1545f). Chromium 151.0.7922.34 passed ten checkpoints, 64 viewport/language/route checks and 16 accessible-name views, actual IndexedDB restoration/conflict, actual downloaded proof and independently verified 59,049 combinations; zero external attempts/sends/page errors. Separately actual Godot 18 synthetic Image observations (104 mip levels, 72,322 bytes and offsets) matched. **No measured GPU allocation, actual device capability or visual quality claim.** Manual screenshot inspection, physical devices, other browsers and manual screen readers remain unverified.

The distribution remains the exact successful archive (filename and embedded version remain v0.1.0-dev), unchanged: 94,575 bytes, SHA-256 aa0f299b4a60296bd780db097fa66d11ec3320d2fa281896422183cceb925517, 45 manifest entries. Embedded preview-era documentation/evidence is preserved as historical; actual CI pass is documented here and in the linked run. No archive rename, rebuild or distinct version is claimed. Included data is synthetic and non-personal/nonconfidential.

## Run locally

Python 3.10+ and a browser. Node 20+ for tests. No internet, account, API or extra runtime dependency.

    python3 tools/serve.py

Open http://127.0.0.1:8771/. Local HTTP only, file:// unsupported. Japanese default, English switch. Storage belongs to browser profile and origin.

## Complete synthetic harbor/map scenario

1. Overview → confirm replacing existing work → load infeasible demo. Five textures, two scenes, one explicit overlapping scene combination, two synthetic profile declarations. Shared HUD is one asset identity, counted once in the combined set. Current overlap payload 14,680,824B.
2. Pin baseline. Texture option catalog: mask → compact, 513×257 odd dimensions, BC4 blocks rounded up at each floor-halved mip. Edit source/option dimensions, format, levels and declared quality cost. Incompatible declared channel intent is refused; BC1 cannot stand for a texture requiring general alpha.
3. Scene and overlap editor shows explicit sets. Harbor and map together contain five distinct texture IDs, not six references. Device declarations are fictional, not known hardware support.
4. Desktop overlap cap 400,000B is below the simultaneous minimum 2,491,964B: infeasible. Change declared desktop override to 4,194,304B; retain portable overlap 3,145,728B. Both exact optimal plans have declared cost9 and three setting changes, overlap2,971,820B and every scenario within its limits. Desktop selects permitted BC1/BC3; portable selects permitted ETC2 RGB/RGBA. No guarantee of equal visual fidelity.
5. Lock character to current full-only option; desktop becomes infeasible again. Restore choices. An unsupported current setting is explicitly noted; no assumed engine fallback. Apply complete optimum with a reason and explicit confirmation. Only the configuration declaration is changed, not actual image/engine settings. Compare current bytes and declaration changes against the pinned baseline.
6. Review explicit residency/format scope, declared quality cost, and handoff limitations. All three current reviews and applied complete optimum bind the generic recipe.json and private full proof. Independent Python checks both applied source optimum and current result. Editing stales the receipt/reviews; exact old model restoration can rebind. A recipe is generic settings guidance, not an engine importer.
7. Settings provides bounded complete declaration editing to add/delete referenced objects atomically, duplicate-key refusal and retained draft, backup/previous snapshot, audit and recovery. Existing texture/option, scene/overlap, profile/allowed setting records have structured editors.

## Engineering

- Texture ID is a user-declared shared resource identity (not actual file hash). Each singleton scene or explicit simultaneous set of two or three scenes contains the union of resource IDs. Separate copies must be separately declared. No implicit timeline, transitions, or unload schedule.
- Each mip halves dimensions by floor, clamped to one. Count complete compressed blocks with ceiling division on both axes, multiply by bytes/block. Even a 1×1 compressed tail occupies one block. Uncompressed formats use 1×1 footprints: R8/RG8/RGB8/RGBA8; BC1/3/4/5/7; ETC2 RGB/RGBA; ASTC 4×4/6×6/8×8. RGB8 means tightly packed logical three-byte texels, not driver memory.
- Intersect explicitly permitted options with declared supported formats. An empty legal set is infeasible. Selecting the fewest-byte setting of each texture simultaneously minimizes every scenario's residency sum (non-negative coefficients); budget violation at that lower bound is impossible under given choices. For at most 65,536 combinations per profile, stable exhaustive branch-and-bound uses remaining minimum byte/cost bounds. Optimize total declared penalty then count of changed options then lexicographic option ID vector in sorted asset order. Larger products are HOLD, not proved optimal.
- Python independently constructs mip layouts and union of sets, enumerates the entire finite Cartesian product without JS pruning, checks exact current and optimum settings/totals/contributors, lower-bound evidence, applied source proof and reconstructed target, review bindings and canonical recipe. JS recompilation also checks its internal pruning counters, full project and baseline diff. Hash consistency is not identity/signature or truth.
- Model retains full source applied receipt, explicit reason and result hash, one pinned baseline, 3 review hashes and revision audit. IndexedDB current+previous snapshots are saved atomically with prior-hash conflict guard. Stale tab cannot silently overwrite; unsaved backup and explicit reload, recovery and memory fallback. Browser data can disappear; keep backups. Audit does not store every historical complete world.

## Verified independent, native and Chromium evidence

- Twelve Node tests: NPOT block tails, channel intent, shared unions, exact infeasibility and optimum, unsupported current, search cap and tie-breaks, duplicate/reference refusal, apply/stale/rebind and coherent recipe rewrite refusal, eight bilingual virtual-DOM views, native recorded offsets rechecked by JS.
- Independent Python: 62 packets (40 infeasible/21 optimum/1 HOLD, 57 diagnostic/5 reviewed), 122 profiles, 186 scenarios; 60,475 brute-force current candidates and 364 applied-source candidates, exact lower bounds and recipes, coherent hash rewrite refused.
- Ten assets × three candidates = 59,049 declared combinations, three scenarios, optimum declared penalty46 and nine changes, overlap2,983,520B; two visited terminal leaves/4,601 pruned branches, independent full enumeration parity. Node measured13ms analysis/13ms packet, 31,009 bytes on this synthetic fixture, not a speed guarantee.
- Actual Godot 4.8 stable: 18 generated normal Images, R8/RG8/RGB8/RGBA8 including NPOT; actual S3TC compression to BC1/BC3 on power-of-two dimensions. All 104 mip levels, 72,322 bytes and actual Image offsets agree with JS and independent Python. This is not GPU allocation or visual fidelity, and BC4/5/7, ETC2 and ASTC were not natively generated. See docs/evidence/native-payload.json.
- Local HTTP16 exact files and strict CSP/referrer/DNS/content-type. Actual Chromium passed all ten blocks: strict CSP and bilingual switch/independent infeasible bound; actual mip inspection/tiny tail, invalid draft refusal and deduplicated overlap; profile-specific budget correction, lock infeasibility, explicit unsupported current; strict duplicate-key editor, explicit apply and baseline bytes; three reviews, actual proof and recipe download, independent source/target optimum and coherent tamper refusal; stale restoration; actual IndexedDB recovery/conflict; 64 responsive checks (320/390/768/1440 ×8×2, root overflow visible and width exact), 16 accessible-name views, meter labels and keyboard table; actual 59,049-combination browser proof independently checked (cost46, nine changes, overlap2,983,520B; browser measured10ms analysis/10ms packet, 31,009 bytes; fixture-specific, not a speed guarantee). Zero external attempts/sends/page errors.

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/blocked-packet.json examples/proposed-packet.json examples/reviewed-packet.json
    python3 tools/check_http.py

Optional native recheck with already installed official Godot:

    python3 tools/check_native.py --out /tmp/texture-native.json

Real browser with preinstalled official binary:

    TEXTUREBUDGET_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/texture-budget-acceptance

[Prepared official standard free CI](.github/workflows/browser-ci.yml) for public repositories only, Ubuntu24.04, contents:read, 20 minute timeout, no caches/artifact uploads/paid runners. Verify exact development archive and complete manifest, outer/embedded workflow before tests. Actual browser acceptance passed in the linked run.

## Deliberate limits

Declared logical static 2D texture payload only. No image parsing or modification, actual GPU/engine measurement, driver padding/tiling, streaming, multiple copies, render targets, actual format compatibility/fallback, compression visual quality, color management or physical production. Validate real device and asset behavior separately. 16 assets, 6 options per asset, 12 scenes, 16 explicit overlaps (2–3 scenes each), 4 profiles, max 8192 dimensions, 65,536 combinations/profile, audit2,000, backup4MiB and packet12MiB. No arbitrary game optimization/visual equivalence/speed guarantee or novelty/demand claim. Synthetic data only.

Primary materials and distinctions (ZIP: TextureBudgetStudio/docs/PRIMARY-SOURCES.md) · Architecture (ZIP: TextureBudgetStudio/docs/ARCHITECTURE.md) · Browser gate (ZIP: TextureBudgetStudio/docs/CI-BROWSER-GATE.md) · Example recipe (ZIP: TextureBudgetStudio/examples/recipe.json) · Godot evidence (ZIP: TextureBudgetStudio/docs/evidence/native-payload.json)
