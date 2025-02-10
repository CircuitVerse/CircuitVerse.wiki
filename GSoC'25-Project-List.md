Welcome to the projects page. We encourage candidates to come up with their own project idea.

Join our [Slack Channel](https://circuitverse.org/slack) and stay tuned for updates. 

Use our [Template](https://docs.google.com/document/d/1oeYPAuqWxeC79d-R5I9uFJywQJv4ooO4obF4pwifyTY/edit?usp=sharing) for the proposal. We recommend the use of google docs for the proposal. 


# Idea List

Projects discussion link:  
[https://github.com/orgs/CircuitVerse/discussions/5388](https://github.com/orgs/CircuitVerse/discussions/5388)

## 1. Simplifying Circuit Management and increasing performance
**Technologies:** Ruby on Rails, Javascript  
**Duration: 175 hrs**  
**Difficulty:** Medium 

Brief Idea: 

The project aims to enhance the core platform of CircuitVerse by improving circuits organization, performance, and accessibility. The key goals include implementing structured project organization features, optimizing search and discovery, improving circuit performance with web workers, and resolving performance bottlenecks.

The goals for the project are \-

* Add a feature that allows users to create folders for subcircuits to better organize circuits with multiple subcircuits.  
* Add a section “My Circuits”  in circuit Elements panel, in which user has an option to import his circuits in this My Circuit section and then can directly drag and drop this in the current project  as an subCircuit  
* Enable importing a forked circuit as a subcircuit into a project using a CircuitVerse shareable link that transfers project data.  
* Introduce web workers to increase performance of bigger circuits. [https://developer.mozilla.org/en-US/docs/Web/API/Web\_Workers\_API/Using\_web\_workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers)   
* Enhance circuit searchability by introducing a search page with options like a grid view for popular, most-starred circuits, and tag-based searches, helping users navigate through over 1 million circuits on CircuitVerse.  
* Improvised CircuitVerse Language Support:- Create an UI interface for the User who are unfamiliar with coding and can contribute to the CircuitVerseLanguage Support. Currently, CircuitVerse can be translated into 5 different languages.  This solution will allow users to easily add or modify translations through a user-friendly interface, eliminating the need for technical expertise.  
* Automate the creation of weekly contests in the contest feature. Add a leaderboard to track and display participant rankings.  
* Integrate the [https://github.com/flyerhzm/bullet](https://github.com/flyerhzm/bullet) bullet gem to identify and optimize rails N+1 queries.

**Possible Mentors:** 

**2\. VueJS & TypeScript Migration for CircuitVerse Simulator**  
**Scope:**  Simulator  
**Technologies:** VueJS, Ruby on Rails, Typescript, JavaScript, Simulation  
**Duration: 175 hrs**  
**Difficulty:** Medium 

Brief Idea:   
The project aims to migrate the javascript code in the Vuejs CircuitVerse simulator to typescript  and complete its conversion. The key goals include, removing jQuery code, improving type safety by migrating javascript code to TypeScript, and fixing existing bugs in the circuit component.

The goals for the project are \-

* Integrate APIs to connect the Vue.js-based CircuitVerse simulator with the Rails backend.  
* Migrate the codebase to TypeScript and eliminate jQuery dependencies.  
* Address issues faced by users in the following circuit components \-   
- **Verilog Module**: Importing a Verilog module as a subcircuit doesn't work correctly.  
- **Layout Element**: Fix issues with images and labels not rendering correctly within the layout components, improving UI consistency and reliability.  
* Integrate the CircuitVerse simulator with Tauri to create a native desktop application, enabling offline use while maintaining all core features and ensuring a consistent experience across platforms.  
* Conduct thorough testing of all components and resolve any identified bugs.  
* Utilize the existing **Vitest setup** to create thorough test cases for the Vue simulator, including:  
  * **End-to-End (E2E) Testing**: Test the entire flow of the simulator from start to finish to ensure that all features work as expected when interacting with the backend and user interface.  
  * **Integration Testing**: Test the interaction between the simulator components and the Rails backend to confirm that data flows correctly and the integration is seamless.  
  * **Unit Testing**: Develop unit tests for individual components to check for correctness, ensuring that each part of the simulator functions as intended in isolation.

Possible Mentors: 

**3\. CircuitVerse Platform Evolution**  
**Technologies:** HTML, CSS, JavaScript, Figma, Ruby on Rails, UX Design  
**Duration: 175 hrs**  
**Difficulty:** Easy 

Brief Idea: CircuitVerse  aims to revolutionize how students learn and practice digital circuit design. Through modern UI/UX improvements and interactive features like question ratings and dark mode, we're creating a more engaging learning environment. The project focuses on enhancing user experience with faster load times, responsive design, and intuitive navigation. By upgrading the technical architecture with Bootstrap v5, ViewComponents, and StimulusJS/Hotwire integration, we ensure a stable and scalable platform that adapts to today's learning needs. The goal is simple: make circuit design education more accessible, enjoyable, and effective for everyone.

The goals for the project are \-

* Enhancing the User Interface and User Experience for CircuitVerse, with a focus on the Practice Session module, Language Support, and other essential features. This includes refining the design, improving usability, and ensuring a seamless and intuitive experience for users across the platform.  
* Improve the CircuitVerse practice session by allowing users to rate questions after solving them and provide feedback on clarity, difficulty, and engagement.  
* Address and resolve any UI discrepancies and layout issues that arose after upgrading to **Bootstrap v5** on CircuitVerse website.

* Enhance the User Experience for the Email Verification:  
  * Add a dismissible banner on the login page for unconfirmed users with the message: "Waiting for a confirmation email? Click here to resend."  
  * Explore additional improvements, such as adding a visual indicator to show the status of email delivery, and offering a support contact link for users who experience issues with verification.  
* Implement a dark mode feature and make the project card more descriptive.  
* Add hot reloading to the rails app. [https://github.com/kirillplatonov/hotwire-livereload](https://github.com/kirillplatonov/hotwire-livereload)   
* Migrate reusable components from the codebase to ViewComponents for modularity. [https://viewcomponent.org/](https://viewcomponent.org/)   
* Implement StimulusJS and Hotwire to enhance the responsiveness and interactivity of CircuitVerse’s UI components.


  
Possible Mentors: 

**4\. CircuitVerse Assignment Suite Enhancement and Collaboration Features**  
**Scope:**  Rails core  
**Technologies:** Ruby on Rails, Javascript  
**Duration: 175 hrs**  
**Difficulty:** Easy 

Brief Idea: 

The project aims to improve assignment management by enabling classroom groups, student collaboration, and mentor-driven assignments with pre-built circuits and auto-verification. It also simplifies submission, enhances the simulator with assignment details, and improves documentation.

The goals for the project are \-

* Implement multi-level classroom structure allowing teachers to create and manage multiple classes with student subgroups for collaboration.  
* Have subgroups of individual students within the classroom group. These subgroups of students can collaborate with each other.  
* Introduce ability to add assignments for each student or each subgroup of students within the group.  
* Allow primary mentor and mentors to submit a pre-built circuit as part of assignment.The student will be able to modify that circuit and submit it to satisfy the assignment deliverables.  
* Integrate the CircuitVerse Practise session autoverification with Assignment Suite through which Mentors can add test cases while posting the assignment.  
* Simplify the assignment submission flow for ease of use of teachers.  
* In the simulator for assignments, add details of the assignment that is currently being solved by the user.  
* Fix and optimize existing Canvas LMS integration to resolve synchronization issues, improve reliability, and enhance the overall stability of grade and assignment management features.  
* Document the new assignment flow in the CircuitVerse docs for ease of use.

Possible Mentors:

**5\. CircuitVerse Simulator Stability Improvements**  
**Technologies:** Javascript, Canvas  
**Duration:  175 hrs**  
**Difficulty:** Medium 

Brief Idea:  
The project is a comprehensive initiative to strengthen the core simulator functionality, improve testing capabilities, and enhance the overall stability of the CircuitVerse platform. This project focuses on optimizing the digital logic simulation experience through improved error tracking, enhanced testing tools, and better Verilog integration.

The goals for the project are \-

* Improving the TestBench  
  * Make the user experience better  
  * Extend TestBench support to all output components like LEDs,  etc.  
  * Testbench Validation sometimes fails unnecessarily.  
  * Implement more robust error handling and auto fixing the issues.  
* Integrate Sentry to track and diagnose simulator crashes, performance bottlenecks, and runtime exceptions.  
* Scope of Improvement in Verilog Module  
  * You can refer to the tool [http://digitaljs.tilk.eu/](http://digitaljs.tilk.eu/)   
  * Make the UI and UX more better (include a button of run Verilog code so that user can shift to Simulator and see the output)  
  * When a circuit is generated from a Verilog module in CircuitVerse, the input/output pins are not visible or accessible in the interface. This prevents users from connecting other circuit elements to these Verilog-generated components, limiting their ability to integrate these modules into larger circuit designs  
* Adding Proper Documentation/Video Tutorial for using TestBench and Verilog Module  
* Introduce play and pause functionality to the simulator to allow users to control the simulation, stopping it during the building and designing process when it is not needed, eg: clock signal which keeps the simulator running all the time, even when the user does not need it.  
* Investigate and resolve issues such as:  
  * Add Full-Screen View for the Boolean Logic Table  
  * Resolve spacing error in the Boolean Logic Table

Possible Mentors: 

**6\. Open Hardware Component Library (Digital-Only)**

**Scope:**  Components  
**Technologies:** Javascript, Rails  
**Duration:  90 hours (First Small Projects)**  
**Difficulty:** Small 

Brief Idea:   
Expand CircuitVerse’s built-in library with common digital components (shift registers, digital sensors, counters, digital I/O expanders, etc.).

The goals for the project are \-

* Expand CircuitVerse Built in Library by adding more digital components  
* Allow sending data from real hardware circuits by connecting to serial devices like Arduino,ESP etc for the transmission of circuit data from a physical project to the simulator.

\=\> need some mentors, ask from professors  
Possible Mentors: 

**7\. Mobile App Development**  
**Scope:**  Mobile app  
**Technologies:** Dart, Javascript  
**Duration:  175 hrs**  
**Difficulty:** Medium 

Brief Idea:

The goals for the project are \-

* The app is removed from the playStore, so have to fix all the issues and make a fresh build such that all the features will work perfectly  
* Improve the UI and UX of the current App  
* Need the ios app too

Possible Mentors: 


---

## Your Idea! 

Have an innovative feature or improvement in mind and want to implement it? We welcome your ideas for CircuitVerse. Your proposal will need to have the following details 

1. A brief description of the idea. 
1. Wireframes, images, screenshots etc which can illustrate your idea better. 
1. Who will this project primarily benefit? 
1. Implementation details -  methodology, algorithm etc 

It is recommended that you discuss your idea with one of the mentors before sending in your proposal. 

