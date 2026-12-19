# CS 330: Computational Graphics and Visualization

**Author:** Binal Patel
**Southern New Hampshire University**

## Project Overview

This repository contains my final project for CS 330: a 3D desk scene built in C++ with OpenGL. The scene recreates a real study desk with a stack of books, a coffee mug, a pencil cup with pencils, a glass ball, and an adjustable desk lamp. Every object is built from basic 3D shapes (boxes, cylinders, cones, spheres, tori, and planes) and uses textures, Phong lighting, and a navigable camera.

### Contents

| File | Description |
|------|-------------|
| `7-1_FinalProjectMilestones.zip` | Complete Visual Studio project: source code, shaders, textures, and the built executable |
| `Design Decisions.docx` | Explains the object choices, modeling approach, lighting, textures, and camera controls |

## Reflection

### How do I approach designing software?

This project taught me to break a complex design into simple, reusable parts. Before I wrote any code, I studied a photo of my reference scene and broke each object down into primitive shapes: the mug is a cylinder with a torus handle, and the lamp is a cylinder base, two thin cylinder arms, and a cone shade. That planning made it possible to build something detailed from a small set of building blocks.

My design process was to plan first, then build in layers. I sketched the layout, chose which shapes each object needed, and then added structure, transformations, textures, and lighting one milestone at a time. I can use the same approach in future work: understand the requirements, break the problem into smaller components, and design each piece so it can be reused and tested on its own. That applies just as well to security tools and compliance systems as it does to graphics.

### How do I approach developing programs?

I developed the scene by building and testing in small steps. I placed one object at a time, ran the program, and checked its position, scale, and rotation before moving on. I kept the code organized by separating responsibilities: `SceneManager` handles loading textures, materials, and drawing objects, `ViewManager` handles the camera and user input, and the shaders handle lighting.

Iteration was central to the project. Each milestone added a new layer (shapes, then camera movement, then textures, then lighting), and each one meant revisiting earlier work. For example, once lighting was added, some textures looked too dark, so I adjusted the materials and light positions until the scene looked natural. Over the milestones, I moved from writing code to get something on screen to writing code that is modular, commented, and easy to change. I also learned to check a submission carefully before turning it in, after an early upload was missing files.

### How can computer science help me in reaching my goals?

**Educational pathway:** Computational graphics strengthened my understanding of math in code, including vectors, matrices, and transformations, along with how the GPU processes data through a pipeline. These skills support later coursework in data visualization, software development, and any course that involves complex systems or algorithms.

**Professional pathway:** I am pursuing a career in information security and IT compliance. Visualization is a big part of that field: security dashboards, network maps, and risk reports all depend on presenting complex data clearly. This course also gave me hands-on practice with C++, debugging, version control, and modular design. More broadly, the habit of breaking a large problem into manageable parts and improving it step by step is how I plan to approach security assessments, audits, and technical projects in my career.
