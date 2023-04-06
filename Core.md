## Source Connector
class that defines what type of dataset/connection is being run along with its available validations
- If relevant, contains a connection and expectation for a secret
- Contains a list of check__ classes that determine what type of validations are accepted

## Workflow
class that can be triggered by the api or by a checkrun, can send alerts or handle the results of an error without the API recieving those results
- can be configured to send logs
- reports up to the API via the state handler, result handler, and logger

## Validation
class that defines what type of test is actually being run
- takes in arguments for what validation should be run, what the expected return should be, and returns response

## Check
parent that takes in the following arguments
- Validation list (what tests are we actually running with this check)
- Connector (Depending on validation, accept second connector)
- Makes sure that connector contains validation method being called

## State Handler
tracks states received from CheckRun with Core/Remote runs and syncs with API
- takes in a state, state message, stores in the api
- API responds to state changes by evaluating listening workflows

## Result Handler
takes in the results from the validation/check run
- can be configured to log results to a destination connector

## Logger
stores runtime logs sent from the CheckRun class
- takes in log, log type, log state, stores in the api
- can be configured to protect against

## CheckRun
takes in a check, actually runs the check
- takes in the Check class
- runs the check
- sends states, logs, results to the api based on configuration
- kicks off workflows (keeps results away from the API if needed)

Start by configuring everything for LocalRun, RemoteRun
End by configuring RunCore

## CoreRun

### Runner
looks for core runs that have been scheduled and are due, kicks them off as a k8s job
### Scheduler
looks for scheduled core runs that do not have the next 5 runs scheduled out (run schedule updates trigger schedule resets)