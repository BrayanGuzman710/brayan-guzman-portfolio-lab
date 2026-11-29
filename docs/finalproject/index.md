
## Week 1: Problem Selection & Initial Prototype Design

Goal: Select a real-world problem that you, a friend, or a family member personally experience and refine your prototype design to address it. The goal of this week is to identify a meaningful challenge that can be solved through manufacturing and to develop the first iteration of your prototype using research, modeling, and feedback.

Objective: Choose a problem that can be addressed with 3D printing/laser cutting and develop an initial design concept.

Week 1 and 2 Solidworks Files: 

- [Download Circuit Holder Base](Circuit%20Holder%20Base.SLDPRT)
  
- [Download Circuit Board Support](Circuit%20Board%20Support.SLDPRT)
  
- [Download Circuit Board Jaw](Circuit%20Board%20Jaw.SLDPRT)
  
- [Download SolidWorks Assembly](Assem1.SLDASM)
  
- [Download Wire Clamp Jig](Wire%20Clamp%20JIG.SLDPRT)
  
- [Download Wire Clamp Top](Wire%20Clamp%20Top.SLDPRT)



# Final Project: Adjustable Circuit-Board Holder

## Table of Contents

- [Problem and Selection](#problem-and-selection)
- [Research](#research)
- [Design and Modeling](#design-and-modeling)
- [Manufacturing and Iteration](#manufacturing-and-iteration)
- [Testing and Results](#testing-and-results)
- [Video and Design Files](#video-and-design-files)
- [Resources](#resources)


<video controls playsinline preload="metadata" style="width:100%; max-width:700px;">
  <source src="IMG_5810_GitHub.mp4" type="video/mp4">
</video>


## Problem and Selection

### Problems Considered

1. **Holding circuit boards:** Small boards move around while components are installed or inspected. Holding the board by hand also makes it difficult to use tools.

2. **Holding model panels:** Thin panels can shift during model assembly, making it difficult to position and attach small details.

3. **Holding wires:** When soldering or working with wires it is hard to solder and hold them together.

### Selected Problem

I selected the problem of holding circuit boards during assembly, inspection, and other detailed work. My goal was to create an adjustable holder that supports a board by its edges and leaves space underneath it.

My proposed solution uses two sliding supports mounted on a slotted base. Replaceable jaws fit over the supports and provide grooves for the board’s edges. Moving the supports changes the spacing for different board sizes.

## Research

### Spiral Design Process

The Spiral Design Process uses repeated cycles to develop and
improve a design. Originally it was developed for software engineering..

- **Planning:** Define the problem, requirements, possible
  solutions, and goals for the next prototype.
  
- **Risk analysis:** Identify uncertainties that could cause
  failure and decide how to check them.
  
- **Engineering:** Create sketches, CAD models, test pieces,
  and manufactured prototypes.
  
- **Evaluation:** Compare results with the requirements, collect
  feedback, and decide what to change in the next run.

For my holder, important risks include the fit between the SLA
jaws and FDM supports, movement along the slots, and prints. Small fit tests can address these uncertainties before
manufacturing every component. Each cycle should produce evidence
that guides the next design decision.


### FDM Anisotropy

Anisotropy means a material’s properties depend on direction. FDM builds parts using filament paths and stacked layers. The connections between layers can be weaker than the
material within a layer, making print orientation important.

For this holder, there is a sideways force on a jaw bends its upright. Printing with the support foot flat provides a good bed-contact surface and avoids major unsupported features. However, it does not automatically provide the strongest orientation: bending can put tension across layer interfaces near the upright’s base.

I therefore need to evaluate the support under the light forces expected during use. Possible improvements include adding reinforcing ribs, increasing wall thickness, or changing the
orientation. Increasing infill alone does not remove directional weakness.


### SLA Shrinkage and Dimensional Accuracy

SLA resin changes as it cures. Additional cross-linking during post-curing can improve mechanical properties while also causing minor shrinkage. The amount depends on the resin and processing conditions, so one shrinkage percentage should not be applied to every material.

Formlabs explains that its material settings account for expected shrinkage during printing and post-curing. This means I will use the correct resin profile and recommended processing procedure before considering additional dimensional compensation.

My jaw pocket is 12.4 × 60.4 mm, compared with the upright’s nominal 12 × 60 mm dimensions. This provides an initial clearance of 0.2 mm on each side when centered. It is a design allowance, not a measured shrinkage correction.

I should check the jaw fit after washing and the recommended post-curing. If the fit is unsuitable, I can adjust the pocket based on measurements and repeat the test.


### Laser-Cutting Kerf

Kerf is the width of material removed by the laser. Without compensation, external parts generally become smaller and internal openings become larger than their drawn dimensions.

For accurate joints, I would cut a test piece using the intended material and settings, measure the result, and compensate the cut path. The geometric offset is approximately half the measured kerf: outward around external boundaries and inward around holes. The software’s compensation convention must also be checked.

My selected prototype uses FDM and SLA. If I used a laser-cut base in a future version, I would measure kerf and sheet thickness before finalizing mounting slots or press-fit connections.

## Design and Modeling

# Concept

I modeled the holder in SolidWorks using millimeters. The design contains a base, two sliding supports, and two removable jaw caps.

The support feet span both base slots. Each support has two mounting holes so bolts and nuts can secure its position. The jaw grooves face inward toward each other.


### Design Dimensions

| Feature | Design dimension |
|---|---:|
| Base footprint | 225 × 180 mm |
| Slot width | 6.5 mm |
| Slot arc-center spacing along its length | 185 mm |
| Distance between parallel slot centerlines | 100 mm |
| Support foot | 30 × 130 × 8 mm |
| Support mounting-hole diameter | 6.5 mm |
| Support mounting-hole spacing | 100 mm |
| Upright footprint | 12 × 60 mm |
| Upright height above foot | 50 mm |
| Jaw outer footprint | 20 × 64 mm |
| Jaw overall height | 24mm |
| Jaw pocket | 12.4 × 60.4 mm |
| Jaw pocket depth | 12 mm |
| Board groove opening | 3 mm |
| Board groove depth | 3 mm |
| Groove upper edge below closed top | 3 mm |

<img width="682" height="486" alt="image" src="https://github.com/user-attachments/assets/13be03d2-4782-42f0-9b7b-38ea110c6a31" />
<img width="710" height="490" alt="image" src="https://github.com/user-attachments/assets/3a7b5702-6551-417e-b17f-28429e92687a" />
<img width="302" height="534" alt="image" src="https://github.com/user-attachments/assets/6db545cb-2be8-49a4-821d-f781b461e6f6" />
<img width="274" height="560" alt="image" src="https://github.com/user-attachments/assets/71d9e53d-482b-437b-8b28-704b9cdc86ba" />
<img width="326" height="598" alt="image" src="https://github.com/user-attachments/assets/d54bc3f4-aa39-476a-b5ac-6ca6a7f7e586" />
<img width="320" height="502" alt="image" src="https://github.com/user-attachments/assets/119edeb4-5ee0-4293-afdf-8447424c7302" />
<img width="250" height="538" alt="image" src="https://github.com/user-attachments/assets/21a40415-93d9-4dba-9e4c-5e2cc1d453bc" />
<img width="866" height="518" alt="image" src="https://github.com/user-attachments/assets/84a333c9-d007-47ce-b893-6fbb999fdda0" />
<img width="912" height="458" alt="image" src="https://github.com/user-attachments/assets/5f4ef50e-b5be-4edb-ae5a-60a19a2f2ea3" />
<img width="1210" height="469" alt="image" src="https://github.com/user-attachments/assets/74c9b900-fca8-4299-9c87-05c2b018bcc5" />

### Manufacturing Process Selection

I selected FDM for the base and supports and SLA for the removable jaws. This divides the structure and interchangeable gripping features between two manufacturing technologies.

The jaw pocket includes a starting clearance of 0.2 mm per side around the nominal upright. This clearance must be checked using printed parts.

PETG was selected for the FDM components because of its durability, toughness, and resistance to deformation. These properties are beneficial for the base and supports because they provide structural stability to the assembly.

SLA resin was selected for the removable jaws because of its dimensional accuracy and smooth surface finish. These characteristics are important for smaller features that interact directly with the circuit board.

Combining both manufacturing processes allowed me to take advantage of the strengths of each technology while creating a functional assembly.

## Manufacturing 

### FDM Preparation

The base was positioned flat on the print bed. The intended support orientation places the broad underside of its foot on the bed, with the upright extending upward.
<img width="1534" height="686" alt="image" src="https://github.com/user-attachments/assets/2413a263-1599-4931-baca-6100b79d7d48" />
<img width="1263" height="720" alt="Screenshot 2026-11-17 124404" src="https://github.com/user-attachments/assets/2721e878-92f9-49a5-87e8-17a6f78f6bcc" />
<img width="738" height="526" alt="image" src="https://github.com/user-attachments/assets/082cd075-1e40-4340-85b9-a0af923561a8" />

### SLA Preparation
<img width="934" height="716" alt="image" src="https://github.com/user-attachments/assets/0fe38568-9e28-48f2-8564-2d75c7df6f7d" />
<img width="1911" height="966" alt="Screenshot 2026-11-17 125414" src="https://github.com/user-attachments/assets/90f3e87d-28d4-4ef5-8ad7-9c24deb130ad" />


# Testing and Results

### FDM Components
<img width="3024" height="4032" alt="IMG_5877" src="https://github.com/user-attachments/assets/583628b9-2004-480d-b30f-ca50b725f891" />
<img width="3024" height="4032" alt="IMG_5876" src="https://github.com/user-attachments/assets/53e9a98e-dc66-4536-80b0-897b315cbbcd" />
<img width="3024" height="4032" alt="IMG_5875" src="https://github.com/user-attachments/assets/b57e8aa9-79b4-4e83-9ea9-cfb591e94521" />

After manufacturing, the FDM components were inspected for dimensional accuracy, surface quality, and printing defects. Particular attention was given to the grooves and mounting features because these areas affect the movement and fit of the adjustable supports.

### SLA Components

<img width="3024" height="4032" alt="IMG_5879" src="https://github.com/user-attachments/assets/32b358fe-d48e-4915-9120-bc50ff7e43e2" />
<img width="3024" height="4032" alt="IMG_5878" src="https://github.com/user-attachments/assets/0d596a85-a964-46b3-99b3-763a76c86abb" />
<img width="4284" height="5712" alt="IMG_5797" src="https://github.com/user-attachments/assets/319eed00-ab81-4db1-8aa1-9854530b9d7a" />

The SLA components required additional post-processing to remove excess resin and prepare the parts for assembly. The jaw mounting features were inspected to determine whether they could properly interface with the FDM supports.

### Assembly

<img width="3024" height="4032" alt="IMG_5880" src="https://github.com/user-attachments/assets/bcb95428-476e-48fa-a5db-d381e92a6584" />


The components were brought together to evaluate the alignment, clearances, and functionality of the circuit board holder.

## Design Iterations

The circuit board holder underwent several design modifications throughout the development process. These changes followed the Spiral Design Process, allowing the design to be continuously evaluated and improved.

| Design Feature | Modification | Reason |
|---|---|---|
| Base | Increased to 225 mm x 180 mm | Provide additional working space |
| Support orientation | Changed to vertical alignment | Accommodate different circuit board sizes |
| Groove depth | Reduced from 5 mm to 3 mm | Improve the support interface |
| Removable jaws | Added separate SLA components | Improve versatility and dimensional accuracy |


One of the challenges encountered during manufacturing was the initial FDM printing orientation, which resulted in material accumulation and poor print quality. This demonstrated the importance of evaluating build orientation before manufacturing a component.

The design iterations helped improve the functionality and manufacturability of the circuit board holder.

## Lessons Learned

Throughout this project, I learned the importance of considering manufacturing limitations during the initial design process. Factors such as dimensional tolerances, print orientation, material properties, and component clearances can significantly affect the functionality of a manufactured assembly.

I also learned how FDM and SLA manufacturing processes can complement each other. FDM is beneficial for larger structural components, while SLA provides greater detail for smaller components.

The Spiral Design Process allowed me to identify problems and make improvements throughout the project instead of relying entirely on the initial design.

I spent around 5 hours with this project.


## Resources

- [Spiral Design Process - MIT](https://www.mit.edu/)
  
- [Prusa Knowledge Base](https://help.prusa3d.com/)
  
- [Formlabs Learning Resources](https://formlabs.com/blog/)
  
- SolidWorks



## Week 2 Enhance The Prototype

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/be4bebed-1aba-43b6-bdad-116208bcacfb" />


## Table of Contents

- [Project Overview](#project-overview)
- [Design Improvements](#design-improvements)
- [Design and Modeling](#design-and-modeling)
- [Manufacturing](#manufacturing)
- [Testing and Final Results](#testing-and-final-results)
- [Lessons Learned](#lessons-learned)
- [Design Files and Resources](#design-files-and-resources)


## Project Overview

For Part 2 of my final project, I decided to expand the functionality of the adjustable circuit board holder developed in Part 1. The original design was intended to hold circuit boards of different sizes while performing soldering and electronic maintenance.

Although the original design provided an adjustable platform, I wanted to make the assembly more versatile by introducing interchangeable wire-holding attachments. These attachments allow two wires to be positioned in alignment for soldering without requiring the user to manually hold them.

The goal was to improve the functionality of the original product without having to manufacture an entirely new assembly.

<img width="4284" height="5712" alt="IMG_5851" src="https://github.com/user-attachments/assets/991a6e6d-ac60-4d36-9031-1a674f5a5d43" />
<img width="4284" height="5712" alt="IMG_5853" src="https://github.com/user-attachments/assets/177d5e31-647a-456b-91b8-826e68579e23" />
<img width="4284" height="5712" alt="IMG_5854" src="https://github.com/user-attachments/assets/8f8fee62-362b-4127-8a7b-2be7b15b7897" />
<img width="4284" height="5712" alt="IMG_5855" src="https://github.com/user-attachments/assets/26eb05a1-7b86-4472-9140-d934e9f629cd" />
<img width="4284" height="5712" alt="IMG_5856" src="https://github.com/user-attachments/assets/e0eb081e-3b4f-4d9b-b996-25dbe3869e7f" />
<img width="4284" height="5712" alt="IMG_5857" src="https://github.com/user-attachments/assets/3f0a84ae-61e9-4144-931f-bb3d219f3db3" />

## Design Improvements

The main improvement for Part 2 was the development of interchangeable wire-holding clips. These clips were designed to fit onto the existing adjustable supports, maintaining compatibility with the original circuit board holder.

The orientation of the clips was designed to hold wires horizontally so that two wires could be positioned together for soldering. Additional adjustability was incorporated into the design to accommodate different wire sizes.

By reusing the original base and supports, I was able to reduce material usage while increasing the functionality of the product.

| Feature | Part 1 | Part 2 |
|---|---|---|
| Base | 225 mm x 180 mm | Reused original base |
| Supports | Adjustable supports | Reused adjustable supports |
| Attachments | Circuit board jaws | Interchangeable wire clips and jaws |
| Adjustability | Different circuit board sizes | Different board and wire sizes |
| Functionality | Circuit board holding | Circuit board holding and wire soldering |


## Design and Modeling

The new wire-holding attachments were modeled using SolidWorks. The dimensions of the original SLA jaws were used as a reference to ensure that the new attachments would fit onto the existing supports.

The wire-holding features were positioned horizontally to allow two wires to be aligned with each other. The design also incorporated features intended to accommodate different wire diameters.

Throughout the modeling process, I considered dimensional tolerances, clearances, ease of assembly, and manufacturing limitations. Maintaining compatibility with the original supports was one of the most important design requirements.

The final design allows the user to switch between the circuit board jaws and the wire-holding attachments without replacing the entire assembly.

The wire clamp incorporates a parametrically controlled groove using SolidWorks global variables and equations. Changing the groove width automatically adjusts its depth, allowing the design to accommodate different wire sizes without remodeling the component.

<img width="1101" height="563" alt="Screenshot 2026-11-29 174952" src="https://github.com/user-attachments/assets/dc35d49a-4b04-40cc-9c42-1e7378dfe119" />
<img width="941" height="303" alt="Screenshot 2026-11-29 174718" src="https://github.com/user-attachments/assets/0cb11c6d-669a-4eee-b074-ea7217cb5da9" />
<img width="1502" height="862" alt="Screenshot 2026-11-29 174820" src="https://github.com/user-attachments/assets/d5bbbdf6-df3f-40bb-9b9f-3d43102e1b48" />


<img width="341" height="592" alt="image" src="https://github.com/user-attachments/assets/3bd0270b-7388-49c3-bdc9-9ee3533779a9" />
<img width="371" height="756" alt="image" src="https://github.com/user-attachments/assets/74a3ecac-0f68-432c-a5c8-409d8e1fb066" />
<img width="357" height="740" alt="image" src="https://github.com/user-attachments/assets/ff9c1d8e-77b8-41c4-aa52-43ead914aece" />
<img width="775" height="417" alt="image" src="https://github.com/user-attachments/assets/fa285435-f646-47d0-b226-5213abff85e7" />
<img width="467" height="726" alt="image" src="https://github.com/user-attachments/assets/e5bd8b8e-dd5f-42f7-ace6-af7e04b6c58f" />
<img width="995" height="277" alt="image" src="https://github.com/user-attachments/assets/17ed2d4e-f847-4fd6-919c-66822a44fc21" />
<img width="532" height="766" alt="image" src="https://github.com/user-attachments/assets/2fe49867-d7ca-47d7-a7a1-3c0a6b6e48af" />
<img width="908" height="297" alt="image" src="https://github.com/user-attachments/assets/aca9ffd9-c194-4975-a035-287c38451500" />


<img width="4284" height="5712" alt="IMG_5884" src="https://github.com/user-attachments/assets/1ecf2c25-a423-48e3-bf17-94863390ded0" />
<img width="4284" height="5712" alt="IMG_5883" src="https://github.com/user-attachments/assets/8d5da410-d539-47a2-8eca-bdd4b45b94b8" />
<img width="4284" height="5712" alt="IMG_5882" src="https://github.com/user-attachments/assets/e80ea0ab-f582-4295-b8d8-e6cac1b4dc67" />
<img width="4284" height="5712" alt="IMG_5881" src="https://github.com/user-attachments/assets/6c30c13e-bc32-49b7-b674-84fc4fe0c869" />


## Manufacturing

<img width="4284" height="5712" alt="IMG_5887" src="https://github.com/user-attachments/assets/089626f2-a0ef-4f4c-a78c-0099e618d722" />
<img width="4284" height="5712" alt="IMG_5885" src="https://github.com/user-attachments/assets/e12ff718-528f-4e00-9ec5-953d3da66c75" />


### Preprocessing

The wire-holding attachments were designed with additive manufacturing limitations in mind. Factors such as build orientation, dimensional accuracy, support requirements, and surface quality were considered when preparing the components for manufacturing.

Since the attachments needed to fit onto the existing supports, maintaining dimensional accuracy was particularly important.

<img width="1550" height="830" alt="Screenshot 2026-11-27 144433" src="https://github.com/user-attachments/assets/eedcc0a0-a654-4907-9751-c748c7847512" />


## Testing and Final Results

The purpose of testing was to determine whether the new wire-holding attachments met the intended design requirements. The primary areas of evaluation included compatibility, wire retention, alignment, adjustability, and stability.

| Test | Result |
|---|---|
| Attachment Fit | Clips fit onto existing supports |
| Wire Retention | Wires remain securely positioned |
| Wire Alignment | Two wires can be aligned for soldering |
| Adjustability | Different wire sizes can be accommodated |
| Stability | Assembly remains stable during use |
| Interchangeability | Attachments can be easily replaced |

<img width="3024" height="4032" alt="IMG_5889" src="https://github.com/user-attachments/assets/8b98c2e8-6d54-4da2-9d11-74e6d62fa673" />
<img width="3024" height="4032" alt="IMG_5888" src="https://github.com/user-attachments/assets/71f0f0fe-1fe6-4570-b2f7-1b3218803941" />


### Assembly Instructions

1. Place the FDM base on a flat working surface.
2. Install the adjustable supports into the base grooves.
3. Select either the circuit board jaws or the wire-holding attachments.
4. Install the selected attachments onto the supports.
5. Adjust the support positions according to the size of the circuit board or wires.

### Final Product

The improved design combines the functionality of a circuit board holder and a wire-holding fixture into one modular assembly. The interchangeable attachments are intended to allow the user to perform different electronic maintenance and soldering tasks without requiring separate fixtures.

### Final Presentation

The final presentation summarizes the original problem, design development, manufacturing processes, design improvements, and functionality of the final prototype.

<video width="100%" controls playsinline>
  <source src="IMG_5892_github.mp4" type="video/mp4">
</video>

## Lessons Learned

Throughout Part 2 of this project, I learned the importance of designing products with modularity and future improvements in mind. By utilizing the original base and adjustable supports, I was able to expand the functionality of the product without completely redesigning the assembly.

I also learned that dimensional tolerances and clearances are important when designing interchangeable components. Even small dimensional differences can affect the fit and functionality of an assembly.

The Spiral Design Process allowed me to build upon my original design and introduce additional features that addressed new applications. This project helped me improve my SolidWorks modeling skills and my understanding of design for additive manufacturing.

I spent 5 hours on this assignment. 

### Resources

- [Spiral Design Process - MIT](https://www.mit.edu/)
  
- [Prusa Knowledge Base](https://help.prusa3d.com/)
  
- [Formlabs Learning Resources](https://formlabs.com/blog/)
  
- SolidWorks
