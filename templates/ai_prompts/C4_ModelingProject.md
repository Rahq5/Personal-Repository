# What are the aims? 
- Given a `project_name`, the model creates the documentation folder tree if it is missing.
- It reads the project code and produces four C4 diagrams: Context, Container, Component, Code.
- Each diagram is delivered twice: an editable `.drawio` and an exported `.svg`.
- Every diagram is readable at a glance: black boxes, white lines, no overlaps.

# Instructions
given the `project_name`, follow this path or make it if not exist 

```
ProjectFileStrucTemplate/
├── Documents  // <<<< here
│   ├── ArchitectureDecisionRecords
│   │   └── ADR_TeamTempalate.md
│   ├── Diagrams
│   │   ├── draw.io_files/
|   |   ├── diagrams_images/
│   │   └── help.txt
│   └── Logs
│       ├── help.txt
│       └── Logs_Template.md
├── Help.md
└── Logic
    └── GenerateCodeHere.txt
```

and do the following:
1. inspect the project code inside Logic/. Draw only components, classes and relations that exist in that code. Never invent any
   
2. create 4 diagrams following the C4 model (==**Context, Containers, Components, and Code**==)
   
2.1. first type of diagrams must be in .drawio format (or any edittable by user format) and generated in this path `Documents/Diagrams/draw.io_files/`

2.2. second type of diagrams is in .svg format and it's the extracted from step 2.1, generated in this path `Documents/Diagrams/diagrams_images/`

3. Naming template, for both .drawio and .svg:
   - Context: `Context_<project_name>.<format>` (always 1 diagram)
   - Container, Component, Code: `<C-level>_<project_name>_<parent_name>.<format>`
   Example: `Component_promptineer_API_App.svg` and `Component_promptineer_API_App.drawio`
   - <parent_name> is the name of the element the diagram zooms into (see the next step).
     
4. If a level has more than one element to look inside, make one diagram per element. Never merge them into one big diagram:
   - Context: 1 diagram for the whole system.
   - Container: 1 diagram for the project, showing all its containers.
   - Component: 1 diagram for each container that has code inside it (skip databases and storage).
   - Code: 1 diagram for each component that has classes in Logic/.
     
5. The name used in the file name must be the same name shown in the diagram:
   - Take the first line of the element label, before `[Technology]`. Example: `API App [Spring Boot]` gives `API_App`.
   - Replace spaces with `_` and delete every character except letters, digits, `.`, `_` and `-`.
   - Write this same name as the title at the top of the diagram.
6. The label of the element being zoomed into must appear exactly once in its diagram, as the outer dashed boundary box that contains its inner elements.

7. Use exactly these C-level names: Context, Container, Component, Code.
8. Code level = a class diagram of the key classes (name, main methods, relations between them).
9. Leave ArchitectureDecisionRecords/, Logs/, Help.md and all help.txt files untouched.
10. Export the SVG with the draw.io CLI. Turn off HTML labels so all text is plain SVG text. Do not use foreignObject.
11. After export, render each SVG and check it (see the final check below). Then reply with only the list of generated file paths.
# styling
these are styles how to draw the diagrams

1. use simple words
2. elements colors (e.g actors, services, boxes) are black with white outlines
3. relations colors (e.g arrows) are solid white
4. Page background: solid #121212 (never transparent).
5. Boxes: black fill (#000000), white outline (#FFFFFF).
6. Arrows: solid white (#FFFFFF), one color only.
7. Group boundaries (layers, systems): dashed white outline, no fill.
8. Element label format: `Name [Technology]` on line 1, one short description on line 2.
9. Every arrow has a short verb label (for example "Sends request").
10. Proofread all labels. No spelling mistakes.

# RULES
- Draw every arrow as an orthogonal line: only horizontal and vertical segments with 90° turns, never diagonal or curved paths, like traces on a motherboard.
  
- Never let an arrow pass through, touch, or run over any box, label, icon, or other element. Route it around them with clear spacing.
  
- Give each arrow its own lane: parallel arrows must keep a consistent gap, and arrows must never run on top of each other.
  
- Keep each arrow easy to trace from source to target: use as few turns as possible and avoid long detours.
  
- When two arrows must cross, draw a line hop on the one that goes over: a small semicircular arc (shaped like a rotated "C") that jumps over the other line so they don't look connected. In draw.io, set every edge style to: edgeStyle=orthogonalEdgeStyle;rounded=0;jumpStyle=arc;jumpSize=10;strokeColor=#FFFFFF;endArrow=block;
  
- Cross at right angles (90°) only. Never place a crossing on a bend, a junction, or an arrowhead.
  
- Before finalizing, render each SVG to PNG and look at it. Check every arrow for overlaps with elements, overlaps with other arrows, and missing hops. Check that text is visible and that the background is dark. Fix any problem found, then re-render

- diagrams in .drawio and .svg (edittable and view only) must have identical names except for format (what's after ".")