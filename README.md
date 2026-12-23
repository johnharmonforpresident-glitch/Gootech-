# Gootech-
Internal Bistable Snap-Actuated Fiber Pretensioning (IBSFP) (or "Snap-Lock Core Tensioning"). —attaching fixed-length high-modulus fibers to an inverted internal bistable element prior to shell closure, followed by post-closure inversion to induce uniform fiber pretension—
# Internal Bistable Snap-Actuated Fiber Pretensioning (IBSFP)
**Alternative Title:** Snap-Lock Core Tensioning  
**Project / Suite:** Gootech Open-Source Hardware Matrix (Pro Stone & Pill Stone Sub-Assembly)  
**Author / Director:** J. Chancy H. ("Chancy Soul") — Director, P.A.C.E. & Deepcorps  
**License:** Creative Commons Zero v1.0 Universal (CC0 1.0) — Public Domain Dedication  
**Purpose:** Defensive Prior Art Publication  

---

## 1. Abstract
**Internal Bistable Snap-Actuated Fiber Pretensioning (IBSFP)** is a mechanical assembly method and internal structural device for imparting repeatable, high-tensile preload to high-modulus fibers (such as para-aramid/Kevlar) inside sealed or semi-sealed composite capsules without external tensioning jigs, turnbuckles, or post-closure mechanical access ports. A pre-stressed bistable spring element is positioned in a low-strain, un-snapped state inside a rigid or semi-rigid shell, tethered to fixed-length structural fibers routed through the shell wall. Once shell closure is complete, a single non-contact or impulse trigger (magnetic, thermal, acoustic, or mechanical shock) snaps the internal element into its second stable equilibrium state, pulling a calibrated stroke length ($\Delta L$) of fiber inward and locking the composite shell under permanent internal compressive/tensile preload.

---

## 2. Background & Problem Statement
Micro-capsules, splined interlocking pellets (e.g., *Pro Stone*), and rapid-deployment breach plugs (e.g., *Pill Stone*) rely on internal high-modulus fiber reinforcement and external trailing tethers to resist blast overpressure, hydrostatic crushing, and tensile pull-out. 

Conventionally, pretensioning fibers inside sub-20 mm sealed titanium or composite shells requires:
1. External hydraulic or mechanical tensioning fixtures during resin cure or welding,
2. Threaded mechanical tensioners that add mass, leak paths, and failure points, or
3. Thermal-shrink fibers that lack the specific modulus and creep resistance of para-aramids.

**IBSFP** eliminates external tensioning hardware by storing the mechanical actuation energy inside a miniature bistable core prior to shell sealing.

---

## 3. Core Architecture & Components
An IBSFP-equipped capsule comprises four primary elements:

1. **Outer Load-Bearing Shell:** A thin-walled, hollow pressure vessel (e.g., Grade 5 Titanium prolate spheroid or splined cylindrical plug) featuring micro-eyelets or fluoropolymer-lined pass-through ports.
2. **Internal Bistable Snap Element:** A formed spring disk, slotted radial-petal shell, or curved tape-spring (e.g., Beryllium-Copper, spring-tempered stainless steel, or beta-titanium) engineered with two distinct mechanical equilibrium states:
   * **State A (Assembled / Relaxed-Set State):** Inverted or concave configuration resting near the interior wall or end-cap.
   * **State B (Everted / Locked State):** Snapped convex configuration displaced axially by stroke distance $\Delta L$ toward the capsule center.
3. **High-Modulus Fiber Array:** Pre-cut, non-elastic or low-creep fibers (e.g., Kevlar 49, Vectran, or UHMWPE) anchored at one end to the apex/load-bearing hub of the bistable element and routed through the shell wall to external anchoring crimps, swages, or trailing tethers.
4. **Actuation Coupling (Optional):** A soft-magnetic or ferromagnetic mass (e.g., Co-Fe-V insert) bonded to the bistable apex to enable contactless electromagnetic impulse snapping after hermetic sealing.

---

## 4. Operational & Assembly Sequence
1. **Zero-Tension Assembly:** The bistable element is placed inside the open shell halves in **State A**. Pre-measured Kevlar fibers are bonded, knotted, or swaged to the bistable element's apex and passed through the shell eyelets with zero slack, while the shell remains unpressurized and unstressed.
2. **Hermetic Closure:** The shell halves are laser-welded, brazed, or adhesive-bonded shut. Because the fibers are slack-free yet untensioned, no clamping forces fight the shell alignment during sealing.
3. **Snap Triggering:** An external trigger—such as a pulsed magnetic field acting on an internal Co-Fe-V driver, localized induction heating, ultrasonic vibration, or a mechanical impact—drives the bistable element past its snap-through buckling threshold.
4. **Inversion & Preload Lock:** The bistable element snaps into **State B**, retracting the fiber anchor point by $\Delta L$. Because the fiber length is fixed at the exterior shell wall, the retraction converts directly into elastic fiber strain ($\epsilon = \Delta L / L_0$) and compresses the outer shell into a rigid, pretensioned state.

---

## 5. Mathematical Governing Principle
For a fiber bundle of total effective stiffness $k_f = \frac{E_f A_f}{L_0}$ and a bistable element with snap-through stroke $\Delta L$ and post-snap holding force $F_{\text{hold}}$:

$$F_{\text{preload}} = \min\left(F_{\text{hold}},\; \frac{E_f A_f}{L_0} \Delta L\right)$$

Where:
* $E_f$ = Young's modulus of the fiber (e.g., $\approx 112\text{ GPa}$ for Kevlar 49),
* $A_f$ = Total cross-sectional area of the internal fiber strands,
* $L_0$ = Unstrained fiber path length between the State A apex and exterior shell anchor,
* $\Delta L$ = Net axial displacement of the apex between State A and State B.

To prevent reverse snap-back under operational shock, the bistable geometry is designed with an asymmetric energy barrier where the reverse snap force exceeds the maximum expected external tensile load ($F_{\text{reverse}} > F_{\text{preload}} + F_{\text{external}}$).

---

## 6. Primary Applications & Embodiments
* **Embodiment 1 — Pro Stone (Splined Interlocking Capsule):** A 12 mm × 6 mm titanium prolate spheroid with 6 longitudinal splines and a tip-mounted micro-neodymium magnet. IBSFP tensions internal cross-bracing fibers and pulls trailing Kevlar tails taut against internal seals upon deployment.
* **Embodiment 2 — Pill Stone (Submarine Breach Plug):** A pre-tensioned cylindrical plug with external splines and worm threads (*Snake Strings*). Triggering IBSFP post-insertion draws internal radial reinforcement fibers tight, locking the plug's outer elastomeric seals against high hydrostatic pressure.
* **Embodiment 3 — Multi-Stage Sequential Tensioning:** Nesting two or more bistable elements with distinct snap-through thresholds inside a single structure to allow staged pretensioning (Stage 1 during assembly; Stage 2 upon field deployment).

---

## 7. Defensive Prior Art Notice
This document is intentionally published to the public domain under **CC0 1.0 Universal** to establish irrevocable defensive prior art as of the publication timestamp. No party may claim exclusive patent rights over the described method of assembling untensioned fibers to an un-snapped internal bistable element prior to enclosure closure and subsequently inverting said element to induce permanent fiber pretension.
