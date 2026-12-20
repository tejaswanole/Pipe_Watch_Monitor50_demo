# PipeWatch Demo CI Generator

![Demo Pipeline Pass Rate](https://pipewatch-server.onrender.com/api/badge/tejaswanole/Pipe_Watch_Monitor50_demo.svg)

Demo repository used to generate real GitHub Actions `workflow_run` and `workflow_job` webhook events for [PipeWatch](https://github.com/tejaswanole/Pipe_Watch_Monitor50) ([Live Dashboard](https://pipe-watch-monitor50.vercel.app/)).

## Jobs
- `lint` — always passes
- `unit-tests` — always passes
- `flaky-integration` — fails ~30% randomly to simulate flaky tests
- `build` — fails if the commit message contains `[fail]`

## Triggering Test Events
- **Normal run (tests flaky job behavior):**
  ```powershell
  git commit --allow-empty -m "chore: trigger demo CI"
  git push origin main
  ```
- **Forced build failure:**
  ```powershell
  git commit --allow-empty -m "test: simulate failure [fail]"
  git push origin main
  ```
