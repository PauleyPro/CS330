# CS 330: Computational Graphics and Visualization

**Southern New Hampshire University (SNHU)**  
**Student:** Jeremy Pauley  
**Program:** B.S. Computer Science, Software Engineering

## Course Overview

CS 330 introduces the principles of computational graphics and visualization through C++ and OpenGL. The course focuses on constructing 3D objects from primitive meshes, applying transformations, mapping textures, implementing lighting, and developing interactive camera controls.

## Final Project: Viking-Inspired Drafting Station

For my final project, I developed an interactive 3D drafting station inspired by a larger digital estate concept. The scene includes a wooden drafting desk, angled drafting board, parchment scrolls, drawing compass, and an animated hanging lantern.

The project demonstrates primitive mesh reuse, texture mapping, material management, Phong lighting, and modular object construction. It was developed using C++, OpenGL, GLFW, GLM, and Visual Studio 2022.

## Camera Controls

| Input | Action |
| --- | --- |
| W / S | Move forward / backward |
| A / D | Move left / right |
| Q / E | Move upward / downward |
| Mouse | Adjust viewing direction |
| Mouse wheel | Adjust movement speed |
| P | Perspective projection |
| O | Orthographic projection |
| Esc | Close application |

# Project Reflection

## 1. How do I approach designing software?

I approach software design by establishing a clear vision of what I want to accomplish, identifying the systems needed to support that vision, and breaking the work into manageable components. Although I entered CS 330 with experience creating models and animations in Blender and other development environments, this course challenged me to approach three dimensional design from the underlying programming perspective. I had to consider how individual primitive meshes could be transformed, combined, textured, and illuminated to construct an environment rather than relying on modeling software to handle those operations.

For my final project, I began with a visual reference of a Viking inspired drafting station and identified the individual objects and materials necessary to recreate it. I prioritized reusable geometry and modular construction, separating objects into dedicated C++ files while maintaining shared transformation, texture, and material functions. This approach allowed me to refine individual components without restructuring the entire scene. Moving forward, I can apply these same principles to larger software projects by establishing clear design requirements, identifying opportunities for reuse, and considering maintainability alongside the intended user experience.

## 2. How do I approach developing programs?

My approach to development centers on incremental implementation, testing, and refinement. Throughout CS 330, each milestone expanded upon the previous work, beginning with primitive shapes and geometric transformations before introducing camera navigation, texture mapping, materials, and lighting. While I was already comfortable working with three-dimensional assets, implementing these systems through C++ and OpenGL required me to become more deliberate about how graphical objects are constructed and rendered.

Iteration was particularly important as the scene became more complex. I frequently adjusted object proportions and positioning, experimented with textures, and refined lighting to achieve the intended atmosphere. I also encountered limitations within the provided shader framework that required me to investigate how lighting calculations were being performed rather than simply adjusting values until the scene looked correct. Developing the animated lantern and improving camera behavior further reinforced the importance of understanding how individual systems interact.

As I progressed through the milestones, my development process evolved from implementing individual requirements toward building a more organized and maintainable application. Separating object rendering into dedicated files, reusing functions for repeated geometry, and distinguishing initial lighting configuration from frame by frame updates made the project easier to manage. These experiences reinforced a development philosophy I intend to carry forward. To build functionality incrementally, understand the systems being used, test changes carefully, and avoid unnecessary complexity when a simpler, reusable solution is available.

## 3. How can computer science help me in reaching my goals?

Computer science provides the technical foundation for my long term goals in software engineering, interactive development, and educational technology. One of the most valuable aspects of CS 330 was learning more about the processes operating beneath the tools I had previously used for modeling and animation. Understanding geometric transformations, the rendering pipeline, texture mapping, shaders, and lighting calculations gives me a stronger foundation for working with graphical applications and making informed decisions about their design, performance, and maintainability.

Professionally, I intend to apply these skills to interactive software, game development, and larger virtual environments, including the digital estate concept that inspired my final project. Academically, I plan to continue my education beyond my bachelor's degree, with a particular interest in ethical artificial intelligence and its application to education. I believe computational graphics and visualization can contribute to that work by providing interactive ways to communicate complex information, support simulations, and create more engaging educational experiences. CS 330 has expanded both my technical capabilities and my understanding of how graphical systems can contribute to the software I hope to develop in the future.

## Acknowledgments

The project builds upon the instructional OpenGL framework provided by Southern New Hampshire University. Concept reference imagery was developed using OpenAI's ChatGPT.
