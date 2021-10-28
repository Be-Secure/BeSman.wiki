## Introduction
GitLab initially developed as git repository which then improved aggressively now becomes a devops platform delivered as a single application.
## <br><br>
## Objective:
Identify the tool capabilities in details and test these features with proper situations to validate these in a experimental approach. Observe is there any deviation from what documented with the test result. Identify other tools with similar features.
## <br><br>
## Salient features of Application/Utility:
Apart from normal DevOps flow here we will focus on the security part which Gitlab added in latest releases. This includes,

Fuzz testing<br>
	This test will increase chances to get results by using arbitrary payloads instead of well-known ones.
	
Dependency scanning<br>
	Analyze external dependencies (e.g. libraries like Ruby gems) for known vulnerabilities on each code commit with GitLab CI/CD. This scan relies on open source tools and on the integration with Gemnasium technology (now part of GitLab) to show, in-line with every merge request, vulnerable dependencies needing updating. Results are collected and available as a single report.

SAST<br>
Static Application Security Testing scans the application source code and binaries to spot potential vulnerabilities before deployment using open source tools that are installed as part of GitLab. Vulnerabilities are shown in-line with every merge request and results are collected and presented as a single report.

DAST<br>
Dynamic Application Security Testing analyzes your running web application for known runtime vulnerabilities. It runs live attacks against a Review App, an externally deployed application, or an active API, created for every merge request as part of the GitLab's CI/CD capabilities. Users can provide HTTP credentials to test private areas. Vulnerabilities are shown in-line with every merge request. Tests can also be run outside of CI/CD pipelines by utilizing on-demand DAST scans.

Vulnerability Management<br>
View, triage, trend, track, and resolve vulnerabilities detected in your applications.

License Compliance<br>
Upon code commit, project dependencies are searched for approved and blacklisted licenses defined by custom policies per project. Software licenses being used are identified if they are not within policy. This scan relies on an open source tool, LicenseFinder and license analysis results are shown in-line for every merge request for immediate resolution.


## <br><br>
## Expected Outcome:
## <br><br>
## Evaluation methodology:
Run the Gitlab CI with each set of security modules, towards a block of vulnerable code or an application code base. 
## <br><br>
## Evaluation criteria:
## <br><br>
## Sample Entities to be tested:
## <br><br>
## Observations:
## <br><br>
## Sample screenshot:
## <br><br>
## Issue raised:
## <br><br>
## Summary: