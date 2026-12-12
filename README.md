# BAHR Adaptive Façade Generator
AE.4.7 — Naira Shahin, 202102036

## Setup in Rhino / Grasshopper
Set Rhino units to metres. Open Grasshopper and add three Python Script components. Paste one .py file per component. Name each port exactly as specified in the file comments. Use Item access for numbers, List access with Point3d / Vector3d / float type hints for lists. Use numeric sliders: floors 20, radius 12, gap 15, floor_h 3.5, segments 24, azimuth 90, altitude 30, min_depth 0.2, max_depth 1.2. Connect Normals 01→02; Centers and Normals 01→03; Scores 02→03; floor_h to both 01 and 03. Attach panels to Count, Mean, MeanDepth and MaxDepth. Group nodes green, yellow and burgundy; add scribbles describing each component. Preview Towers, Podium and Fins. Verify geometry, then bake outputs into Rhino and save .3dm; save Grasshopper definition as .gh. Capture a high-resolution canvas screenshot. These native files and live screenshots are not included; RhinoCommon cannot be executed here.

## Demo recording (actual Rhino required)
0:00–0:15 introduce the design problem; 0:15–0:35 show three components and connections; 0:35–0:55 change azimuth 90 to 270 and observe fins; 0:55–1:10 change maximum depth 1.2 to 1.8; 1:10–1:25 change floors 20 to 25 and check Count becomes 1200; 1:25–1:40 explain limitations. Record your screen and narrate. The included MP4 is a mathematical animation, not this recording.

## Website and publication
Open index.html locally. Upload repository files (including website assets) to a new public GitHub repository, after checking that you have permission to publish and removing personal information you do not wish to disclose. Enable GitHub Pages from the repository Settings > Pages, select main / root, and use the actual published URL. Add the native model files and screen recording after testing. No public GitHub or LinkedIn links have been created. See LinkedIn_Post.txt for draft. Use your actual LinkedIn profile and published post URLs in Moodle.

## References
RhinoCommon geometry API: https://developer.rhino3d.com/api/rhinocommon/
Ladybug Tools: https://www.ladybug.tools/
Al Bahr Towers (Arup): https://www.arup.com/
Solar incidence: vector dot product between unit outward normal and sun direction, clamped to zero. Fin depth is linear interpolation; not optimized or energy validated.

## Status
Python source supplied and syntax checked, not tested in Rhino. A0 landscape PDF, PPTX, schematic workflow PNG, sample PNGs, browser prototype and algorithm animation supplied. Do not present these as actual Rhino results. Native .gh/.3dm, verified canvas screenshot, live demo recording and public links remain outstanding. Subscription plans are hypothetical. No license has been granted by NGU.
