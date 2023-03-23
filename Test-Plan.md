# Scope ✍️

**In scope**

Manual testing of the retry mechanism for different server response codes.

**Out of scope**
 
UI of the extension, the efficiency of blocking ads, the extension installation process, etc.


# Test scenarios 🕮
### Prerequisites
AdBlock Plus browser extension is installed and enabled in your browser.

### Before executing each test scenario
Make sure that your browser remains open.

After recreating the following response codes, check if the specified following actions in each code description are true.
 
### 2xx response

☑️ The request is sent 1x per hour.

☑️ The timestamp is updated to the current date.

### 4xx response

☑️ The ID and its timestamp are deleted from the extension.

☑️ The request is not sent again.

### 3xx and 5xx response

☑️ The request is retried ONLY once, after 1 minute.

☑️ After the retry, the timestamp is updated to the current date.




# Risk Management ⚠️

### Possible risks
* Not enough workforce (QAs).
* Too many bugs (won`t be able to catch even the majority of them in a given time frame).
* Critical bugs that can not be fixed before the release date.

### Possible solutions
The release is prolonged.


# Missing info ❓

* What is the timeline of the software release life cycle (how long is planned for the development, and testing phase…)?
* How many environments are there (production, staging, development, etc.)?
* What tools will be used for testing, bug reporting, and other relevant activities?
* How will bugs be reported (issue description template), to whom, and what each bug report needs to be accompanied by (milestone, severity, tag, added to which project)?
* On which browsers should be the testing performed (Chrome, Edge, Safari, Firefox..)?
* What documentation should be released after testing and where should be available (test results, defect report)? 
* Who approves product readiness before the release?
* Does testing include also automation tests? Which ones, what is the coverage?
* Where are JSON requests performed and which tools are used for that (Postman, curl commands)?
* What is the scope of all the server responses that should be tested?
