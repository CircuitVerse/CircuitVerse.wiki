# CircuitVerse GSoC 2025 Project Ideas [WIP]

Welcome to the CircuitVerse Google Summer of Code projects page! We encourage candidates to propose their own project ideas as well.

## Important Links
- Join our [Slack Channel](https://circuitverse.org/slack) for updates
- Use our [Proposal Template](https://docs.google.com/document/d/1oeYPAuqWxeC79d-R5I9uFJywQJv4ooO4obF4pwifyTY/edit?usp=sharing) (Google Docs recommended)
- Project discussions: [GitHub Discussions](https://github.com/orgs/CircuitVerse/discussions/5388)

## Project 1: Circuit Management & Performance Enhancement
**Duration:** 175 hours  
**Difficulty:** Medium  
**Technologies:** Ruby on Rails, JavaScript

This project focuses on improving CircuitVerse's core platform functionality through better organization and performance optimization.

### Key Objectives
1. Organization Improvements
   - Implement folder structure for subcircuits
   - Create "My Circuits" section in circuit elements panel with drag-and-drop functionality
   - Enable circuit importing via CircuitVerse shareable links

2. Performance Enhancements
   - Implement web workers for improved performance on large circuits
   - Optimize Rails N+1 queries using the bullet gem
   - Enhance circuit search capabilities with grid view and tag-based filtering

3. Platform Features
   - Create user-friendly interface for language support contributions
   - Automate weekly contest creation with leaderboard implementation

Possible Mentors: [Vedant Jain](https://github.com/vedant-jain03) [Vaibhav Upreti](https://github.com/VaibhavUpreti) [Smriti Garg](https://github.com/smritigarg) [Siddhant-K-code](https://github.com/Siddhant-K-code)

## Project 2: VueJS & TypeScript Migration
**Duration:** 175 hours  
**Difficulty:** Medium  
**Technologies:** VueJS, Ruby on Rails, TypeScript, JavaScript

This project involves modernizing the CircuitVerse simulator codebase through TypeScript migration and component improvements.

### Key Objectives
1. Technical Migration
   - Convert the remaining JavaScript codebase to TypeScript
   - Remove the remaining jQuery and refactor the logic using Vue's reactivity system

2. Component Fixes
   - Fix Verilog module issues
   - Fix layout element rendering problems
   - Create desktop application using Tauri

3. Testing Implementation
   - Develop comprehensive test suite using Vitest
   - Implement end-to-end, integration, and unit tests
   - Ensure cross-platform compatibility

4. Sync the simulator changes from [CircuitVerse main repo](https://github.com/CircuitVerse/CircuitVerse) to vue simulator repo

5. Find existing bugs and fix them (verify the bugs with [CircuitVerse legacy simulator](https://circuitverse.org/simulator))

6. TestBench Improvements
   - Enhance user experience
   - Extend support to all output components
   - Implement robust error handling

#### Possible Mentors [Vedant Jain](https://github.com/vedant-jain03) [Aryann Dwivedi](https://github.com/aryanndwi123) [Siddhant-K-code](https://github.com/Siddhant-K-code) [Niladri Adhikary](https://github.com/niladrix719)

## Project 3: Platform Evolution
**Duration:** 175 hours  
**Difficulty:** Easy  
**Technologies:** HTML, CSS, JavaScript, Figma, Ruby on Rails

Focus on improving user experience and modernizing the platform's technical architecture.

### Key Objectives
1. UI/UX Improvements
   - Implement dark mode
   - Enhance practice session with question ratings
   - Improve email verification flow
   - Address Bootstrap v5 layout issues

2. Technical Upgrades
   - Add hot reloading to Rails app
   - Migrate to ViewComponents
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

## Project 5: Simulator Stability
**Duration:** 175 hours  
**Difficulty:** Hard 
**Technologies:** JavaScript, Canvas

Focus on improving the core simulator functionality and stability.

### Key Objectives

1. Verilog Integration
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

#### Possible mentors: [Vedant Jain](https://github.com/vedant-jain03)

## Project 6: Open Hardware Component Library
**Duration:** 90 hours 
 
**Difficulty:** Hard

**Technologies:** JavaScript, Rails

### Key Objectives
- Expand digital component library (shift registers, sensors, counters, etc.)
- Enable serial device connectivity for hardware integration

#### Possible Mentors [Smriti Garg](https://github.com/smritigarg)

## Project 7: Mobile App Development
**Duration:** 90 hours

**Difficulty:** Easy

**Technologies:** Dart, JavaScript

### Key Objectives
- Rebuild and fix existing Android app
- Improve mobile UI/UX
- Develop iOS version

## Propose Your Own Idea
We welcome innovative ideas! Your proposal should include:
1. Brief description of the concept
2. Visual aids (wireframes, mockups, screenshots)
3. Target beneficiaries
4. Detailed implementation plan

Please discuss your idea with mentors before submitting a proposal.