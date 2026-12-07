# Osysharp.Agents.HumanRequests — changes

## 5.0.0
- A person's handovers are asked of the handover itself:
  - `AgentDesk.HandoversBy(person)` → `AgentHandover.HandedBy(person)`
  - `AgentDesk.HandoversWaitingOn(person)` → `AgentHandover.WaitingOn(person)`
- A project moves when it bumps the kit: `use Osysharp.Agents.HumanRequests@5;`, then the calls above.

## 4.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AgentWords(…)` → `RequestBridge.AgentWords(…)`
  - `ApproveAndAllowAlone(…)` → `ProposalCard.ApproveAndAllowAlone(…)`
  - `ForgetWhoHandedWorkToAgents(…)` → `AgentHandover.ForgetWhoHandedWorkToAgents(…)`
  - `HandoversBy(…)` → `AgentDesk.HandoversBy(…)`
  - `HandoversWaitingOn(…)` → `AgentDesk.HandoversWaitingOn(…)`
  - `ProposalCardOf(…)` → `ProposalCard.OfProposal(…)`
  - `PutToAQueue(…)` → `ProposalCard.PutToAQueue(…)`
  - `RequestsBehindWork(…)` → `WorkTreeCard.RequestsBehind(…)`
  - `WorkTreeCardOf(…)` → `WorkTreeCard.OfTask(…)`
- No longer public, so a project cannot call them: `AnswerWords(…)`, `AskerWords(…)`, `CarryAnswer(…)`, `CloseRequestsAbout(…)`, `EndedWords(…)`, `FactsOfProposal(…)`, `HandBack(…)`, `HandBackWhenDone(…)`, `HandBackWhenFailed(…)`, `HandBackWhenStopped(…)`, `HolderOf(…)`, `HoursOf(…)`, `NameIn(…)`, `NobodyAnswered(…)`, `ProposalDecidedElsewhere(…)`, `PutProposal(…)`, `PutQuestion(…)`, `QuestionClosedElsewhere(…)`, `RequestCalledOff(…)`, `StandsWords(…)`, `TellTheSponsor(…)`, `WentUnanswered(…)`, `WorkLabel(…)`. They are the package's own now.
- A constant moves: `WorkSubject` → `RequestBridge.WorkSubject`. No longer public: the constants `FailureSubject`, `ProposalSubject` and `QuestionSubject`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Agents.HumanRequests@4;`, then the calls above.

## 3.0.0
On Osysharp.Agents 4: whoever approves reads the whole call (PLATFORM-1033).
- `ProposalCard.Call` (a `ShownCall`) replaces `ProposalCard.Lines`. Each value is whole, as it runs, with the skill's
  words beside it, and `ProposalBlock` draws it with `ShownCallBlock`. `Labelled(string)` is gone: a line carries its own
  `Label`.
- The facts a queue's request carries come from the same place. A value the skill names is two facts, never one
  string: "Supplier" with the skill's words and "Supplier, as it runs" with the value. A value left out says so, and whether the call fails without it
  (PLATFORM-1097).
- A call that cannot be shown whole is put as a question whose one answer is "Turn it down". It has no Approve and no
  "Approve all". The card says why and offers no "from now on". `ApproveAndAllowAlone` refuses it before a rule is made.
- A project moves when it bumps the kit: `use Osysharp.Agents.HumanRequests@3;` and `use Osysharp.Agents@4;`, then
  `card.Lines` → `card.Call.Lines` (a line's `Label`, `Value` and `Named`).
