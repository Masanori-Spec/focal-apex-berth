# FocalApexBerth — remove SVG2 focal-circle radius without changing the exact pad field

[配布ZIPをダウンロード](./FocalApexBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free offline SVG compatibility helper for vector icons, UI paint swatches and elliptical focal highlights. SVG2 radial gradients can specify the nonzero start-circle radius `fr`; SVG1.1 radial gradients start at a focal point. Simply deleting fr changes the shape and placement of the color ramp. This tool transforms strictly nested radial start/end circles into a zero-radius focal point and repositions stops, preserving the complete mathematical pad-spread field. It also shares identical canonical resulting definitions.

## Usage

Python 3.10+ standard library for planning and model export. Optional real-render guard uses installed Inkscape, librsvg/Cairo, Pillow and NumPy. ReportLab is needed only to rebuild the overview. No network, account or paid service.

    python3 focal_apex.py plan examples/main.svg plan.json
    python3 focal_apex.py export examples/main.svg plan.json model-only.svg
    python3 native_guard.py examples/main.svg plan.json verified-output

Use fresh names and an existing parent directory. Model export is mathematically exact only in the supported scope; it is **not** visually approved until the real-render guard passes. Guard creates a review directory containing source, candidate-only.svg, NAIVE-fr-removed.svg, source/candidate/naive PNGs at 1x/2x in each engine and native-report.json. Only a passing guard writes delivered.svg. Exit 3 on plan serialization infeasibility; 2 on invalid source or stale plan; 4 on native HOLD. Guard's allowed raster error limit defaults to 2 code levels on alpha and black/white composites. To require exact alpha/composite bytes:

    python3 native_guard.py examples/main.svg plan.json strict-review --limit 0

Unpremultiplied RGBA is reported separately; at low alpha its raw RGB can differ more than the composited RGB. Limit 0 is alpha/composite equality, not a promise on hidden raw RGBA. Source remains unchanged.

## Supported input

Bounded UTF-8 simple SVG: explicit width/height 1–512 integer, matching viewBox 0 0 W H, leading defs of 1–32 radialGradient elements, 1–64 plain rect/circle/ellipse fills, unique IDs. Explicit radial cx,cy,r, gradientUnits=userSpaceOnUse or objectBoundingBox. fx/fy default center, fr defaults 0. Only pad spread and sRGB interpolation; optional invertible matrix gradientTransform. Start circle must lie strictly inside end circle: r>0, 0≤fr<r and (cx−fx)^2+(cy−fy)^2 < (r−fr)^2. Stops 2–16 (17 if fr=0), nondecreasing with endpoints exactly 0,1, explicit #RRGGBB and optional stop-opacity. Hard stops supported mathematically and guarded natively. Numeric bounded decimals ≤12 fractional digits and magnitude ≤8192; bbox coordinates and offsets may use percentages. No user-space percentages. Rect/circle/ellipse geometry, paint order, fill-opacity and optional matrix transform preserved; gradientUnits and all gradientTransform matrices preserved in exact canonical value.

No CSS, references/inheritance beyond shape local fill URLs, strokes, groups, script, external URLs, filters, masks, clipping, text, DTD, declarations, entities, comments or unknown metadata. This is a strict simplified-vector compatibility exporter, not a general-purpose XML roundtrip. Only referenced definitions are processed; unused definitions are removed. Equal canonical resulting paint parameters/stops can share one ID (lexicographically first of aliases); references are updated. Geometrically equivalent definitions in different coordinate representations are not proven mergeable.

## Exact model

Let center F=(fx,fy), radius fr be the start circle, C=(cx,cy), radius r the end circle. The two-circle family at parameter t has center F+(C−F)t and radius fr+(r−fr)t. Put

    A = (r F − fr C)/(r−fr)       u = fr/r + (1−fr/r)t

Then A+(C−A)u is the same center and r u is the same radius. A is the apex; strict nesting guarantees it is strictly inside the outer circle. Replace fx/fy by A, omit fr, keep C/r and the entire affine transformation, and map every old stop t to u. Insert the first old color/opacity at u=0, making the plateau to u=fr/r. The first and final pad colors are unchanged inside the focal circle and outside the end circle. The same parameter is preserved under object bbox and other affine transforms. Exact Fractions used throughout; no approximate SVG output. If even a single referenced derived apex/stop cannot be represented as a finite decimal with ≤12 places in bounds, refuse with rational values. An example of fr/r=1/3 and an independent apex at y=94/3 is included.

The only stop simplification is removal of an interior strictly ordered stop whose exact RGB/opacity equals both adjacent stops, within a constant plateau; duplicate offset/hard-stop order is retained. Identical canonical (units, transform, outer circle, apex, stop values) definitions are merged. No arbitrary gradient-field fitting or visual optimization is performed.

## Verification results

Main six shapes: 7 original definitions (1 unused), 6 referenced definitions → 4 resulting definitions. Actual Inkscape 1.4 and librsvg 2.60.0, 1x and 2x: 686,880 pixel pairs, max alpha/composited RGB deviation 1 code; raw unpremultiplied RGBA max 7. Simply removing fr differs by up to 133 black-composite codes. A many-stop example (16→17 stops) and 12-gradient affine/opacity calibration also pass under explicit limit 2. Approved trio: 1,303,840 native pixel pairs. Max calibration white-composite deviation 2. Strict limit 0 on main intentionally HOLDs.

Important counterexample: a 112×112 hard-stop gradient has identical mathematical parameter and colors under conversion, but real Inkscape and librsvg at 1x choose opposite colors at four boundary pixels (source [46,53,119,255] vs candidate [218,248,189,255] at x=56,y=32). Max difference 195 code levels. At 2x both are identical. The guard refuses to emit delivered.svg for this example. It would be unsafe to assume mathematical field equivalence guarantees byte equality across all raster resolutions. The diagnostic candidate is included explicitly as HOLD only.

Independent oracle: 240 random and 5 fixtures, 91 exact/154 finite-decimal infeasible. 7,686 exact rational circle/color/affine checks; 3,210 arbitrary-point independent two-circle quadratic vs ray-exit probes; 3,201 Decimal color checks, including separate hard-stop exact probes. Five invalid inputs rejected. Actual code/receipt JSON and OVERVIEW.pdf are included.

    bash tests/verify_release.sh /new/absolute/proof-directory

## Primary sources and difference

- [W3C SVG2 Paint Servers](https://www.w3.org/TR/SVG2/pservers.html): radial gradient cx/cy/r/fx/fy/fr and spread behavior.
- [W3C SVG 1.1 Paint Servers](https://www.w3.org/TR/SVG11/pservers.html): point focus of radial gradients.
- [Inkscape official gradients guide](https://gitlab.com/inkscape/inkscape-docs/manuals/blob/master/Inkscape-Beginners-Guide/source/creating-gradients.rst), and real Inkscape 1.4 CLI export.
- [librsvg public supported features / rendering documentation](https://github.com/GNOME/librsvg/blob/main/doc/overview.md) and [render_document API](https://gnome.pages.gitlab.gnome.org/librsvg/Rsvg-2.0/method.Handle.render_document.html).

Distinct from GradientFrameBerth's linear bbox-to-user-space coordinate conversion: this reparameterizes two radial circles with nonzero inner radius into a single-point apex at unchanged coordinate units. We do not claim that all legacy viewers lack fr, that the derivative renders identically in arbitrary viewers/zooms, or that old versions were tested. Only tested versions/headless raster sizes above, no GUI/other renderers/real design inputs. All examples original synthetic vector geometry. MIT applies to project code/assets; Inkscape/librsvg/Cairo/Pillow/NumPy/ReportLab retain their own licenses.
