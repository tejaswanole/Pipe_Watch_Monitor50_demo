# PipeWatch Demo CI Generator

Demo repository used to generate real GitHub Actions `workflow_run` and `workflow_job` webhook events for [PipeWatch](https://github.com/tejaswanole/Pipe_Watch_Monitor50).

## Jobs
- `lint` — always passes
- `unit-tests` — always passes
- `flaky-integration` — fails ~30% randomly to simulate flaky tests
- `build` — fails if the commit message contains `[fail]`