# CircuitVerse GSoC 2025 Project Ideas 

This document presents the project ideas for CircuitVerse’s participation in Google Summer of Code (GSoC) 2025. CircuitVerse is an open-source platform dedicated to digital logic education, and we invite motivated candidates to contribute to its development. The following projects aim to enhance functionality, performance, and user experience. Candidates are also encouraged to submit original proposals aligned with the platform’s objectives.

Many of the ideas on this list could be over scoped, it is it give flexibility for candidates to propose ideas based on this. Final set of deliverable will be decided based on the discussion between the mentors and candidates to ensure better use of time. 

## Essential Information
- **Community Engagement:** Participate in discussions and receive updates via our [Slack Channel](https://circuitverse.org/slack).  
- **Proposal Submission:** Utilize the [Proposal Template](https://docs.google.com/document/d/1oeYPAuqWxeC79d-R5I9uFJywQJv4ooO4obF4pwifyTY/edit?usp=sharing) (Google Docs recommended).  
- **Project Discussions:** Collaborate and refine ideas on [GitHub Discussions](https://github.com/orgs/CircuitVerse/discussions/5388).  

---

## Project 1: Circuit Management & Performance Enhancement
**Duration:** 175 hours  
**Difficulty:** Medium  
**Technologies:** Ruby on Rails, JavaScript  

This project focuses on refining the organizational structure and performance of the CircuitVerse platform. The objective is to enhance user efficiency by introducing a systematic approach to circuit management and optimizing backend operations. Participants will implement a folder-based system for subcircuits, enabling users to categorize their work effectively. Additionally, the project includes developing a feature for circuits with group-specific visibility, ensuring accessibility within designated teams while maintaining privacy. Performance improvements will involve optimizing Ruby on Rails N+1 queries. The scope also extends to creating a comprehensive circuits explore page with search functionality, integrating a leaderboard for weekly contests, and enabling locale switching from the homepage to improve accessibility.

**Learning Path:**  
- Acquire proficiency in Ruby on Rails through [The Odin Project’s Full-Stack Ruby on Rails Course](https://www.theodinproject.com/paths/full-stack-ruby-on-rails/courses/ruby-on-rails), covering foundational and advanced concepts.  
- Enhance Rails expertise with [Pragmatic Studio’s Rails Course](https://pragmaticstudio.com/rails) for structured, practical training.  
- Develop JavaScript skills using [JavaScript.info](https://javascript.info/) to support frontend enhancements.  

**Possible Mentors:**  [Vaibhav Upreti](https://github.com/VaibhavUpreti), [Smriti Garg](https://github.com/smritigarg)  

---

## Project 2: Desktop Application & Vue Frontend Updates
**Duration:** 175 hours  
**Difficulty:** Medium  
**Technologies:** VueJS, Ruby on Rails, TypeScript, JavaScript  

This project aims to extend CircuitVerse’s reach by improving our lightweight desktop application using Tauri, ensuring efficient performance across operating systems, and establishing an automated release pipeline for streamlined deployment. Participants will refactor web-based components into reusable, platform-agnostic units suitable for both web and desktop environments, optimizing resource usage for desktop contexts. A reliable update mechanism will be implemented to deliver future improvements seamlessly. The project also entails modernizing the frontend by converting the JavaScript codebase to TypeScript, replacing jQuery with Vue’s reactivity system, and addressing issues in the Verilog module and layout rendering. Enhancements to the TestBench will improve usability and output compatibility, supported by thorough testing with Vitest. Synchronization with the main CircuitVerse repository will ensure consistency across platforms.

**Learning Path:**  
- Gain expertise in VueJS via the [Vue.js Official Guide](https://vuejs.org/guide/introduction.html) for reactive frontend development.  
- Study TypeScript fundamentals at [TypeScript Documentation](https://www.typescriptlang.org/docs/) to facilitate codebase migration.  
- Learn Tauri application development through its [Official Docs](https://tauri.app/v1/guides/).  
- Prepare for testing with [Vitest Documentation](https://vitest.dev/guide/) covering unit, integration, and end-to-end tests.  

**Possible Mentors:** [Vedant Jain](https://github.com/vedant-jain03), [Aryann Dwivedi](https://github.com/aryanndwi123), [Niladri Adhikary](https://github.com/niladrix719)  

---

## Project 3: Migrate to View Components & Improve Search Experience
**Duration:** 175 hours  
**Difficulty:** Easy  
**Technologies:** HTML, CSS, JavaScript, Figma, Ruby on Rails  

This project focuses on modernizing CircuitVerse’s technical foundation and enhancing the user experience. Participants will migrate UI elements to ViewComponents for better maintainability and scalability. Responsive design principles will be applied to ensure compatibility across devices. Candidates will also utilize Figma to design and implement UI improvements while refactoring CSS to reduce redundancy and effectively use grid and flexbox with Bootstrap utility classes.

Additionally, the project includes an initiative to improve the search experience within CircuitVerse. This will involve analyzing existing search functionality, optimizing query performance, and enhancing the UI/UX to make search results more intuitive and accessible. This also includes making circuit verse platform UI compatible with RTL languages

**Learning Path:**  
- Build foundational skills in HTML, CSS, and JavaScript with [FreeCodeCamp’s Responsive Web Design](https://www.freecodecamp.org/learn/responsive-web-design/).  
- Learn UI/UX design with Figma through [Figma’s Official Tutorials](https://www.figma.com/resources/learn-design/).  
- Study Rails ViewComponents at [ViewComponent Docs](https://viewcomponent.org/) and Hotwire via [Hotwire Docs](https://hotwired.dev/).  

**Possible Mentors:** [Aman Asrani](https://github.com/Asrani-Aman), [Siddhant-K-code](https://github.com/Siddhant-K-code)

---

## Project 4: Assignment Suite Enhancement
**Duration:** 175 hours  
**Difficulty:** Easy  
**Technologies:** Ruby on Rails, JavaScript  

This project seeks to advance CircuitVerse’s educational tools by enhancing classroom and assignment management capabilities. The scope includes developing a multi-level classroom structure, allowing students to form subgroups for collaborative projects, and creating a flexible assignment management system for both individual and group submissions. Participants will introduce features such as pre-built circuit submissions with integrated test cases, incorporate auto-verification from practice sessions, and refine the assignment submission process for efficiency. Integration with Canvas LMS will be improved to strengthen CircuitVerse’s utility in academic settings, supporting educators and students with robust, user-friendly tools.

**Learning Path:**  
- Develop Rails proficiency with [The Odin Project’s Ruby on Rails Course](https://www.theodinproject.com/paths/full-stack-ruby-on-rails/courses/ruby-on-rails).  
- Enhance JavaScript knowledge at [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) for dynamic functionality.  
- Review Canvas LMS integration through its [Developer Docs](https://canvas.instructure.com/doc/api/).  
- Learning tools interoperability (LTI)[https://en.wikipedia.org/wiki/Learning_Tools_Interoperability] 

**Possible Mentors:** [Aman Asrani](https://github.com/Asrani-Aman), [Siddharth Asthana](https://github.com/edith007), [Yashika Jotwani](https://github.com/yashikajotwani12)  

---

## Project 5: Enhanced Verilog Support & Stability
**Duration:** 175 hours  
**Difficulty:** Hard  
**Technologies:** JavaScript, Canvas  

This project targets the enhancement of CircuitVerse’s Verilog module and overall simulator stability. The goal is to refine the Verilog interface, making it more intuitive and enabling users to generate, view, edit, and test circuits comprehensively. Detailed documentation will accompany these improvements to assist users. Additional enhancements include adding play/pause functionality to simulations, implementing a full-screen view for the Boolean Logic Table This project requires a strong focus on technical precision to strengthen a critical component of the platform.

**Learning Path:**  
- Master JavaScript for simulation logic with [Eloquent JavaScript](https://eloquentjavascript.net/).  
- Learn Canvas rendering techniques at [MDN Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial).  


**Possible Mentors:** [Vedant Jain](https://github.com/vedant-jain03), [Niladri Adhikary](https://github.com/niladrix719), [Josh Varga](https://github.com/JoshVarga)

---

## Project 6: Open Hardware Component Library
**Duration:** 90 hours  
**Difficulty:** Hard  
**Technologies:** JavaScript, Ruby on Rails  

This project aims to expand CircuitVerse’s digital component library and introduce hardware integration capabilities. Participants will enrich the platform by adding components such as shift registers, sensors, and counters, broadening its appeal to hardware-focused users. The initiative also involves enabling serial device connectivity to facilitate interaction with physical hardware. Though shorter in duration, this project demands a high level of technical skill and innovation to advance CircuitVerse’s utility in hardware education.

**Learning Path:**  
- Strengthen Rails knowledge with [Rails Guides](https://guides.rubyonrails.org/).  
- Study hardware integration concepts via [Arduino Tutorials](https://www.arduino.cc/en/Tutorial/HomePage).  
- Deepen JavaScript proficiency at [You Don’t Know JS](https://github.com/getify/You-Dont-Know-JS).  
- [Simulator Overview](https://github.com/CircuitVerse/CircuitVerse/wiki/Simulator-Overview). 

**Possible Mentors:** [Smriti Garg](https://github.com/smritigarg) [Aman Asrani](https://github.com/Asrani-Aman)

---

## Project 7: Flutter Upgrade
**Duration:** 90 hours  
**Difficulty:** Easy  
**Technologies:** Dart, JavaScript  

This project focuses on updating the CircuitVerse mobile application to ensure compatibility with the latest Flutter framework. Participants will upgrade the app to the current Flutter version, optimizing its performance, and implement circuit embedding functionality to enhance mobile usability. This concise project offers an opportunity to contribute to the platform’s mobile presence with a focus on modern development practices.

**Learning Path:**  
- Learn Flutter development at [Flutter Official Docs](https://flutter.dev/docs).  
- Study Dart essentials with the [Dart Language Tour](https://dart.dev/guides/language/language-tour).  
- Review JavaScript fundamentals at [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide).  

**Possible Mentors:** [Aboobacker MK](https://github.com/tachyons).[Hardik Sachdeva](https://github.com/hardik17771)  

---

## Propose Your Own Project Idea
Candidates are encouraged to submit original project proposals. Submissions should include:  
1. A clear description of the proposed concept and the problem it addresses.  
2. Supporting visual materials, such as wireframes, mockups, or screenshots.  
3. Identification of the intended beneficiaries (e.g., students, educators, or hardware users).  
4. A detailed implementation plan outlining the approach and timeline.  

Prior to submission, candidates should consult with mentors on [Slack](https://circuitverse.org/slack) or [GitHub Discussions](https://github.com/orgs/CircuitVerse/discussions/5388) to refine their proposals.

---

## Conclusion
The projects outlined above provide a foundation for meaningful contributions to CircuitVerse during GSoC 2025. Each initiative offers opportunities for skill development and collaboration within an open-source community dedicated to advancing digital logic education. Candidates may select a listed project or propose a unique idea, and we look forward to working together to enhance the platform’s capabilities.