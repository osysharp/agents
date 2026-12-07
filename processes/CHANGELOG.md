# Osysharp.Agents.Processes — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AgentWorkInRun(…)` → `AgentStepsOfRun.Read(…)`
  - `AgentWorkSubject()` → `AgentWorkOnRuns.SubjectKind()`
  - `ProcessRunOfWork(…)` → `RunOfWork.Read(…)`
  - `ToneOfStep(…)` → `AgentWorkOnRuns.ToneOfStep(…)`
- The [On] handlers that tell a run about its agent work and their helpers are internal or private: nothing outside the
  kit called them.
- No longer public, so a project cannot call them: `Doing(…)`, `SkillWords(…)`, `TellTheRun(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Agents.Processes@3;`, then the calls above.
