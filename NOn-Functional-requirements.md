---
title: Non Functional requirements
---




# Non-functional Specification

### Maintainability: 
 - The program is designed with future enhancements in mind, allowing for the seamless addition of new features. Clear documentation supports this process, ensuring the code remains well-structured, easy to navigate, and adaptable to modifications or extensions.
 
### Dependability:

- The program operates without errors under normal usage.
- In case of incorrect user input, an error message is shown, allowing users to correct and reattempt their input.
- The program is stable and does not crash unexpectedly.
- Data persistence is reliable, utilizing JSON-formatted storage.

### Security:

- Since the program does not store personal data or access the internet, security concerns are not applicable.

### Efficiency:

- The application ensures minimal resource consumption, with low demands on the CPU, memory, and storage.
- It responds quickly, with input response times under 0.5 seconds even on low-end PCs.
- Network connectivity is not required for operation.

### Acceptability:

- The user interface is intuitive and easy for anyone to navigate and understand.
- A "Help" section is available, providing prewritten descriptions and instructions to guide the user through various game elements. 
- No separate guide or manual is required for usage.

### Portability:

- The application supports most personal computers running Windows 10 and 11.
- No installation is required; the program can be executed directly after building from source.
- Built using the Unity game engine.
 
### Usability:

- The user interface is intuitive and easy for anyone to navigate and understand.
- A "Help" section is available, providing prewritten descriptions and instructions to guide the user through various game elements. 
- No separate guide or manual is required for usage.

### Environmental:

- The program does not require or interact with external software or services.
- The system requires a relatively low level of computing power. However, since it is built using Unity 3D, a dedicated graphics card is recommended for optimal performance.


### Operating:

- The application is designed to run continuously for periods of 2-3 hours.
- Frequent usage is expected.
- It is intended for a single user.
- No specialized knowledge is required for usage.

### Development:

- Written in C# using the Unity game engine.
- Built with Unity's custom runtime environment.
- Follows Object-Oriented Programming (OOP) principles.
- Clean Code standards are applied.
- Unit testing is performed during development.
- Version control is managed using GitLab.
- Comprehensive documentation is provided.