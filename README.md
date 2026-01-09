# Analog Layout of Differential Pair in Cadence Virtuoso using 90nm GPDK

##  Overview
 **Analog layout design of a CMOS differential pair** implemented in **Cadence Virtuoso** using the **90nm Generic PDK (GPDK)**.  
The project focuses on **device matching, layout symmetry, dummy placement, and clean routing**, which are essential for high-performance analog circuits.

>  This project implements a **differential pair**, not a complete differential amplifier (no gain stage or loads).

---

## 🔧 Tools & Technology
- Cadence Virtuoso
- Assura (DRC / LVS / ERC)
- 90nm Generic PDK (GPDK)

---

##  Key Features Implemented

---

##  Differential Pair Schematic
The schematic represents a **basic CMOS differential pair** with two matched transistors sharing a common source node.  
This stage converts **differential input voltage into differential current**.

## Schematic View
![Schematic](schematic.png)

---

## ⭐ Common-Centroid Matching Technique ⭐
To minimize **systematic (gradient) mismatch**, a **2-D common-centroid layout technique** is used.

### Placement Pattern Used:
ABBAABBAAB  
BAABBAABBA

**Why common-centroid?**
- Cancels **process gradients** in both X and Y directions
- Ensures:
  - \( x_{centroid,A} = x_{centroid,B} \)
  - \( y_{centroid,A} = y_{centroid,B} \)
- Reduces input offset voltage
- Improves CMRR

This placement was **verified mathematically** by centroid and gradient analysis, not just visual symmetry.

---



 ### Layout (Common-Centroid Placement)
![Layout](layout.png)

 **PR (Placement & Routing) boundary** is created around the layout
 
---

##  Dummy Transistors for Edge Effects
Dummy transistors are placed at the **physical boundaries of the matched array** to absorb:
- STI stress
- Etch and lithography edge effects

### Dummy strategy:
- Dummy columns placed on **left and right edges**
- Geometry and orientation same as active devices
- Dummies are **not used as signal devices**

## Layout with Dummy Transistors
![Layout with Dummies](layout_with_dummy.png)


---

##  Proper and Symmetric Analog Routing
Routing is performed following **good analog layout practices**:

- Symmetric routing for matched nodes
- Same metal layers, widths, and via count
- Shared source routing kept compact
- Preferred routing directions followed:
  - Metal-1 → Vertical
  - Metal-2 → Horizontal
  - Higher metals used for longer routes

This ensures routing parasitics do not degrade matching.

---

## Physical Verification

## DRC (Design Rule Check)
- Layout passes all DRC rules
- No spacing, width, or enclosure violations

### DRC Check Result
![DRC Check](drc_check.png)

---

## LVS (Layout Versus Schematic)
- Layout matches schematic connectivity
- Devices and nets correctly recognized

### LVS Check Result
![LVS Check](lvs_check.png)

---

## ERC (Electrical Rule Check)
- No floating gates
- No unconnected wells or substrates
- All dummy devices properly tied

### ERC Check Result
![ERC Check](erc_check.png)


