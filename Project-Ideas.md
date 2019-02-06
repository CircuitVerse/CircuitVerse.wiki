
These are view project ideas contributors can work on

# Project 1 - Subcircuit Layout 

## Brief Explanation: 
SubCircuits are used in CircuitVerse to reuse circuits. Currently, the user can only chose the position of inputs, outputs and the dimension of the subcircuit. While this is more than sufficient for most users, advanced users require more flexibility. The following features are to be implemented

   * Selectively choose LEDs (DigitalLed, RGB Led, Analog Led) and position them on the subcircuit
   * Selectively choose Buttons, Steppers and position them correctly
   * Clock to be externally connected (Currently the clock is internal)
   * Custom text elements

**Further Reading** : 
* [Layout.js - LayoutMode user interface and datastructure code](https://github.com/CircuitVerse/CircuitVerse/blob/master/public/js/layout.js) 
* [Subcircuit.js - Subcircuit rendering code](https://github.com/CircuitVerse/CircuitVerse/blob/master/public/js/subcircuit.js) 
* [Subcircuit Layout Upgrade](https://github.com/CircuitVerse/CircuitVerse/issues/48)
* [Subcircuit Surface LEDs](https://github.com/CircuitVerse/CircuitVerse/issues/36)

## Expected results
   * Design and implementation of the data structure which can maintain state information of the above structure
   * Backward compatibility - Old circuits with old data structure to automatically convert to newer data structure
   * Subcircuit rendering - Correctly render the subcircuit as per the design. 
   * User Interface - The layout mode where the subcircuit design can be configured. 

**Knowledge Prerequisites:** JavaScript, DataStructures, HTML5 Canvas Rendering

**Mentor:** [Satvik Ramaprasad](http://github.com/satu0king/)

# Project 2 - Mobile App

## Brief Explanation: 
CircuitVerse's core simulator code is built in Javascript with the goal that the simulator should run anywhere on any device without need for installing any software. While the core code is mobile compatible, the user interface is not touch compatible yet. 

## Expected results
   * Refactor code to be touch compatible  
   * API end points for mobile app
   * Develop React Native android and iOS app
 
**Knowledge Prerequisites:** JavaScript, Rails, React Native

**Mentor:** [Vikas Yadav](http://github.com/vik-y/)

# Project 3 - Testbench 

## Brief Explanation: 
Circuit designers need a way to test the correctness of their circuits once they create them. This is crucial to ensure that the circuit is as per specification. This ensures reusability and generalisability of circuits.

Features to be implemented are:
* Testbench creator suite 
  * Test cases by truth-table
  * Timing specification
  * Other test configurations 
* Create, share test benches similar to projects
* Integrate test benches with the simulator 
* Run tests within the simulator and generate correctness report
* Testbench - assignment integration

**Knowledge Prerequisites:** JavaScript, Rails, Digital Logic Design, Testing

## Expected results
   * TestBench Suite
   * Testbench - simulator integration
   * Test report generator
 
**Mentor:** [Satvik Ramaprasad](http://github.com/satu0king/)




1. Test Bench 
1. Miscellaneous Features
   * Autosave and crash recovery (#34)
   * Fix issues with combinational analysis 
   * Improve graph plotting
   * Subcircuit reordering (#84)
1. Online Interactive Book 
   * Create informative material for digital logic design 
   * Design interactive circuits 
   * Aim is to provide create a DIY digital logic design E-book

## Backend/Platform based projects
1. Test suite 
   * Backend testing
1. Assignment features 
   * Grading
   * Ability to restrict features for assignments
   * Testbench integration 
1. Miscellaneous Features
   * Search engine - projects, users 
   * Featured/Trending projects (#6)
   * Weekly challenges 
1. Powerpoint Plugin (#1)
   * Embed live circuits in powerpoint