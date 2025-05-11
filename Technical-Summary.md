# Safari – Technical Summary  

## Development Environment and Tools  
- **Game Engine**: Unity 6  
- **Version Control**: GitLab (collaborative development)  
- **Graphics**: 3D, assets from the Unity Asset Store  
- **Architecture**: Model-View-Controller-Service (MVCS)  

## Key Technological Decisions  

### Unity 6 and 3D Rendering  
The project is fully developed in 3D using the Unity 6 engine. During development:  
- The environment, animals, and interactive objects are built from 3D models.  
- Animations and movement models are applied (e.g., animal movement, jeep navigation).  
- Lighting and weather effects ensure a dynamic environment.  

### MVC Architecture  
To maintain a structured and sustainable codebase, the project follows the **MVC (Model-View-Controller) pattern**:  
- **Model (Data Management)**: Handles data related to animals, plants, vehicles, and other game elements.  
- **View (Rendering)**: Implements the game's graphical interface in Unity.  
- **Controller (Logic & Interactions)**: Manages game mechanics, AI, and event handling.

### Services
The project utilizes Services to encapsulate and manage independent systems that operate across MVC layers. These services handle cross-cutting concerns and reusable logic that is not specific to any single component of MVC.

## Source Code and Version Control  
Development takes place on **GitLab**, where each developer works on their own branch and integrates changes via **Merge Requests**.  
Version control ensures efficient rollback to previous states and facilitates seamless team collaboration.  

## Asset Management  
- All visual and audio assets are sourced from the **Unity Asset Store**, minimizing custom modeling workload.  
- The **Unity Addressable Asset System** may be used to optimize memory management for asset loading and handling.  

## External Planning Tools  
To ensure smooth project planning and design:  
- **Wireframing and UI/UX Design**: All wireframes and UI layouts are created using **Figma**.  
- **Task Management**: Project milestones, and tasks are tracked using **GitLab**.  
- **Documentation**: Design guidelines, feature specifications, and development notes are maintained in **Notion**.  

## Additional Technical Aspects  
- **AI and Simulation**: Animal movement and behavior are driven by heuristics and **state machines**.  
- **Gameplay and UI**: An interactive interface allows for park management, vehicle operation, and animal observation.  
- **Save System**: Players can save and load game progress.  