## Introduction:
It is a analysis engine used by developers to automate security checks and security researchers for various analysis on the threats. This tool is developed by GitHub to automate security checks. 

### There are two main ways to use CodeQL analysis for code scanning:

* Add the CodeQL workflow to your repository. This uses the github/codeql-action to run the CodeQL CLI. For more information, see "Setting up code scanning for a repository."

* Run the CodeQL CLI directly in an external CI system and upload the results to GitHub. For more information, see "About CodeQL code scanning in your CI system ."


## Objective:


## Salient features of Application/Utility:

CodeQL treats code like data, allowing the security developer to find potential vulnerabilities in the code with greater confidence than traditional static analyzers.

CodeQL supports both compiled and interpreted languages, and can find vulnerabilities and errors in code that's written in the supported languages.
C/C++ , C#, GO, Java, JavaScript/TypeScript, Python

Easy for a person with OOP ideas to implement searches/scanning with the application codebase. 

## Expected Outcome:
Return the all code patterns based on analysis criteria. 
 
eg.
  import java (import javascript)
  from IfStmt ifStmt, Block block
  where
      block = ifStmt.getThen() and
      block.getNjumStmt() = 0
      select ifStmt

above code is expected to pull out all the else empty else  block 


## Evaluation methodology:



## Evaluation criteria:


## Sample Entities to be tested:
Used VScode-codeql-starter repository for getting multiple custom quires to be tested against vulnerable code. 
Initial test codebase, https://github.com/jobyko/BesRepoViz/tree/main/mockscreens/js.


## Observations:



## Sample screenshot:



## Issue raised:


## Summary: