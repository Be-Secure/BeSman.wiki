## Introduction:
CodeQL basically an analysis engine used by developers to automate security checks and security researchers for various analysis on vulnerabilities. This tool is developed by GitHub to automate security checks. 

### There are two main ways to use CodeQL analysis for code scanning:

   * Add the CodeQL workflow to repository. This uses the github/codeql-action to run the CodeQL CLI.

   * Run the CodeQL CLI directly in an external CI system and upload the results to GitHub.


## Objective:
  Identify the tool capabilities in details and test these features with proper test codebases to validate these in a experimental approach. 
  Observe is there any deviation from what documented with the test result. Identify other tools with similar features. 


## Salient features of Application/Utility:

CodeQL treats code like data, allowing the security developer to find potential vulnerabilities in the code with greater confidence than traditional static analyzers.

CodeQL supports both compiled and interpreted languages, and can find vulnerabilities and errors in code that's written in the supported languages.
C/C++ , C#, GO, Java, JavaScript/TypeScript, Python

Easy for a person with OOP ideas to implement searches/scanning with the application codebase. 

## Expected Outcome:
Return the all code patterns based on analysis criteria. 
 
eg.
```
  import java (import javascript)
  from IfStmt ifStmt, Block block
  where
      block = ifStmt.getThen() and
      block.getNjumStmt() = 0
      select ifStmt
```
above code is expected to pull out all the empty else block 


## Evaluation methodology:
<br><br><br>



## Evaluation criteria:
<br><br><br>



## Sample Entities to be tested:
Used VScode-codeql-starter repository for getting multiple custom quires to be tested against vulnerable code. <br>
Initial test codebase, https://github.com/jobyko/BesRepoViz/tree/main/mockscreens/js.


## Observations:
<br><br><br>


## Sample screenshot:
<br><br><br>


## Issue raised:
<br><br><br>

## Summary: