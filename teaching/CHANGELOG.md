# Osysharp.Agents.Teaching — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ActivateFromPage(…)` → `InstructionBoard.Activate(…)`
  - `InstructionBoardOf(…)` → `InstructionBoard.OfAgent(…)`
  - `ProposeFromPage(…)` → `InstructionBoard.Propose(…)`
  - `RejectFromPage(…)` → `InstructionBoard.Reject(…)`
  - `RetireFromPage(…)` → `InstructionBoard.Retire(…)`
  - `ReviseFromPage(…)` → `InstructionBoard.Revise(…)`
  - `RollBackFromPage(…)` → `InstructionBoard.RollBack(…)`
  - `SendCorrection(…)` → `CorrectionForm.Send(…)`
  - `WorkTeachingOf(…)` → `WorkTeachingView.OfWork(…)`
- No longer public, so a project cannot call them: `CardOf(…)`, `Dated(…)`, `EffectWords(…)`, `InstructionById(…)`, `InstructionCardOf(…)`, `LowerFirst(…)`, `Named(…)`, `Plural(…)`, `ResultWords(…)`, `SkillWords(…)`. They are the package's own now.
- `CorrectionLine`, `InstructionRow` and `SetRow` are internal: they are rows the kit's own screens draw, and no app mounts them.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Agents.Teaching@3;`, then the calls above.
