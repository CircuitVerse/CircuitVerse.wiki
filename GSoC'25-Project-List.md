# CircuitVerse GSoC 2025 Project Ideas [WIP]

Welcome to the CircuitVerse Google Summer of Code projects page! We encourage candidates to propose their own project ideas as well.

## Important Links
- Join our [Slack Channel](https://circuitverse.org/slack) for updates
- Use our [Proposal Template](https://docs.google.com/document/d/1oeYPAuqWxeC79d-R5I9uFJywQJv4ooO4obF4pwifyTY/edit?usp=sharing) (Google Docs recommended)
- Project idea discussions: [GitHub Discussions](https://github.com/orgs/CircuitVerse/discussions/5388)

## Project 1: Circuit Management & Performance Enhancement
**Duration:** 175 hours  
**Difficulty:** Medium  
**Technologies:** Ruby on Rails, JavaScript

This project focuses on improving CircuitVerse's core platform functionality through better organization and performance optimization.

### Key Objectives
1. Organization Improvements
   - Implement folder structure for subcircuits
   - Create circuits with group visibility, ie the circuit should not be public, but accessible to all the group members
   - ~~Create "My Circuits" section in circuit elements panel with drag-and-drop functionality~~
   - ~~Enable circuit importing via CircuitVerse shareable links~~

2. Performance Enhancements
   - ~~Implement web workers for improved performance on large circuits~~
   - Optimize Rails N+1 queries using the bullet gem
   - Add circuits explore page with search capabilities

3. Platform Features
   - Ability to switch locale from home page
   - Add leader board for weekly contest

Possible Mentors: [Vedant Jain](https://github.com/vedant-jain03) [Vaibhav Upreti](https://github.com/VaibhavUpreti) [Smriti Garg](https://github.com/smritigarg)


Learning path

- https://www.theodinproject.com/paths/full-stack-ruby-on-rails/courses/ruby-on-rails
- https://pragmaticstudio.com/rails
 

## Project 2:  Desktop Application & Vue Frontend updates

**Duration:** 175 hours  
**Difficulty:** Medium  
**Technologies:** VueJS, Ruby on Rails, TypeScript, JavaScript

This project focuses on modernizing the CircuitVerse simulator codebase by integrating a desktop application and improving various components.

### Key Objectives
-  Develop the desktop application using Tauri for efficient and lightweight performance.
-  Set up an automated release pipeline for seamless deployment.
-  Convert all web-based components into reusable, platform-agnostic components for both desktop and web
-  Optimize performance for desktop environments, ensuring efficient resource usage and responsiveness.
-  Implement a robust update mechanism for delivering future patches and improvements.
- Create comprehensive test cases using the existing Vitest setup, including end-to-end, integration, and unit tests
#### Technical Migration
   - Convert the remaining JavaScript codebase to TypeScript
   - Remove the remaining jQuery and refactor the logic using Vue's reactivity system

#### Component Fixes
   - Fix Verilog module issues
   - Fix layout element rendering problems



 Sync the simulator changes from [CircuitVerse main repo](https://github.com/CircuitVerse/CircuitVerse) to vue simulator repo


#### TestBench Improvements
   - Enhance the user experience with a more intuitive interface and interactions.
   - Expand support to seamlessly cover all output components.
   - Implement robust error handling for better stability and reliability.

#### Possible Mentors [Vedant Jain](https://github.com/vedant-jain03) [Aryann Dwivedi](https://github.com/aryanndwi123) [Niladri Adhikary](https://github.com/niladrix719)

## Project 3: Platform Evolution
**Duration:** 175 hours  
**Difficulty:** Easy  
**Technologies:** HTML, CSS, JavaScript, Figma, Ruby on Rails

Focus on improving user experience and modernizing the platform's technical architecture.

### Key Objectives
1. UI/UX Improvements
   - Enhance practice session with question ratings
   - Improve email verification flow

2. Technical Upgrades
   - Add hot reloading to Rails app
   - Migrate all UI elements to ViewComponents
   - Implement StimulusJS and Hotwire
   - Enhance responsive design

#### Possible Mentors [Aman Asrani](https://github.com/Asrani-Aman) [Siddhant-K-code](https://github.com/Siddhant-K-code) [Siddharth Asthana](https://github.com/edith007) [Yashika Jotwani](https://github.com/yashikajotwani12)

## Project 4: Assignment Suite Enhancement
**Duration:** 175 hours  
**Difficulty:** Easy  
**Technologies:** Ruby on Rails, JavaScript

Improve the classroom and assignment management features of CircuitVerse.

### Key Objectives
1. Classroom Management
   - Implement multi-level classroom structure
   - Allow students to form subgroups for collaborative learning and projects.
   - Create assignment management for individuals and groups

2. Assignment Features
   - Add an option for pre-built circuit submissions with testcases 
   - Integrate practice session (auto-verification)
   - Improve assignment submission workflow
   - Enhance Canvas LMS integration

#### Possible Mentors [Aman Asrani](https://github.com/Asrani-Aman) [Siddhant-K-code](https://github.com/Siddhant-K-code) [Siddharth Asthana](https://github.com/edith007) [Yashika Jotwani](https://github.com/yashikajotwani12)

## Project 5: Enhanced Verilog Support & Stability
**Duration:** 175 hours  
**Difficulty:** Hard 
**Technologies:** JavaScript, Canvas

Focus on improving the core simulator functionality and stability.

### Key Objectives

1. Verilog Enhancement
   -  Improve the user interface and experience for the Verilog module, making it more intuitive and user-friendly.
   - Ensure that when a user generates a circuit using the Verilog module, they can:
        - View all components of the generated circuit.
        - Edit the circuit as needed.
        - Test inputs and outputs seamlessly.

   - Add comprehensive documentation

2. General Enhancements
   - Implement play/pause functionality
   - Add full-screen view for Boolean Logic Table
   - Integrate Sentry for crash tracking

#### Possible mentors: [Vedant Jain](https://github.com/vedant-jain03) [Niladri Adhikary](https://github.com/niladrix719)

## Project 6: Open Hardware Component Library
**Duration:** 90 hours 
 
**Difficulty:** Hard

**Technologies:** JavaScript, Rails

### Key Objectives
- Expand digital component library (shift registers, sensors, counters, etc.)
- Enable serial device connectivity for hardware integration

#### Possible Mentors [Smriti Garg](https://github.com/smritigarg)

## Project 7: Flutter upgrade
**Duration:** 90 hours

**Difficulty:** Easy

**Technologies:** Dart, JavaScript

### Key Objectives
- Make the app compatiable with latest version of flutter
- Implement circuit embedding on mobile app


## Propose Your Own Idea
We welcome innovative ideas! Your proposal should include:
1. Brief description of the concept
2. Visual aids (wireframes, mockups, screenshots)
3. Target beneficiaries
4. Detailed implementation plan

Please discuss your idea with mentors before submitting a proposal.