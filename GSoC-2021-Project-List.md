# GSoC'21 Project List

Welcome to the projects page. We encourage candidates to come up with their own project idea.

Join our [Slack Channel](https://join.slack.com/t/circuitverse-team/shared_invite/enQtNjc4MzcyNDE5OTA3LTdjYTM5NjFiZWZlZGI2MmU1MmYzYzczNmZlZDg5MjYxYmQ4ODRjMjQxM2UyMWI5ODUzODQzMDU2ZDEzNjI4NmE) and stay tuned for updates. 

Use our [Template](https://docs.google.com/document/d/1oeYPAuqWxeC79d-R5I9uFJywQJv4ooO4obF4pwifyTY/edit?usp=sharing) for the proposal. We recommend the use of google docs for the proposal. 

# Project 1 - Testbench Project

**Difficulty:** Hard

### Brief Explanation: 
Circuit designers need a way to test the correctness of their circuits once they create them. This is crucial to ensure that the circuit is as per specification. This ensures reusability and generalizability of circuits. The way we propose to achieve this in CircuitVerse is to develop a tool in which the user can provide the specification of the circuit (by giving test cases) and then have an integration with the simulator to run the test cases and generate a report for the same. 

Features to be implemented are:
* Testbench creator suite 
  * Test cases by truth-table
  * Timing specification
  * Other test configurations 
* Backend System + Platform Integrations
  * Ability to reuse tests in multiple projects
  * Association of assignment and tests
  * Test Suite page (similar to project page)

### Expected results
   * TestBench creator suite (Primary)
   * Integrations with projects, assignments (Secondary)

For more details check this Issue linked below

**Knowledge/Skills Involved:** JavaScript, Rails, Digital Logic Design, Testing

**Mentor:** [Samiran Konwar](http://github.com/abstrekt/), [Satvik Ramaprasad](http://github.com/satu0king/)

* [Simulator Overview](https://github.com/CircuitVerse/CircuitVerse/wiki/Simulator-Working-Overview)
* [Project Issue](https://github.com/CircuitVerse/CircuitVerse/issues/2032)

# Project 2 - Simulator Version Control

**Difficulty:** Medium

### Brief Explanation: 
Over the years, CircuitVerse's simulator has gone through several changes. We do our best to ensure backward compatibility. However, sometimes that's not always easy or possible. Therefore, in order to be able to have the occasional breaking change, we need to have a system in place to toggle between simulator versions. A secondary goal is to provide a way for our users and developers to easily test the beta and experimental features.

### Expected results
  * Decouple simulator code from the backend 
  * Introduce version control in the simulator

**Knowledge/Skills Involved:** JavaScript, Rails, npm

**Mentor:** [Shubhankar Sharma](https://github.com/shubhankarsharma00), [Aboobacker MK](https://github.com/tachyons), [Satvik Ramaprasad](http://github.com/satu0king/)


# Project 3 - Internationalization (i18n)

**Difficulty:** Easy

### Brief Explanation: 
CircuitVerse's core vision is to make learning digital logic design accessible. The covid19 pandemic has proven how useful the platform has been in enabling teachers to take their classes online. 

However, our platform currently only supports English and we need to develop infrastructure to support multiple languages in order to be more accessible.

### Expected results
i18n support for:
  * Simulator  (Primary)
  * Platform (Primary)
  * Mobile app (Secondary)
  * User Documentation (Secondary)
  * Interactive Book (Secondary)

**Knowledge/Skills Involved:** Rails, Javascript

**Bonus:** Knowledge of at least one language (apart from English)

**Mentor:** [Nitish Aggarwal](https://github.com/Nitish145), [Aboobacker MK](https://github.com/tachyons)

# Project 4 - LMS Integration

**Difficulty:** Medium

### Brief Explanation:
We currently have a basic LMS within CircuitVerse to manage assignments. We have been getting a lot of requests for full-fledged LMS features. However, our core product is the simulator. Therefore, we need to build integrations with complete LMS in order to bridge the gap.

This is an experimental and open-ended project. The candidate is expected to do research on the possibilities of integrating with the different LMS. 

### Possible Features
* Single Sign-On (SSO) integration LMS
* Automatic group creation when CircuitVerse is associated with a course in LMS
* Assignment integration with LMS
* More possibilities! 

The work will require writing APIs for our backend and extensions/plugins for the respective LMS

### Expected results
LMS Integration for:
  * Moodle (open-source, widely adopted in universities)
  * Google classroom (widely adopted in schools)

**Knowledge/Skills Involved:** Rails

**Mentor:** [Satvik Ramaprasad](http://github.com/satu0king/), [Aboobacker MK](https://github.com/tachyons)

# Project 5 - Compatability for Touch Devices

**Difficulty:** Medium

### Brief Explanation:
CircuitVerse is currently supported only on desktop browsers. It can be used on a tablet device by attaching an external mouse. It cannot be used at all on a mobile device. We want to be more accessible and be supported on all mobile devices. 

Challenges involve writing touch handlers to execute wiring logic and other simulator actions. Other challenges involve redesigning the user interface to work well on small screens.

### Expected results
  * Touch Compatability
  * Redesign of UI for small screens

**Knowledge/Skills Involved:**  UX Design, HTML5, CSS, JQuery, Javascript

**Mentor:** [Samiran Konwar](http://github.com/abstrekt/), [Satvik Ramaprasad](http://github.com/satu0king/), Nitin

# Project 6 - FSM -> Circuit

TBD

Mentor - Satvik, Samiran

# Project 7 - Improve Platform Pages 

TBD - https://github.com/CircuitVerse/CircuitVerse/issues/2031

Mentor - Aayush, Nitin

# Project 8 - Assignment Restrictions 

TBD - https://github.com/CircuitVerse/CircuitVerse/issues/1892

Mentor - Aayush

# Project 9 - Platform Recommendation System

TBD 

# Project 10 - Integrate Interactive Book in Mobile App for easy learning

https://github.com/CircuitVerse/mobile-app/issues/25


## Your Idea! 

Have an innovative feature or improvement in mind and want to implement it? We welcome your ideas for CircuitVerse. Your proposal will need to have the following details 

1. A brief description of the idea. 
1. Wireframes, images, screenshots etc which can illustrate your idea better. 
1. Who will this project primarily benefit? 
1. Implementation details -  methodology, algorithm etc 

It is recommended that you discuss your idea with one of the mentors before sending in your proposal. 
