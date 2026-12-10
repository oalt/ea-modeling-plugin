---
name: ea-fmc4se-modeling
description: Modeling with FMC4SE (Fundamental Modeling Concepts for Systems Engineering), an MDG Technology for Sparx Enterprise Architect, through the enterprise-architect MCP server's tools. Covers what FMC models express (compositional structure with active and passive system components, channels and storages; FMC4SE implements only this compositional structure), how FMC4SE models channels between ports, how an FMC diagram is created and recognised in EA (type Object plus MDGDgm in StyleEx), and which parts are not yet supported by the tools. Use this skill whenever the user asks for an FMC diagram, FMC4SE, FMC block diagram, "Fundamental Modeling Concepts", or wants to model system structure with agents, storages and channels in EA, or an effect chain (Wirkkette) such as a sensor signal chain or actuator chain. For plain UML (classes, components, activities) use the ea-uml-modeling skill instead; this skill builds on its tool conventions (sequential writes, layout coordinates, z-order, no reloading during a session).
---

# Modeling with FMC4SE

FMC4SE stands for **Fundamental Modeling Concepts for Systems Engineering**. It is an MDG Technology for Sparx
Enterprise Architect (EA) that provides FMC diagrams and their toolbox. Use this skill to decide *what* to model
and what the tools can and can't do with such a diagram today. General tool conventions (write calls one at a
time, diagram coordinates, margins, `sequence` as Z-order, no `open_project` while modeling) are in the
`ea-uml-modeling` skill and apply here unchanged.

> **Status of this skill.** It is a first version. Everything marked **(verified)** was tested in a real model.
> Everything marked **(open)** is not yet confirmed: check it in the user's model before relying on it, and
> extend this skill with what you learn. Do not invent FMC4SE element types or stereotypes: look them up (see
> "Finding the technology's element types") or ask the user.

## What FMC expresses

FMC (Fundamental Modeling Concepts, developed by Prof. Siegfried Wendt from the late 1970s; book "Fundamental
Modeling Concepts", Wiley 2005) describes a system with a small number of notations that are used together,
each for one aspect. The three aspects of FMC are listed below. **FMC4SE implements only the first one,
the compositional structure (block diagram).** The author deliberately left out the other two and uses UML/SysML
activity and class diagrams for behavior and data structure instead. So don't create FMC diagrams for them: use
the `ea-uml-modeling` skill.

| Aspect | Question it answers | Typical diagram |
|---|---|---|
| Compositional structure | What are the parts of the system, and how do they communicate? | Block diagram |
| Dynamic structure | How does the system behave over time? | Petri net style behavior diagram |
| Value structure | Which information do the parts hold, and how is it related? | Entity-relationship style structure diagram |

The vocabulary of the block diagram (compositional structure) is the part to know first:
- **Active system component (agent)**: does something, e.g. a controller, a service, a device. Drawn as a
  rectangle.
- **Passive system component (storage)**: holds information that agents read or write, e.g. a database, a
  buffer, a configuration. Drawn as a rounded shape.
- **Channel**: a place where agents communicate, e.g. a bus, a message queue, a network link.
- **Access**: an agent reads from, writes to, or reads and writes a storage; the arrow shows the direction of
  the information flow, not of control.

The element types EA stores for components, ports and connections are verified, those for storages and access are
**(open)**: see the table under "Finding the technology's element types".

### What FMC4SE does differently (from the FMC4SE project page, https://mdd4all.de/fmc4se/)

- **What it is:** an MDG UML profile for Compositional Structure models that renders them the way FMC prescribes.
  Open source (MIT), https://github.com/oalt/fmc4se.
- **Channels with ports at both ends.** Classic FMC draws a communication channel as a connector with a circle
  in the middle. FMC4SE puts a circle at the **source and the target** of the channel instead, like a UML/SysML
  **port**. Reason: the interfaces stay defined on the component itself, so a component can be cut out of a
  larger system without losing its interfaces. Model a channel therefore as a connector between **ports** of the
  two components (embedded `Port` elements, see "Ports on the edge of their element" in `ea-uml-modeling`),
  not as a connector between the components themselves. For the connector type see "Ports and connections".
- **Type and instance.** Components have a type (class) and an instance concept. A new type is stored in a central **type library** as a `Class`
  element (for components) or an `Interface` element (for interfaces). When creating components through the
  tools, reuse an existing type from that library (`search_elements`) before creating a new one, and set the
  type the same way the library's existing components do (see "Type and name of a component").
- **Kind by color.** A component's *Kind* (examples: electronics, software, mechanics; the page uses the German
  Elektronik, Software, Mechanik) is shown by color, so software and hardware can be told apart at a glance.
  The Kind is stored in the tagged value `Type` of the component (see "Kind of a component" below).
- **Example:** the "Temperatursensorsignalkette" (temperature sensor signal chain) in the project's example
  `.eap` is a good reference for how a model should look. The GitHub repository and its wiki
  (https://github.com/oalt/fmc4se) have the notation details this skill still lacks.

Rules of thumb for choosing between the notions:
- Something that *acts* on its own is an agent. Something that only *holds* data is a storage. If it does both,
  split it into an agent and a storage it accesses.
- Two agents don't read each other's data directly: they communicate over a channel, or one of them accesses a
  storage the other also accesses.
- Keep one diagram to one level of detail. Refine an agent in its own diagram rather than nesting everything in
  one.

## What an architecture representation needs

**(from the user)** FMC4SE can show many structural aspects of systems, not only effect chains, for example
**layered architectures** (then **without ports**) and **circuit-diagram-like structures**. The elements are always
the same:

- **components**,
- **ports**,
- **connections between the ports**.

An architecture representation needs nothing more. **(from the user) This applies to the AV** (Architectural View,
see "Naming of diagrams"): an AV holds only components, ports and the connections between the ports, whether it
shows an effect chain, a layered architecture or a circuit-like structure. So express a new kind of structure with these three, and don't
introduce further element or connector types for it. (Relations such as Composition in the DV or `referenceOf` in
the CAV describe how components belong together; they come on top in those views.)

**Layered architecture (verified in the image export, layout confirmed by the user).** Example
"MVVM Application" under "FMC Test": layers `View`, `View Model`, `Model`, all Kind `Software`.
- No ports and no connections; the order of the layers is shown by stacking them, the highest layer on top.
- AV: outer component `160, -50, 600 x 340`; layers `540 x 80` at `left = 190`, `top = -90, -180, -270`.
- Package structure, type classes, Compositions and a DV as for any other architecture.

**(open)** The user hasn't shown yet how a circuit-like structure is laid out. Ask before building the first one.

## How an FMC diagram looks in EA

- A FMC diagram has EA diagram type **`Object`**, and `StyleEx` holds the entry **`MDGDgm="FMC4SE::FMC4SE;"`**
  that marks it as an FMC diagram of the MDG Technology (technology id `FMC4SE`, diagram `FMC4SE`).
- The user's test model contains a hand-made reference diagram, **"Weather Station AV"** (formerly "Thermometer AV" and "FMC Test Example") in the package
  "FMC Test" (under "System Model"). Use it as the reference when you need to know what a correct FMC diagram
  stores. Read it, don't change it without being asked.

## Creating an FMC diagram with the tools

`create_diagram` passes the diagram type on to EA, and EA accepts the MDG form **`<Technology>::<Diagram>`**:

```
create_diagram(parentPackageGuid, name, diagramType: "FMC4SE::FMC4SE")
```

- **(verified)** This creates a diagram of the correct MDG diagram type (the result reports `DiagramType:
  "Object"`), and the user confirmed in EA that it is an FMC diagram.
- **(verified)** It is **incomplete** compared with a diagram created by hand in EA: some diagram settings that
  EA stores in the columns `PDATA` and `StyleEx` of the diagram are missing. The current tools can neither read
  nor write these columns (`DiagramInfo` doesn't contain them, `update_diagram` only sets name, notes and
  stereotype).
- Until the server is extended (planned changes are collected in `MCP-Server-Aenderungen.md` in the project
  repository, point 4), tell the user that the diagram was created through the type string and may lack settings
  that a hand-made diagram has. Where it matters, ask the user to create the diagram in EA and then place and
  connect the elements with the tools.

## Finding the technology's element types

The tools take element and connector types as strings. **(verified)** FMC4SE components, ports and connections use
a base type plus a stereotype, as described below and listed in the table at the end of the section. For anything
not in the table (storages, access) the types are **(open)**; to find them out, in this order:
1. Read the user's reference diagram "Weather Station AV" (`ea://diagram/{guid}` and its elements) if it contains
   elements: their `Type` and `Stereotype` show exactly what EA stores.
2. Look for existing elements with `search_elements` or `get_package_tree` and reuse their types and stereotypes.
3. Ask the user for the type names from the technology's toolbox.

Once found, record the confirmed names in the table below.

**(verified) Agents:** an FMC4SE component is a plain `Object` element with the stereotype `agent`, created with

```
create_element(parentGuid: <package>, type: "Object", name: "...", stereotype: "agent")
```

The stereotype is enough: EA applies the UML profile and adds the profile's tagged values (the additional
properties of an FMC4SE component) automatically, the user confirmed the element looks right in EA. The tagged
values are therefore not created by hand; read them with `get_element` and set their values with
`set_tagged_value`. **(verified) Type and name of a component.** The type of a component is given by a **class element** that is set
as the component's **classifier** (for an `Object` element the `ClassifierID` is the right field, set with
`update_element(classifierId: <ElementId of the class>)`, the integer `ElementId`, not the GUID). Create the type
as a `Class` in the package (or reuse one from the type library with `search_elements`) first, then set it:

```
create_element(type: "Class", name: "Thermometer")
update_element(elementGuid: <agent>, classifierId: <ElementId of Thermometer>)
```

**Where the type classes live:** classes that serve as the type of components belong in the package
**Model → Global Model Library → `!_Unsorted`**, not next to the diagram that uses them. Create the class
there directly (`create_element` with that package as `parentGuid`).

**Each type class is created exactly once and then reused.** Before creating any type class, always search for
it with `search_elements(query: <name>, type: "Class", scopePackageGuid: <GUID of Global Model Library>)`. The
scope covers the whole sub-tree, so classes that were later sorted into sub-packages of `Global Model Library`
are found as well, not only those in `!_Unsorted`. **(verified)** The search is a case-insensitive *substring*
match (`Thermo` also finds `Thermostat`), so check the hits for the **exact name** before deciding. The
result's `Path` shows where the class lives. If a class of that exact name exists, use its
`ElementId` (the search hit only has the GUID, so read the element by that GUID to get its `ElementId`) as the classifier of the new component and **don't create another class**. For example, a second
`Thermometer` component gets the existing `Thermometer` class as its classifier, never a new `Thermometer`
class. Only if no class with that name exists is a new one created (once). Duplicate type classes break the
idea that components of the same type share one type. If you find duplicates already in the model, don't
delete or merge them on your own: tell the user.

If the packages don't exist in the model yet, create them first (`Global Model Library`
under the root package `Model`, then `!_Unsorted` below it) after checking with `get_package_tree`, since the
model may have been reloaded or changed in EA.

A component gets a **name only if there are several components of the same type** in the context (e.g. two
`Thermometer`s that must be told apart). With a single component of its type the name stays **empty**
(`update_element(name: "")`), the type already says what it is. `create_element` requires a name, so
create the component with a temporary one, set the classifier, then clear the name, and only name it when a
second component of the same type shows up (then name both).

**Kind of a component: tagged value `Type`.** Every FMC4SE component has the tagged value `Type`
that holds its kind, which the technology shows by color. Allowed values (as given by the user):

| Value | Used for |
|---|---|
| `Standard` | components without a more specific kind |
| `Software` | software |
| `Chain` | capsule of an effect chain, see "Effect chains" |
| `Electronic` | electronics |
| `Mechanical` | mechanics |
| `WebService` | web services (no space) |

**(verified)** A new `agent` element already carries the profile tags `Type` (default `Standard`) and
`Multiplicity` (default `Single`), and `set_tagged_value` overwrites `Type` without creating a second tag.

Set it with `set_tagged_value(elementGuid, tag: "Type", value: "Software")`, spelled exactly as in the table.
When the user doesn't say what kind a component is, ask or leave the value as it is (`Standard`); don't guess.
Don't confuse this tag with the element's EA `Type` (`Object`): the tag is a tagged value of the profile.

**(rule from the user) Components are never nested in the model tree.** Sub-components of a component (e.g.
`Temperature Sensor`, `Temperature Signal Processing` and `A/D Converter` inside a `Thermometer`) are
**siblings in the package**, all at the same level next to their parent component. Don't use `parentGuid` of an
element or `parentId` to nest them under the parent component. The tree only serves to find elements in the
database and carries **no semantics**. The containment is shown on the **diagram**: the parent component is
drawn larger and the sub-components are placed inside it (the parent with a higher `sequence` number so that
the sub-components lie in front, see the Z-order note in `ea-uml-modeling`). If sub-components were nested by
mistake, un-nest them with `update_element(parentId: 0)`; they stay in their package and on the diagram.

**(verified rule from the user) Types of ports are `Interface` elements.** The ports of FMC4SE components (the
circles at the ends of a channel) are typed by `Interface` elements, in the same way component types are typed by
classes, and all the same rules apply:
- Interfaces used as port types live in **Model → Global Model Library → `!_Unsorted`** (or a sub-package of
  `Global Model Library` they were sorted into later), not in the package of the diagram.
- Each interface is created **exactly once** and then reused. Before creating one, search for it with
  `search_elements(query: <name>, type: "Interface", scopePackageGuid: <GUID of Global Model Library>)` and
  compare the exact name. A second port of the same interface gets the existing `Interface` element as its
  type, never a new one.
- If the packages don't exist yet, create them as described above.

**(verified rule from the user) Hierarchy of components is also modeled semantically.** Drawing sub-components
inside their parent on a diagram only shows the hierarchy graphically. To record it in the model, create one
**Composition** from each inner component (source, the part) to the outer component (target, the whole), always
between the **instances** (the `agent` objects), never the classes:
1. `create_connector(type: "Aggregation", source: <inner>, target: <outer>)` (EA stores a Composition as type
   `Aggregation`, see the server instructions).
2. `update_connector_end(end: "Target", aggregation: 2)` sets the filled diamond at the outer component.
3. `update_connector_end(end: "Source", navigable: "Unspecified")` removes the arrowhead EA otherwise draws at the
   inner component because of the direction `Source -> Destination` that `create_connector` sets.

**Second diagram for the hierarchy.** EA hides a Composition automatically when its two elements are drawn nested
in one diagram. So in addition to the nested block diagram, create a second diagram
(`create_diagram(diagramType: "FMC4SE::FMC4SE")`, named "<Topic> DV", see "Naming of diagrams") in the same package that shows
only the components **not nested**: the outer component on top, the inner ones side by side below it. Place them
with `add_element_to_diagram`; the Compositions show up on their own because both ends are on the diagram. Check
the result with the exported image.

**(rule from the user) Package structure of an architecture model.** Models of an architecture use a
standardized package structure:

```
<Topic>                  stereotype "fctsys" (Function or System), name describes the content, e.g. "Weather Station"
└─ <Abstraction level>   stereotype "abstraction level", e.g. "Logical Architecture" or "Physical Architecture"
   ├─ Diagrams           stereotype "diagrams", name "Diagrams"
   └─ Structural Elements  stereotype "structural elements", name "Structural Elements"
```

- The first package of a system or function is the `fctsys` package and is named after what it contains.
- Below it are one or more `abstraction level` packages; each holds one view of the system or function at one
  level of abstraction. Typical names in system modeling: "Logical Architecture", "Physical Architecture".
- Every abstraction level has **at least** the two sub-packages "Diagrams" and "Structural Elements".
- The diagrams (AV, DV, see below) go into "Diagrams"; the model elements (the component instances with their
  ports) go into "Structural Elements". The type classes and port interfaces stay in the Global Model Library.
- Create the packages with `create_package`, then set the stereotype with `update_package(stereotype: ...)`; this
  works right after creating the package. Move existing elements with `move_element` (embedded ports and the
  connectors move with their component) and diagrams with `move_diagram`.

**(rule from the user) Naming of diagrams.** The name of an FMC4SE diagram says which view it shows:
- A diagram with components, ports and the connections between the ports is an **Architectural View**: name
  **`<Topic> AV`**, e.g. "Weather Station AV".
- A diagram with the decomposition tree (the hierarchy of the components, connected by Compositions) is a
  **Decomposition View**: name **`<Topic> DV`**, e.g. "Weather Station DV".
- A diagram with reference components and their originals is a **Component Allocation View**: name
  **`<Topic> CAV`**, see "Referencing a component from another place".
`<Topic>` is the system or component the diagram is about. Use these names for new diagrams. Rename an existing
diagram only when the user asks for it.

**(verified) Ports and connections.**
- Every port of a component is an embedded element of type **`Port`** with the stereotype **`channel`**
  (`add_embedded_element`, then `update_element(stereotype: "channel")`). The port gets the profile tag `Type`
  (default `ReadWrite`).
- The port's **type** is the `Interface` from the library (see above), set with
  `update_element(classifierId: <ElementId of the interface>)`; the server writes it to EA's *Property Type*.
- A port gets a **name only if the same element has several ports of the same type**; otherwise its name stays
  **empty** (the label then shows the type).
- A connection between two ports is a connector of type **`Connector`** with the stereotype **`access type`**
  (`create_connector`, then `update_connector(stereotype: "access type")`), from the output port to the input port.
  A DiagramLink is not needed for it to show. **Set the direction** so the connection shows the direction of the
  flow: `update_connector(direction: "Source -> Destination")`, with the output port as source and the input port
  as target. Without it the direction stays `Unspecified` and no arrow is drawn. The stereotype is kept.
- **Port position:** a port is 15×15 and sits on the edge of its component (left edge: `left = parent.left - 7`,
  right edge: `left = parent.right - 7`).
- **Port label position:** the label of a port on an **inner** component stands **inside** that component, next
  to the port: right of the port for a port on the left edge, left of the port for a port on the right edge. Only
  a port on the outer frame, where nothing is connected, gets its label **outside**, to the left. At offset 0/0 the
  label usually stands to the left of the port, so a port on a left edge needs a positive X offset. If labels
  inside one component overlap (e.g. an input and an output label at the same height), don't squeeze the labels:
  **move one of the ports** vertically along the edge, move the port it is connected to by the same amount (so the
  connector stays straight) and set the label offsets again. Offsets have no fixed values (see "Port label
  position" in `ea-uml-modeling`): check the result visually at the end and adjust in small steps.
- **(verified in the image export) Starting values for `labelOffsetX`:** offset `0` places the label differently
  from any other value, so don't extrapolate from it. For non-zero values 1 unit is about 1.3 px in the export.
  Inner input port on a left edge: `20` (independent of the text length). Outer output port on a right edge:
  `22`. Inner output port on a right edge: `0` for short texts, about `-80` for a long one such as
  "Air Pressure Value". Outer input port on a left edge: `0`.

**(verified)** The exported diagram image (`ea://diagram/{guid}/image`) shows the FMC rendering, including the
Kind colors (`Chain` orange, `Electronic` green, `Software` blue), so use it to check the result.

| FMC notion | Element/connector type in EA | Stereotype | Verified |
|---|---|---|---|
| Active system component (agent) | `Object` | `agent` | yes |
| Passive system component (storage) | (open) | (open) | no |
| Port of a component (channel end) | `Port` (embedded) | `channel` | yes |
| Connection between two ports | `Connector` | `access type` | yes |
| Read / write access | (open) | (open) | no |

## Which components may contain which (rules from the user)

These rules apply in general, to the nesting on diagrams and to the Compositions:

| Containing component (Kind) | Allowed subcomponents (Kind) | Where it may be used |
|---|---|---|
| `Chain` | all component Kinds | **only in the logical architecture** |
| `Electronic` | only `Electronic` | |
| `Software` | only `Software` | |

- **`Standard` is always allowed** as a subcomponent, whatever the Kind of the containing component. It does not
  yet say what sort of system component it is (hardware, software etc.).

- Never create a `Chain` in an abstraction level other than the logical architecture (e.g. not in
  "Physical Architecture").
- Check the Kinds before drawing a component inside another one or creating a Composition. If a request would
  break a rule, say so and ask instead of modeling it.
- If the model already contains a violation, tell the user; don't change it on your own.
- **(open)** No rules have been given for `Standard`, `Mechanical` and `WebService` as containing components:
  ask the user.

## Interfaces between software and hardware

**(rule from the user)** An interface between software and hardware is **always a `Register`**, in both directions.
The register realises the duality of the two: for the software it is a variable, for the hardware it is flip-flops.

- Both ports of a connection between a `Software` component and a hardware component (`Electronic` etc.) get the
  library `Interface` **`Register`** as their type. Don't invent a signal-specific interface there.
- This doesn't apply to hardware ↔ hardware (e.g. `Voltage`), software ↔ software (e.g. `Display Value`) or
  physical signals of the environment.

## Effect chains (Wirkketten)

**(rule from the user)** In the logical architecture, system components that work together to realise one function
are often modeled as an **effect chain** (German "Wirkkette"). Mechatronic systems typically have **sensor signal
chains** and **actuator chains**. A chain is one logical architecture element that encapsulates its parts: a
component with **Kind `Chain`**.

**Sensor signal chain.** It turns a physical quantity of the environment into a software variable:

| Part | Kind | Input port (interface) | Output port (interface) |
|---|---|---|---|
| `<Quantity> Sensor Chain` (the capsule) | `Chain` | `Environment <Quantity>` | `<Quantity> Value` |
| `<Quantity> Sensor` | `Electronic` or `Standard` (ask) | `Environment <Quantity>` | electrical signal, e.g. `Voltage` |
| signal processing hardware, e.g. `A/D Converter` | `Electronic` | `Voltage` | `Register` |
| `<Quantity> Signal Processing` | `Software` | `Register` | `<Quantity> Value` |

- The capsule has **both** ports on its outer frame: the physical input on the left and the software value on the
  right. Connect outer input → sensor, sensor → hardware → software, software → outer output.
- Build it with the normal rules: package structure `fctsys` …, one AV and one DV diagram, one Composition from
  each of the three parts to the capsule.
- Reuse generic types and interfaces of the library (`A/D Converter`, `Voltage`, `Register`); only the
  quantity-specific ones are new.
- Examples in the user's test model, under "FMC Test" → "System Construction Kit": the packages "Air Pressure Sensor Chain" and "Temperature
  Sensor Chain". "Weather Station" (formerly "Thermometer") shows how chains are combined into a system:
  references to both sensor chains (input side, stacked), a `Software` component `Application` as the link with one
  input port per sensor value, and a reference to the "LC Display Chain" (output side), connected from the system's
  outer input ports to its outer output port.

**Actuator chain.** (rule from the user) It turns a software signal into something physical, e.g. a display or a
motion. Its structure is **software → hardware**. Example "LC Display Chain":

| Part | Kind | Input port (interface) | Output port (interface) |
|---|---|---|---|
| `LC Display Chain` (the capsule) | `Chain` | `Display Value` | `Visual Information` |
| `Display Driver Software` | `Software` | `Display Value` | `Register` |
| `LC Display` | `Electronic` | `Register` | `Visual Information` |

- The same rules as for a sensor chain apply (ports on the capsule, package structure, AV, DV, Compositions).
- The hardware Kind depends on the part (`Electronic`, `Mechanical`, or `Standard` while undecided).
- **(verified) Layout:** AV: capsule `290, -50, 540, 220`; software `320, -120, 200, 110`; hardware
  `600, -120, 200, 110`; port pairs at `top = -148`, `-188`, `-148`. DV: capsule `340, -40, 200, 80`; parts `210`
  and `470` at `top = -200`, each `200 x 80`.

**(verified) Layout that renders well for a chain** (left, top, width, height):
- AV: capsule `290, -50, 780, 220`; sensor `320, -120, 200, 110`; hardware `600, -120, 160, 110`; software
  `840, -120, 200, 110`. Port pairs alternate between the heights `top = -148` and `top = -188`, so every
  connector is straight and the labels don't collide. Z-order: ports in front (lowest `sequence`), then the parts,
  the capsule last.
- DV: capsule `340, -40, 200, 80`; parts `80`, `340` and `600` at `top = -200`, each `200 x 80`.

## Referencing a component from another place

**(rule from the user)** A model has no hyperlink-like references. When a component that is defined elsewhere
(e.g. an effect chain) is to be used somewhere, don't reuse the original element there. Build a **reference
copy** instead; the original is only referenced, while the copy is a part of the using component:

1. Create a copy of the **outermost component** of the original in the "Structural Elements" package of the place
   where the reference is needed: a new `agent` with the same classifier and Kind.
2. Give it **copies of the outer component's ports** (same interfaces). Don't copy its subcomponents; the
   internals exist only in the original.
3. Create `Dependency` connectors with the stereotype **`referenceOf`**, from the copy (source) to the original
   (target): **component → component, and each port → its original port**
   (`create_connector(type: "Dependency")`, then `update_connector(stereotype: "referenceOf")`).

How the copy belongs to the using component:
- Draw the copy **inside** the using component on its AV and connect the ports that are needed, e.g. the outer
  input port → the input port of the copy.
- **The reference is part of the decomposition:** create a **Composition** from the copy (part) to the using
  component (whole), as for any subcomponent, and show the copy in the DV of the using component. The containment
  rules above apply to it. The original gets no Composition to the using component.

Example: "Weather Station" (AV, DV, CAV) holds references to "Temperature Sensor Chain", "Air Pressure Sensor Chain"
and "LC Display Chain". In the CAV the original/copy pairs stand side by side, 500 units apart.

### Synchronising references with their original

**(rule from the user)** When a component of the System Construction Kit changes, its references can be brought in
line with it through the existing `referenceOf` relations: **new ports must be added** to the references, and
**deleted ports must be deleted** in the references too.

**(rule from the user) Synchronise only when the user asks for it.** Never start it on your own, not even right
after you changed a component of the System Construction Kit. In that case you may mention that references exist,
and nothing more.

1. **Find the references.** Read the original (`ea://element/{guid}`): its `Connectors` list the incoming
   `Dependency` connectors; each source is a reference copy. **(verified)** The list doesn't show stereotypes, so
   check that the connector is a `referenceOf` before treating the source as a reference.
2. **Compare the ports** of original and copy (`EmbeddedElements` of both). Match them through the port-to-port
   `referenceOf` dependencies, not through names (names are usually empty).
3. **New port** (an original port with no `referenceOf` from this copy): add a port to the copy with the same
   interface and stereotype `channel`, add the `referenceOf` dependency, and place it on the AV and CAV. Ask how it
   is to be connected in the using system; don't guess.
4. **Deleted port** (a copy port **without** a `referenceOf` dependency: deleting the original port removes the
   dependency with it): delete the copy port; its connections go with it. Before deleting, tell the user which ports
   and connections will be removed and wait for the confirmation.
5. Check the AV and CAV images and report what changed, including connections that were lost.

If a second port of the same interface appears, name both ports, in the original and in the copies.
**(open)** The user only described added and deleted ports. If an interface type or the Kind differs between
original and copy, report it and ask.

### Component Allocation View (CAV)

**(rule from the user)** A **`<Topic> CAV`** diagram (e.g. "Weather Station CAV") shows the reference components
**together with their originals**, so that it is visible which component references which. It belongs to the
"Diagrams" package of the using component's abstraction level.

- **Diagrams show only elements of their own abstraction level.** The CAV is the **only** exception within an
  abstraction level: only it may show components from several abstraction levels together. Never put an element
  of another abstraction level on an AV or DV; use a reference copy there.
- Create it like the other FMC4SE diagrams and place each copy and its original with their outer ports. The
  `referenceOf` dependencies then show on their own.
- **(verified, user's preference) Layout:** the **original on top** (`300, -50, 260 x 100`), the **copy below**
  (`300, -270, 260 x 100`), so the dependency arrows **point upwards**. Ports at `left = 293` and `553`, at the
  same position within both components, so the dependencies run straight. Output port labels: `labelOffsetX` `22`.

## Effect chain architecture of a system (Wirkkettenarchitektur)

**(pattern confirmed by the user)** A mechatronic system can be modeled in the logical architecture as a
combination of effect chains and software. Many different systems can be modeled this way.

```
physical inputs → sensor chains → software (Application) → actuator chains → physical outputs
```

| Layer | Component (Kind) | Interfaces |
|---|---|---|
| Input side | one sensor chain per physical input (`Chain`) | physical quantity → software value |
| Link | `Application` (`Software`) | one input port per sensor value, one output port per actuator value |
| Output side | one actuator chain per physical output (`Chain`) | software value → physical effect |

- To the outside the system has **only physical interfaces**. Between the chains and the `Application` there are
  only software values; the transition between software and hardware stays inside the chains (`Register`).
- Each chain is modeled once as its own `fctsys` and used in the system through a **reference copy**, so it can be
  reused in other systems and exchanged as long as its ports stay the same.
- The system component has Kind `Chain` in the test model.
- **(from the user)** Reusable system components that are referenced can be collected in a common package titled
  **`System Construction Kit`**. Their `fctsys` packages move there unchanged (`move_package` keeps GUIDs,
  connectors and diagrams, so existing references stay valid). Systems that use them stay outside. Example:
  "FMC Test" → "System Construction Kit" holds the three chains; "Weather Station" lies next to it. Before building
  a new chain, look there first.

Procedure for a new system:
1. Ask which physical inputs and outputs the system has and how the software links them.
2. Search the model for existing chains that fit; build only the missing ones (see "Effect chains").
3. Create the system's `fctsys` with its outer ports (the physical interfaces).
4. Add a reference copy for each chain and the `Application` component, with their ports and Compositions.
5. Connect outer inputs → sensor chains → `Application` → actuator chains → outer outputs.
6. Create the three views: **AV** (the chain of effects), **DV** (decomposition) and **CAV** (references).

**(verified) AV layout:** inputs on the left, outputs on the right, one row per sensor chain (140 units apart).
Chain copies `240 x 110`: sensor chains at `left = 190`, `Application` at `510` (`220` wide, tall enough for all
rows), actuator chains at `810`; system frame `160, -50, 920` wide, `320` high for two rows.

## Modeling workflow

1. Ask what the diagram should show before creating anything. FMC4SE diagrams show the compositional structure
   only; behavior and data structure go into UML/SysML diagrams.
2. Create the package structure in the way the rest of the model does (check `get_package_tree` first), then the
   diagram (see above).
3. Create agents, storages and channels as elements in the package (not nested in the diagram), then place them
   with `add_element_to_diagram`.
4. Create the accesses and channel connections as connectors in the direction of the information flow, then check
   with `ea://diagram/{guid}/image`.
5. Layout: group agents on one level, storages and channels between or below them, keep access arrows
   short and crossing-free. Use right-angled connectors as in activity diagrams (`update_diagram_link` with
   `EDGE=2;` and waypoints; see the `ea-uml-modeling` skill) once the elements are placed.

## Things to extend in this skill

Add to this skill when they have been confirmed in the user's model:
- The element and connector types of the FMC4SE toolbox (table above).
- Which settings `PDATA` and `StyleEx` of a hand-made FMC diagram contain, and how to get them onto a
  diagram created through the tools.
- Naming conventions for agents, storages and channels in this user's models.
- Layout conventions (sizes of agents and storages, spacing) that render well.
- The notation details from the GitHub repository and wiki, and how Kind, type and instance are stored.
- Behavior and value structure are intentionally not part of FMC4SE (use UML/SysML), so nothing to add there.
