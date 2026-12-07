# Osysharp.Agents.Inspector — changes

## 5.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `InspectAgentWork(…)` → `WorkInspection.OfTask(…)`
  - `RecordInWords(…)` → `WorkInspection.RecordInWords(…)`
  - `WorkPageOf(…)` → `WorkInspection.PageOf(…)`
- No longer public, so a project cannot call them: `AddUnder(…)`, `At(…)`, `Capital(…)`, `Counted(…)`, `DoesWords(…)`, `GroupOf(…)`, `HelpOf(…)`, `InTreeOrder(…)`, `Lasting(…)`, `Named(…)`, `ProposalOf(…)`, `Readable(…)`, `SaidInWords(…)`, `ScopeInWords(…)`, `StepShown(…)`, `ToneOfLeave(…)`, `ToneOfProposal(…)`, `ToneOfWork(…)`, `Unquoted(…)`, `Words(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Agents.Inspector@5;`, then the calls above.

## 4.0.0
On Osysharp.Agents 4: a proposal reads whole on the work's page (PLATFORM-1033).
- `InspectedProposal.Call` (a `ShownCall`) replaces `InspectedProposal.Shown`. It is read from the arguments a yes runs,
  not from what was written down beside them, and `InspectedProposalCard` draws it with `ShownCallBlock`.
- A step's arguments (`InspectedStep.Given`) show the skill's words beside the value they ran with, whole. A value
  the call left out reads as left out, never as an empty value (PLATFORM-1097).
- A project moves when it bumps the kit: `use Osysharp.Agents.Inspector@4;` and `use Osysharp.Agents@4;`, then
  `proposal.Shown` → `proposal.Call.Lines`.
