# GSoC'20 Project List

Welcome to the projects page. We encourage candidates to come up with their own project idea. We want candidates to note that details of project 5 are in the CircuitVerseDocs repository. 

Join our [Mailing List](https://circuitverse.us20.list-manage.com/subscribe?u=89207abda49deef3ba56f1411&id=29473194d6) and stay tuned for updates. 

Use our [Template](https://docs.google.com/document/d/1oeYPAuqWxeC79d-R5I9uFJywQJv4ooO4obF4pwifyTY/edit?usp=sharing) for the proposal. We recommend the use of google docs for the proposal. 

## Project 1 - Testbench 

**Difficulty:** Hard

### Brief Explanation: 
Circuit designers need a way to test the correctness of their circuits once they create them. This is crucial to ensure that the circuit is as per specification. This ensures reusability and generalizability of circuits. The way we propose to achieve this in CircuitVerse is to develop a tool in which the user can provide the specification of the circuit (by giving test cases) and then have an integration with the simulator to run the test cases and generate a report for the same.

Features to be implemented are:
* Testbench creator suite 
  * Test cases by truth-table
  * Timing specification
  * Other test configurations 
* Create, share test benches similar to projects
* Integrate test benches with the simulator 
* Run tests within the simulator and generate correctness report
* Testbench - assignment integration

### Expected results
   * TestBench Suite
   * Testbench - simulator integration
   * Test report generator

**Knowledge/Skills Involved:** JavaScript, Rails, Digital Logic Design, Testing

**Mentor:** [Satvik Ramaprasad](http://github.com/satu0king/)

* [Simulator Overview](https://github.com/CircuitVerse/CircuitVerse/wiki/Simulator-Working-Overview)

## Project 2 - Desktop App

**Difficulty:** Medium 

### Brief Explanation: 
Currently, CircuitVerse works online and requires an internet connection. An offline desktop application built with electron can help increase accessibility to users. Further, the simulator can be designed to work as a PWA (Progressive Web App).

### Expected results
* Refactoring of code
* Electron App
* Simulator as a PWA

**Knowledge/Skills Involved:** Progressive Web App, Electron, Javascript

**Mentor:** [Gaurav Koley](https://github.com/arkokoley)

## Project 3 - Mobile App

**Difficulty:** Medium 

### Brief Explanation: 
As CircuitVerse grows as a community, the needs of the community evolve. As a result, new features need to be developed to meet community requirements. One section of the community includes teachers who use the platform in their class. Another section of the community includes hobbyists who use the platform to have fun and exchange knowledge with others. This project involves implementing some of the features requested by them. 

### Some possible results
* Assignment features - Teachers use the platform for assignments, they would like to have options for restricting the use of certain elements
   * Grading
   * Disable copy/paste in an assignment
   * Restrict usage of circuit elements
* Featured/Trending projects - Users would like to know what are the currently trending popular works.
   * Automatic detection of trending circuits
   * Editor picks
* Powerpoint Plugin - Teachers who use the platform to explain logic design in class would prefer to not leave their powerpoint presentation. Since CircuitVerse uses JavaScript, a powerpoint plugin can be developed that the teacher can use to embed live circuits right within the presentation.

**Further Reading** : 
* [Featured Circuits](https://github.com/CircuitVerse/CircuitVerse/issues/6)
* [Powerpoint Plugin](https://github.com/CircuitVerse/CircuitVerse/issues/1)

**Knowledge/Skills Involved:** Rails, Javascript

**Mentors:** [Gaurav Koley](https://github.com/arkokoley), [Vikas Yadav](https://github.com/vik-y)

## Project 5 - Online Interactive Book

**Difficulty:** Easy 

### Brief Explanation: 

**IMPORTANT GSoC**- Read Details at https://github.com/CircuitVerse/CircuitVerseDocs/wiki/Interactive-Book

With advances in technology, we no longer need to go to a physical classroom to learn. CircuitVerse aims to provide a virtual classroom environment where one can self learn digital logic design. One of the initiatives that we would like to undertake is to create an online interactive guide for digital logic design. This means that the user can try out the circuits right from within the book to give the user a more interactive experience. 

Currently, we have an interactive guide to CircuitVerse. Check out [CircuitVerse Docs](https://docs.circuitverse.org/) to know more. 

### Expected results
   * Create informative material for digital logic design 
   * Design interactive circuits 
   * DIY digital logic design E-book

**Knowledge/Skills Involved:** Digital Logic Design, HTML5

**Mentor:** [Satvik Ramaprasad](http://github.com/satu0king/)

## Your Idea! 

Have an innovative feature or improvement in mind and want to implement it? We welcome your ideas for CircuitVerse. Your proposal will need to have the following details 

1. A brief description of the idea. 
1. Wireframes, images, screenshots etc which can illustrate your idea better. 
1. Who will this project primarily benefit? 
1. Implementation details -  methodology, algorithm etc 

It is recommended that you discuss your idea with one of the mentors before sending in your proposal. 




