# Osysharp.Agents — changes

## Next
- On osy 0.31.0 a delegation the model starts again is no longer told to it a second time as stalled, as the attempt that
  has just begun: from the moment a restart is asked for, the delegation reads as offered. Each stall is told once — one of
  an attempt that was resumed and stayed quiet too, which was never told before.
- A restart whose event was lost with the step that asked for it is taken when the delegation's clock next runs out; it
  used to fail as `NoReport`. No call changes; `AgentDelegation` has a new field, `RestartAsked`, false on every stored row.

## 5.0.0
The rest of the kit is grouped into classes (`osy restructure`, part 2 of 2; 4.0.0 grouped the run), and its layout is
locked: one type per file. A new major: 4.4.0 is published with the calls below under their old names, and they are
gone, so a project moves to `use Osysharp.Agents@5;` with the moves below. `AgentLoop` is in parts
(`AgentLoop.Outside`, `AgentLoop.Asking`), and how a call is shown — its arguments in words, and the checks that a value
reads as it runs — is on `ShownCall`, the type it answers.
- What only the kit calls is `internal` (95 members: the loop's handling of outside work and of a proposal's words, the
  delegation's and the instructions' own checks and hashes, the help ladder's brief). What an app calls stays public, and
  the README teaches it: `OutsideDelegation.HandOut`, `AgentCorrection.OfAgent`, `ToolCallLimit.Of`, `AgentRef.Converse`,
  `ShownCall.ArgumentsInWords`, `proposal.RouteWords()`, `proposal.FingerprintNow()`, `AgentInstructionSet.Numbered`,
  `HelpAnswer.AskModel`.
- Grouped into classes. Calls move:
  - `ActivateAgentInstruction(instruction, …)` → `instruction.Activate(…)`
  - `ActiveOf(…)` → `AgentInstruction.ActiveOf(…)`
  - `AgentLimitsOf(…)` → `Agents.LimitsOf(…)`
  - `AgentNameOf(…)` → `Skills.AgentNameOf(…)`
  - `AgentScopes(…)` → `Agents.ScopesOf(…)`
  - `AnonymiseAgentWork(…)` → `AgentTask.Anonymise(…)`
  - `AnswerAgentQuestion(question, …)` → `question.Reply(…)`
  - `AnswerBelongsTo(…)` → `AgentProposal.AnswerBelongsTo(…)`
  - `AnswersDelegated(…)` → `AgentLoop.AnswersDelegated(…)`
  - `ApproveAgentProposal(proposal, …)` → `proposal.Approve(…)`
  - `ArgumentWords(…)` → `ShownCall.ArgumentWords(…)`
  - `ArgumentsAsRead(…)` → `ShownCall.ArgumentsAsRead(…)`
  - `ArgumentsInWords(…)` → `ShownCall.ArgumentsInWords(…)`
  - `ArrivalWords(…)` → `AgentLoop.ArrivalWords(…)`
  - `Arrivals(…)` → `AgentLoop.Arrivals(…)`
  - `AskModel(…)` → `HelpAnswer.AskModel(…)`
  - `Attr(…)` → `AgentLoop.AttributeValue(…)`
  - `AwaitProposalAnswerIn(…)` → `AgentProposalPut.AwaitAnswerIn(…)`
  - `BinaryTypeOf(…)` → `OutsideDelegation.BinaryTypeOf(…)`
  - `BlankThatHides(…)` → `ShownCall.BlankThatHides(…)`
  - `Bound(…)` → `AgentDelegation.Bound(…)`
  - `BreaksALine(…)` → `ShownCall.BreaksALine(…)`
  - `CallingDelegationHost()` → `OutsideDelegation.CallingHost()`
  - `CancelDelegation(…)` → `OutsideDelegation.Cancel(…)`
  - `CheckedDraft(…)` → `AgentLoop.CheckedDraft(…)`
  - `CheckedRequest(…)` → `DelegationKind.CheckedRequest(…)`
  - `ClaimDelegation(…)` → `OutsideDelegation.ClaimWork(…)`
  - `ClippedWhy(…)` → `AgentLoop.ClippedWhy(…)`
  - `CodePointAt(…)` → `ShownCall.CodePointAt(…)`
  - `CompleteDelegation(…)` → `OutsideDelegation.Complete(…)`
  - `ConsultBrief()` → `HelpAnswer.ConsultBrief()`
  - `CorrectAgentWork(…)` → `AgentCorrection.Correct(…)`
  - `CorrectAgentWorkFromOutcome(…)` → `AgentCorrection.CorrectFromOutcome(…)`
  - `CorrectionsOf(…)` → `AgentTask.CorrectionsOf(…)`
  - `CorrectionsOfAgent(…)` → `AgentCorrection.OfAgent(…)`
  - `CountedAs(…)` → `ToolCallLimit.CountedAs(…)`
  - `DecideAgentProposal(…)` → `AgentProposal.Decide(…)`
  - `Defanged(…)` → `AgentLoop.Defanged(…)`
  - `Definition(…)` → `AgentLoop.Definition(…)`
  - `DelegateOutside(…)` → `OutsideDelegation.HandOut(…)`
  - `DelegateOutsideFor(…)` → `AgentTask.DelegateOutsideFor(…)`
  - `DelegationAccount(…)` → `OutsideDelegation.AccountOf(…)`
  - `DelegationClosed(d)` → `d.IsClosed()`
  - `DelegationFileTypes()` → `OutsideDelegation.FileTypes()`
  - `DelegationScopes(…)` → `AgentTask.DelegationScopes(…)`
  - `DraftAgentInstruction(…)` → `AgentInstruction.Draft(…)`
  - `EffectOf(instruction)` → `instruction.EffectOf()`
  - `EndedBlock(…)` → `AgentLoop.EndedBlock(…)`
  - `EnvelopeOf(d)` → `d.EnvelopeOf()`
  - `EraseAgentConversationContent(…)` → `AgentConversation.EraseContent(…)`
  - `EraseAgentCorrection(correction, …)` → `correction.Erase(…)`
  - `EraseAgentHelp(help, …)` → `help.Erase(…)`
  - `EraseAgentInstruction(instruction, …)` → `instruction.Erase(…)`
  - `EraseAgentWorkContent(…)` → `AgentTask.EraseContent(…)`
  - `EraseStandingRulesFor(…)` → `AgentStandingRule.EraseFor(…)`
  - `ExtendDelegation(…)` → `OutsideDelegation.Extend(…)`
  - `FailDelegation(…)` → `OutsideDelegation.Fail(…)`
  - `ForgetAgentConversation(…)` → `AgentConversation.Forget(…)`
  - `ForgetAgentWork(…)` → `AgentTask.Forget(…)`
  - `ForgetWhoOversawAgents(…)` → `Agents.ForgetWhoOversaw(…)`
  - `ForgetWhoTaughtAgents(…)` → `Agents.ForgetWhoTaught(…)`
  - `HandedOutside(…)` → `AgentLoop.HandedOutside(…)`
  - `HasEmojiForm(…)` → `ShownCall.HasEmojiForm(…)`
  - `HearDelegationSpent(…)` → `AgentDelegation.HearSpent(…)`
  - `HearOutsideEnded(…)` → `AgentLoop.HearOutsideEnded(…)`
  - `HearOutsideStalled(…)` → `AgentLoop.HearOutsideStalled(…)`
  - `HidesHowItReads(…)` → `ShownCall.HidesHowItReads(…)`
  - `InstructionSetHashNow(…)` → `AgentInstructionSet.HashNow(…)`
  - `InstructionSetNumbered(…)` → `AgentInstructionSet.Numbered(…)`
  - `InstructionSetOf(…)` → `AgentInstructionSet.NumberOf(…)`
  - `InstructionSetsOf(…)` → `AgentInstructionSet.AllOf(…)`
  - `InstructionsOf(…)` → `AgentTask.InstructionsOf(…)`
  - `InstructionsOfAgent(…)` → `AgentInstruction.OfAgent(…)`
  - `IsDeclaredActor(…)` → `AgentInstruction.IsDeclaredActor(…)`
  - `IsLineBreak(…)` → `ShownCall.IsLineBreak(…)`
  - `IsOutsideTool(…)` → `AgentLoop.IsOutsideTool(…)`
  - `IsRequired(…)` → `ShownCall.IsRequired(…)`
  - `IsUnseen(…)` → `ShownCall.IsUnseen(…)`
  - `IsUtf8Text(…)` → `OutsideDelegation.IsUtf8Text(…)`
  - `IsVariationSelector(…)` → `ShownCall.IsVariationSelector(…)`
  - `KindOf(…)` → `DelegationKind.Named(…)`
  - `MayConsult()` → `AgentRef.MayConsult()`
  - `MayDirectDelegation(…)` → `AgentDelegation.MayDirect(…)`
  - `MembersOf(…)` → `AgentInstruction.MembersOf(…)`
  - `Micros(…)` → `Agents.Micros(…)`
  - `NameOfPrincipal(…)` → `Agents.NameOf(…)`
  - `NamesThatClash(…)` → `ShownCall.NamesThatClash(…)`
  - `NamingSkill(…)` → `SkillBase.NamingSkill(…)`
  - `NotWhatItSays(…)` → `OutsideDelegation.NotWhatItSays(…)`
  - `NotYoursToAnswer()` → `AgentDelegation.NotYoursToAnswer()`
  - `OfferOutsideTools(…)` → `AgentLoop.OfferOutsideTools(…)`
  - `OutsideCameBack(…)` → `AgentLoop.OutsideCameBack(…)`
  - `OutsideMoved(…)` → `AgentDelegation.OutsideMoved(…)`
  - `OutsideOfFailed(…)` → `AgentLoop.OutsideOfFailed(…)`
  - `OutsideOfFinished(…)` → `AgentLoop.OutsideOfFinished(…)`
  - `OutsideOfStopped(…)` → `AgentLoop.OutsideOfStopped(…)`
  - `OutsideStanding(…)` → `AgentLoop.OutsideStanding(…)`
  - `Over(d)` → `d.IsOver()`
  - `OverTheBound(instruction, …)` → `instruction.OverTheBound(…)`
  - `ParkOnOutside(…)` → `AgentLoop.ParkOnOutside(…)`
  - `PersonAnswered(…)` → `AgentLoop.PersonAnswered(…)`
  - `PersonToAsk(…)` → `WorkAbove.PersonToAsk(…)`
  - `ProposalFingerprint(…)` → `AgentProposal.FingerprintOf(…)`
  - `ProposalFingerprintNow(proposal)` → `proposal.FingerprintNow()`
  - `ProposalFingerprintWith(proposal, …)` → `proposal.FingerprintWith(…)`
  - `ProposalsForMe()` → `AgentProposal.ForMe()`
  - `ProposeAgentInstruction(…)` → `AgentInstruction.Propose(…)`
  - `ProposeWhenCorrectionsRecur(…)` → `AgentInstruction.ProposeWhenCorrectionsRecur(…)`
  - `QuestionsForMe()` → `AgentHelp.QuestionsForMe()`
  - `RecordDelegationSpend(…)` → `OutsideDelegation.RecordSpend(…)`
  - `RejectAgentInstruction(instruction, …)` → `instruction.Reject(…)`
  - `RejectAgentProposal(proposal, …)` → `proposal.Reject(…)`
  - `RelayAnswerToAgent(question, …)` → `question.RelayAnswer(…)`
  - `RelayNoAnswerToAgent(question, …)` → `question.RelayNoAnswer(…)`
  - `RelayProposalDecision(proposal, …)` → `proposal.RelayDecision(…)`
  - `ReplyOf(…)` → `AgentRef.ReplyOf(…)`
  - `ReportDelegationProgress(…)` → `OutsideDelegation.ReportProgress(…)`
  - `RequireConversationEnded(…)` → `AgentConversation.RequireEnded(…)`
  - `RequireDecider(proposal)` → `proposal.RequireDecider()`
  - `RequireEnded(…)` → `AgentLoop.RequireEnded(…)`
  - `RequireListed(…)` → `Agents.RequireListed(…)`
  - `RequireShownWhole(proposal)` → `proposal.RequireShownWhole()`
  - `RequireTeacher(…)` → `AgentInstruction.RequireTeacher(…)`
  - `RestartDelegation(…)` → `OutsideDelegation.Restart(…)`
  - `RetireAgentInstruction(instruction, …)` → `instruction.Retire(…)`
  - `ReviseAgentInstruction(instruction, …)` → `instruction.Revise(…)`
  - `RollBackAgentInstructions(…)` → `AgentInstructionSet.RollBack(…)`
  - `RouteWords(proposal)` → `proposal.RouteWords()`
  - `RunOutsideTool(…)` → `AgentLoop.RunOutsideTool(…)`
  - `ScopesOfBound(…)` → `OutsideDelegation.ScopesOfBound(…)`
  - `SeatChangesOf(…)` → `AgentSeatChange.ChangesOf(…)`
  - `SelectorFits(…)` → `ShownCall.SelectorFits(…)`
  - `SetHashOf(…)` → `AgentInstruction.SetHashOf(…)`
  - `SettleAgentQuestion(…)` → `AgentHelp.SettleQuestion(…)`
  - `ShownCallOf(…)` → `ShownCall.Of(…)`
  - `ShownCallLimit` → `ShownCall.MostCharacters`
  - `ShownProposal(proposal)` → `proposal.Shown()`
  - `SkillNameOf(…)` → `SkillBase.NameOf(…)`
  - `SourcesOf(instruction)` → `instruction.SourcesOf()`
  - `Specific(i)` → `i.Specific()`
  - `SuggestInstructionTool()` → `AgentLoop.SuggestInstructionTool()`
  - `SuggestedInstruction(…)` → `AgentLoop.SuggestedInstruction(…)`
  - `TakeArrivals(…)` → `AgentLoop.TakeArrivals(…)`
  - `TakeUpInstructions(…)` → `AgentContextPart.TakeUpInstructions(…)`
  - `ToldHeading()` → `RecordedWork.ToldHeading()`
  - `ToldWords(…)` → `RecordedWork.ToldWords(…)`
  - `TreeOf(…)` → `AgentTask.TreeOf(…)`
  - `UnlimitedMicros()` → `AgentRef.UnlimitedMicros()`
  - `Unshown(…)` → `ShownCall.Unshown(…)`
  - `UploadDelegationArtifact(…)` → `OutsideDelegation.UploadArtifact(…)`
  - `ValueAsText(…)` → `ShownCall.ValueAsText(…)`
  - `WaitWords(…)` → `AgentLoop.WaitWords(…)`
  - `WaitsOnOutside(…)` → `AgentLoop.WaitsOnOutside(…)`
  - `WebToolCountedAs(…)` → `ToolCallLimit.WebToolCountedAs(…)`
  - `WhatWaitsOnThem(…)` → `Agents.WhatWaitsOn(…)`
  - `WithdrawAgentCorrection(correction, …)` → `correction.Withdraw(…)`
  - `WithholdAgentInstruction(instruction, …)` → `instruction.Withhold(…)`
  - `Words(…)` → `Skills.Words(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project on `use Osysharp.Agents@4;` keeps its pin and moves the calls above.

## 4.0.0
The run is grouped into classes (`osy restructure`, PLATFORM-1112: part 1 of 2; part 2 groups the rest).
- What only the kit calls is `internal`: the loop's own steps (`AgentLoop`), a wait's, a conversation's, a gate's and a
  context part's helpers are no longer part of the package's surface; nor is `AgentTask.WasAbandoned()`, which nothing
  outside the kit calls (`AgentWorkWatch.CloseAbandoned()` closes what was abandoned).
- Removed: the 2.0 form `RecordedScopes(agent, skill)`. The scopes recorded work is charged to are `agent:<name>` and
  `skill:<name>`.
- Grouped into classes. Calls move:
  - `ActsForOf(…)` → `AgentWorkFor.ActsForOf(…)`
  - `AgentName(…)` → `Agents.ShortName(…)`
  - `AgentsOwnLeave(…)` → `AgentStandingRule.AgentsOwnLeave(…)`
  - `AllowAlone(…)` → `AgentStandingRule.AllowAlone(…)`
  - `AnswerPending(…)` → `AgentWait.AnswerPending(…)`
  - `AnswerShown(…)` → `AgentWait.AnswerShown(…)`
  - `Answered(…)` → `AgentLoop.Answered(…)`
  - `AnsweredInWords(…)` → `AgentLoop.AnsweredInWords(…)`
  - `AskForLastWords(…)` → `AgentLoop.AskForLastWords(…)`
  - `AskTheModel(…)` → `AgentLoop.AskTheModel(…)`
  - `AskWhileDrafting(…)` → `AgentConversation.AskWhileDrafting(…)`
  - `AskedFor(…)` → `AgentLoop.AskedFor(…)`
  - `BareName(…)` → `AgentLoop.BareName(…)`
  - `BeginAgentWork(…)` → `RecordedWork.Begin(…)`
  - `BriefAs(…)` → `WorkAbove.BriefAs(…)`
  - `BytesOf(…)` → `ToolAnswer.BytesOf(…)`
  - `CallOf(…)` → `AgentLoop.CallOf(…)`
  - `CallOffWorkUnder(…)` → `AgentTask.CallOffWorkUnder(…)`
  - `CalledOffMeanwhile(…)` → `AgentLoop.CalledOffMeanwhile(…)`
  - `CallsCounted(…)` → `AgentLoop.CallsCounted(…)`
  - `CallsCountedOf(…)` → `AgentLoop.CallsCountedOf(…)`
  - `ChargeScope(…)` → `AgentLoop.ChargeScope(…)`
  - `CheckChain(…)` → `AgentTask.CheckChain(…)`
  - `Clipped(…)` → `AgentLoop.Clipped(…)`
  - `CloseAbandonedAgentWork()` → `AgentWorkWatch.CloseAbandoned()`
  - `CloseConversationTurn(…)` → `AgentConversation.CloseTurn(…)`
  - `Consulted(…)` → `AgentLoop.Consulted(…)`
  - `ContextOf(task)` → `task.ContextOf()`
  - `ContextPartEntry` → `AgentContextPart.Entry` (a class)
  - `ContinueCount(…)` → `AgentLoop.ContinueCount(…)`
  - `CountOnCap(…)` → `AgentWait.CountOnCap(…)`
  - `DeclaredLeave(…)` → `AgentStandingRule.DeclaredLeave(…)`
  - `DescriptionIn(…)` → `OnDemandWork.DescriptionIn(…)`
  - `DriveTogether(…)` → `AgentLoop.DriveTogether(…)`
  - `DriveWork(…)` → `AgentLoop.DriveWork(…)`
  - `DropDraft(…)` → `AgentTurnDraft.DropDraft(…)`
  - `End(…)` → `AgentLoop.End(…)`
  - `EndConversation(conversation, …)` → `conversation.End(…)`
  - `EndedMeanwhile(…)` → `AgentLoop.EndedMeanwhile(…)`
  - `ErasedSummary()` → `AgentTask.ErasedSummary()`
  - `EvidenceOf(…)` → `AgentLoop.EvidenceOf(…)`
  - `FileLabelHead()` → `ToolAnswer.FileLabelHead()`
  - `FileLabelIn(…)` → `AgentContextPart.FileLabelIn(…)`
  - `FilesOfAnswer(…)` → `ToolAnswer.FilesOfAnswer(…)`
  - `FinishAgentWork(…)` → `AgentTask.Finish(…)`
  - `FinishTurn(…)` → `AgentLoop.FinishTurn(…)`
  - `FloorFor(…)` → `AgentStandingRule.FloorFor(…)`
  - `FloorHeldAt(…)` → `WorkAbove.FloorHeldAt(…)`
  - `GateFor(…)` → `AgentStandingRule.GateFor(…)`
  - `GuardAfterModel(…)` → `GuardVerdict.AfterModel(…)`
  - `GuardAfterTool(…)` → `GuardVerdict.AfterTool(…)`
  - `GuardBeforeModel(…)` → `GuardVerdict.BeforeModel(…)`
  - `GuardBeforeTool(…)` → `GuardVerdict.BeforeTool(…)`
  - `GuardedOf(…)` → `GuardVerdict.GuardedOf(…)`
  - `GuidanceFor(…)` → `RecordedWork.GuidanceFor(…)`
  - `HandWorkOn(…)` → `WorkAbove.HandWorkOn(…)`
  - `HandedOn` → `WorkAbove.HandedOn` (a class)
  - `HandsBackFiles(…)` → `ToolAnswer.HandsBackFiles(…)`
  - `HasLeg(…)` → `WorkAbove.HasLeg(…)`
  - `HearConversationEnded(…)` → `AgentConversation.HearEnded(…)`
  - `HearConversationOutsideEnded(…)` → `AgentConversation.HearDelegationEnded(…)`
  - `HearTurnEnded(task)` → `task.HearTurnEnded()`
  - `HearWorkIsNoLongerAwaited(…)` → `AgentWorkWait.HearWorkIsNoLongerAwaited(…)`
  - `HearWorkWasAbandoned(…)` → `AgentWorkWatch.HearWorkWasAbandoned(…)`
  - `HistoryOf(…)` → `AgentConversation.HistoryOf(…)`
  - `HoldPins(…)` → `AgentLoop.HoldPins(…)`
  - `HoldToCap(…)` → `AgentLoop.HoldToCap(…)`
  - `InputFieldsOf(…)` → `OnDemandWork.InputFieldsOf(…)`
  - `InputJsonOf(…)` → `OnDemandWork.InputJsonOf(…)`
  - `IsHandOn(…)` → `WorkAbove.IsHandOn(…)`
  - `JobOf(…)` → `AgentLoop.JobOf(…)`
  - `JsonOf(…)` → `AgentLoop.JsonOf(…)`
  - `KindIn(…)` → `OnDemandWork.KindIn(…)`
  - `KitPartKind(…)` → `AgentContextPart.KitPartKind(…)`
  - `KitScopeKinds()` → `AgentLoop.KitScopeKinds()`
  - `KitSkillPart()` → `AgentContextPart.KitSkillPart()`
  - `KitToldPart()` → `AgentContextPart.KitToldPart()`
  - `LastWords(…)` → `AgentLoop.LastWords(…)`
  - `LeaveAt(…)` → `WorkAbove.LeaveAt(…)`
  - `Lend(…)` → `WorkAbove.Lend(…)`
  - `LineHash(…)` → `TraceEvent.LineHash(…)`
  - `ListedAgent(…)` → `WorkAbove.ListedAgent(…)`
  - `MessagePartName(…)` → `AgentContextPart.MessagePartName(…)`
  - `Missed(…)` → `AgentLoop.Missed(…)`
  - `MostToolAnswerBytes()` → `ToolAnswer.MostBytes()`
  - `MostToolFileBytes()` → `ToolAnswer.MostFileBytes()`
  - `NeedsFor(…)` → `AgentLoop.NeedsFor(…)`
  - `NeedsOf(…)` → `AgentLoop.NeedsOf(…)`
  - `NeverAbove(…)` → `WorkAbove.NeverAbove(…)`
  - `NewContextParts(…)` → `AgentContextPart.NewParts(…)`
  - `NextAsk(…)` → `AgentLoop.NextAsk(…)`
  - `NextTurn(…)` → `AgentLoop.NextTurn(…)`
  - `OfferEverySkill(…)` → `AgentConversation.OfferEverySkill(…)`
  - `Opened(…)` → `AgentConversation.Opened(…)`
  - `OutcomeInWords(t)` → `t.OutcomeInWords()`
  - `ParkOnWork(…)` → `WorkAbove.ParkOnWork(…)`
  - `PauseAgent(…)` → `AgentSeat.Pause(…)`
  - `PieceCameBack(…)` → `AgentWait.PieceCameBack(…)`
  - `PlainText(…)` → `AgentLoop.PlainText(…)`
  - `Rank(…)` → `AgentStandingRule.Rank(…)`
  - `RecordAgentWork(…)` → `RecordedWork.Record(…)`
  - `RecordWorkFor(…)` → `AgentWorkFor.Record(…)`
  - `RecordedCharge(…)` → `RecordedWork.Charge(…)`
  - `RecordedSkill(…)` → `RecordedWork.SkillOf(…)`
  - `RefusalOf(…)` → `AgentLoop.RefusalOf(…)`
  - `Refused(…)` → `AgentLoop.Refused(…)`
  - `ReleaseWorkWait(…)` → `AgentWorkWait.Release(…)`
  - `RequestOf(…)` → `AgentLoop.RequestOf(…)`
  - `RequireAppBrief(…)` → `AgentLoop.RequireAppBrief(…)`
  - `ResumeAgent(…)` → `AgentSeat.Resume(…)`
  - `ResumedFrom(…)` → `AgentLoop.ResumedFrom(…)`
  - `RetryAgentWork(task)` → `task.Retry()`
  - `RevokeStandingRule(rule, …)` → `rule.Revoke(…)`
  - `RunActionAsAgent(…)` → `AgentToolRun.RunAction(…)`
  - `RunAsAgent(…)` → `AgentLoop.RunAsAgent(…)`
  - `RunSkill(…)` → `OnDemandWork.Run(…)`
  - `RunTool(…)` → `AgentLoop.RunTool(…)`
  - `SameJson(…)` → `AgentLoop.SameJson(…)`
  - `Say(conversation, …)` → `conversation.Say(…)`
  - `SeatOf(…)` → `AgentSeat.OfAgent(…)`
  - `SegmentCopy(…)` → `AgentLoop.SegmentCopy(…)`
  - `SpecialistFor(…)` → `Specialist.HandedTo(…)`
  - `SpentAbove(…)` → `WorkAbove.SpentAbove(…)`
  - `SponsorAgent(…)` → `AgentSeat.NameSponsor(…)`
  - `StandingRulesHold()` → `AgentStandingRule.Allowed()`
  - `StartChat(…)` → `AgentLoop.StartChat(…)`
  - `StartChild(…)` → `WorkAbove.StartChild(…)`
  - `StartTheClock(…)` → `AgentWorkWatch.StartTheClock(…)`
  - `StartWork(…)` → `AgentLoop.StartWork(…)`
  - `StillGoing(task)` → `task.StillGoing()`
  - `StopAgentTask(task, …)` → `task.Stop(…)`
  - `StreamWork(…)` → `AgentLoop.StreamWork(…)`
  - `Stricter(…)` → `AgentStandingRule.Stricter(…)`
  - `StuckParks(…)` → `AgentLoop.StuckParks(…)`
  - `TakePending(…)` → `WorkAbove.TakePending(…)`
  - `TellConversation(…)` → `AgentConversation.Tell(…)`
  - `TellWaits(…)` → `AgentWait.TellWaits(…)`
  - `ThroughWhom(…)` → `WorkAbove.ThroughWhom(…)`
  - `ToldWhatCameMeanwhile(…)` → `AgentLoop.ToldWhatCameMeanwhile(…)`
  - `Took(…)` → `AgentLoop.Took(…)`
  - `TookClosing(…)` → `AgentLoop.TookClosing(…)`
  - `TookLastWords(…)` → `AgentLoop.TookLastWords(…)`
  - `ToolCountOf(…)` → `AgentLoop.ToolCountOf(…)`
  - `ToolLabel(…)` → `AgentLoop.ToolLabel(…)`
  - `ToolsAnswered(…)` → `AgentLoop.ToolsAnswered(…)`
  - `ToolsOf(…)` → `AgentLoop.ToolsOf(…)`
  - `TopAgentOf(…)` → `WorkAbove.TopAgentOf(…)`
  - `Trace(…)` → `AgentLoop.Trace(…)`
  - `TraceOf(…)` → `TraceEvent.ChainOf(…)`
  - `TryAgain(…)` → `WorkAbove.TryAgain(…)`
  - `TurnFailed(…)` → `AgentConversation.TurnFailed(…)`
  - `TurnFinished(…)` → `AgentConversation.TurnFinished(…)`
  - `TurnStopped(…)` → `AgentConversation.TurnStopped(…)`
  - `UserSays(…)` → `AgentLoop.UserSays(…)`
  - `ValueJson(…)` → `OnDemandWork.ValueJson(…)`
  - `VerifyTrace(task)` → `task.VerifyTrace()`
  - `WakeAgentWork(…)` → `AgentWait.Wake(…)`
  - `WasAbandoned(task)` → `task.WasAbandoned()`
  - `WebUsesLeft(…)` → `AgentLoop.WebUsesLeft(…)`
  - `WorkEnds(…)` → `AgentLoop.WorkEnds(…)`
  - `WorkHasEnded(…)` → `WorkAbove.HasEnded(…)`
  - `WorkScopes(…)` → `AgentLoop.WorkScopes(…)`
- No longer public, so a project cannot call them: `AbandonedAtOrUnder(…)`, `AbandonedCheckEvery()`, `ArgumentsOf(…)`, `BriefText(…)`, `BriefingAs(…)`, `Broken(…)`, `CallsToLend(…)`, `CloseAbandoned(…)`, `ContinueAgentWork(…)`, `DepthProblem(…)`, `GateAbove(…)`, `GatherWaited(…)`, `GoneQuiet(…)`, `Guarded(…)`, `HandOnName(…)`, `HandOnTools(…)`, `HoldToWhatIsLeftAbove(…)`, `IsUnder(…)`, `KitAgentPart()`, `LastStepOf(…)`, `LeaveInTree(…)`, `MalformedProviderBlock(…)`, `NotHandedOn(…)`, `Ordinal(…)`, `PlaceUnder(…)`, `ProposalDecided(…)`, `ProviderMade(…)`, `RaiseFloor(…)`, `RefuseUnderFloor(…)`, `RequirePins(…)`, `RoomOf(…)`, `ShownToTheGuards(…)`, `SizeInWords(…)`, `SkillOfRun(…)`, `StartTurn(…)`, `StartedAgain(…)`, `TakeTurn(…)`, `TakesAnObject(…)`, `ToldWhatItWaitedFor(…)`, `TurnStillGoing(…)`, `TurnsFor(…)`, `WaitIsOver(…)`, `WithPinsAbove(…)`, `WithoutPinned(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Agents@4;`, then the calls above.

Whoever approves a proposal reads the whole call first (PLATFORM-1033).
- `ShownProposal(proposal)` and `ShownCallOf(agent, skill, action, argumentsJson)` read a call from the arguments a yes
  runs: the action by its own `[Action]` label, every value whole, and what the skill's `Names` calls a value beside it
  (`ProposalLine.Named`), never instead of it. `ShownCallBlock(call)` draws it. Before, a value was cut at 300
  characters and replaced by what `Names` answered, and a failure left no lines at all.
- A call that cannot be shown whole cannot be approved, and says why (`ShownCall.Whole`, `ShownCall.WhyNot`). Such a
  call is one that is not a set of named values; comes to more than 20,000 characters (`ShownCallLimit`); names a value
  twice, or names two that differ only in capital letters; or holds a character a reader cannot see. That means a
  format or control character (bidi, zero-width, soft hyphen, tag characters), the invisible fillers, or a variation
  selector anywhere but after the character it is for. Every yes (`ApproveAgentProposal`, `RelayProposalDecision`)
  settles it `Failed` with that reason and runs nothing. "From now on, alone" is refused before a rule is made
  (`RequireShownWhole`).
- An instruction's words holding such characters are refused when proposed or changed.
- Blank space that hides part of a value makes a call that cannot be shown: blank space at either end of a value,
  more than one blank line in a row, or a run of more than 16 spaces. A line separator (U+2028) and a paragraph
  separator (U+2029) count as line breaks. One ordinary closing newline ("\n" or "\r\n") is allowed (PLATFORM-1097).
  Names that clash are refused at every depth of a value, not only at the top. What the skill calls a value is dropped
  when it holds such characters or a line break.
- A parameter the call leaves out, or gives as null, is shown as left out (`ProposalLine.LeftOut`). An optional one
  says the action's own default runs. A required one (`ProposalLine.Required`, from `ActionParameter.Optional`) says
  the call will fail without it. `ProposalLine.LeftOutSaid` is that sentence, for every surface (PLATFORM-1097).
- Removed: `ShownOf(SkillBase, string, string)`; `ShownCallOf` replaces it. `ProposalLine` gains `Label` and `Named`, and its
  `Value` is now the value as it runs (it was the skill's name for it). `ArgumentsAsRead` answers the same lines, and
  none for a call that cannot be shown. `AgentProposal.ShownJson` is still written, in the new shape, as the record of
  what was shown.
- The package uses `Osysharp.Ui` (for `ShownCallBlock`).
- A project moves when it bumps the kit: `use Osysharp.Agents@4;`. Read `line.Named` where a line's `Value` was read
  for the skill's words.

A limit on an agent's tool calls is never loosened by the route a call takes (PLATFORM-1046).
- A conversation (`Ask`, `Stream`, a turn of `Converse`) holds each tool to the strictest `StopWhen.PerTool` any of the
  agent's skills sets on it, and counts a turn's calls together up to the agent's own `AgentLimits.MostToolCalls` (new),
  else the largest `MostToolCalls` among the skills that set one. Before, a conversation had no tool-call limit at all.
- Handed-on work is lent what is left of the work above it, overall and per tool, shared among the pieces handed on
  together; when a piece comes back, what it counted (kept on its receipt, `AgentTask.ToolCount`, new) counts above.
- A retry made by the skill's `Retry` continues the count of the work instead of starting again.
- The provider's web searches and fetches count against `MostToolCalls` by the number it reports, and a per-tool limit
  can name them: `ToolCallLimit.Of(LlmServerToolKind.WebSearch, 3)`. The next call offers no more uses than are left.
- The tools for work handed outside stay outside the count: starting a delegation again no longer uses one of the
  work's calls (it is held by its own cap of two).
- `ToolCallLimit.Tool` is now nullable (`ActionInfo?`), beside the new `WebTool`.

## 3.1.1
- A brief (`MessagesFor`, an agent's turns) that carries two of the provider's own tool calls under one id is refused
  before the work is opened, with what to change — no receipt, no call — as every other malformed provider block is.
  Before, the work opened and its first call was refused as it left, ending it `Failed`.

## 3.1.0
On Osysharp.Llm 4.3.
- A skill pins a tool's argument to its input (`Skill.Pinned(input)`, `ToolPin.Of(Actions.Of(EditSection), "design",
  d.Id)`): the argument is left out of the tool as the model is offered it, the tool runs with the pinned value, and a
  call that sets it to anything else is refused as that call's answer, naming the argument, and does not run. The pins
  are checked before the work is opened, kept on the receipt (`AgentTask.Pinned`, read as the record's content is) and
  fixed again when the work is resumed, run on demand or tried again. Work it hands on is held to them too, at every level
  below it, whatever input a model handed it; a piece whose own pin would fix the same argument otherwise is not handed
  on. `Skill.BriefingOf(input)` is what a piece of work starts from.
- Each model call's record says what the model was given (`AgentContextPart`, `ContextOf(task)`): every part by its
  kind and name — the agent, the skill, what people told it, each of the app's system segments (`LlmSystemSegment.Name`),
  the tools, the brief and each message (`LlmMessage.Name`), the model's earlier answers, its tools' results, each file
  — with its size and the kit's token estimate; what is new on each call. Never what it said. A part's name goes with
  what the work said (`EraseAgentWorkContent`, `AnonymiseAgentWork`); the rows go with the record (`ForgetAgentWork`).
- A tool hands back files (`ToolAnswer`, `ToolFile`): an `[Action]` that answers a `ToolAnswer` has its words read as its
  answer, and its pictures and PDFs shown to the model as files — a text file as its text — after the turn's results,
  each introduced by its name. At most 5 MB a file and 10 MB an answer (`MostToolFileBytes`, `MostToolAnswerBytes`); a
  file past them, or of a kind no model is shown, is answered as a failure naming it, and none of the answer's files is
  shown. A call carrying a file no model it may go to reads is refused (Osysharp.Llm 4.3) and the work ends `Failed`,
  saying so. The organization's policy holds a file as it holds a prompt: its model list, its monthly ceiling (a file
  counts toward it), its guards — `AfterTool` sees the answer with its files, a text file as its text. A tool a person approved
  hands its answer back by the same road: its files bounded, and the app's `AfterTool` guards asked (they were not, for
  an approved tool, before).
- What a parked or checkpointed piece of work holds (`AgentTaskParking.State`: its conversation, its tools' answers,
  its pins) is read as the record's content is: no longer by whoever supervises agents. The record keeps
  each file's name and size, never its bytes.

## 3.0.1
On Osysharp.Llm 4.1.
- The last call once the turns are spent goes on with a web search the model left waiting. When the model asked for a
  web search and one of the agent's tools in the same answer, the provider runs the search only when the next request
  goes on with its turn: the last call then sends the tool results alone (no "answer now" question after them), keeps
  the agent's web tools declared for no more uses than the searches waiting, and lets the model call nothing, so the
  answer is in words. Before, it dropped the web tools and asked after the results, and the provider refused the call.
- Searches of earlier rounds go back unchanged on a last call that offers no web tool, as before.

## 3.0.0
On Osysharp.Llm 4: the work says how long each piece is reused, and the provider places the cache.
- The kit's own system segments (the agent, the job, what people told it) and its tools are `Shared`; the app's
  segments (`SystemFor`, `Ask(turns, system)`) and messages (`MessagesFor`) say their own; the rounds the loop adds are
  `Turn`. The kit counts and places no breakpoints of its own any more.
- `AgentTurn.Stability` (`Session` unless said) replaces `AgentTurn.CacheBreakpoint` and `AgentTurn.CacheLifetime`: a
  conversation's turns are its session, so the provider caches the conversation up to its end.
- Work whose request would be out of order — a less stable piece before a more stable one — is refused before it is
  opened, saying which two. The four-breakpoint count and the lifetime order it checked are gone with the breakpoints.
- Moving an app: `CacheBreakpoint = true` on a turn → nothing (turns are `Session`); `CacheLifetime` → nothing;
  `AgentLevel` → `Shared`, `EntityLevel` → `Session`, `TurnLevel` → `Turn`.
- A project moves when it bumps the kit: `use Osysharp.Agents@3;`, then the calls above.

## 2.29.0
- A skill's tiers (`SystemFor`), its marked messages (`MessagesFor`) and a conversation's marked turn
  (`AgentTurn.CacheLifetime`) say how long the provider caches them: five minutes or an hour (`LlmCacheLifetime`). A
  segment of `SystemFor` can ask for a breakpoint of its own (`LlmSystemSegment.CacheBreakpoint`), counted among the four.
- The kit's own breakpoints (its system tier, the one after the tools) last as long as the longest the app asks for, so
  an hour's breakpoints always come first; a breakpoint the app asks for that lasts an hour after one it asks for that
  lasts five minutes is refused before the work starts, saying which two (the end of a tier it did not mark is left off
  instead, by the provider).
- Instructions taken up while work waited go among the kit's own system segments, before the app's tiers, instead of
  after them.
- Needs Osysharp.Llm 3.11 or later (`use Osysharp.Llm@3.11`) and osy 0.26.0 or later.

## 2.28.0
- Needs Osysharp.Llm 3.10 or later (`use Osysharp.Llm@3.10`) and osy 0.26.1 or later.

## 2.27.0
- A skill gives its own system tiers and starting messages (`SystemFor(input)`, `MessagesFor(input)`); a conversation
  takes them as `Ask(turns, system)` / `Stream(turns, system)`, a turn marked with `AgentTurn.CacheBreakpoint`. Tiers go
  after the kit's own, most stable first, and at most four cache breakpoints are used in all: too many marks, a tier out
  of order or a provider block outside an assistant message are refused before the work starts. Each round's tool
  results are marked for the cache with what is left. Handed-on and on-demand work start from the same tiers.
- When the turns run out the model is asked once more, with no tool, for what it has (`StopWhen.LastTurnInWords`, on by
  default): word work ends `Done` with `LimitReached`; typed work `Stopped`, naming the limit and what it said last.
- A repeated call (`SameCall`), one past `MostToolCalls` or a tool's own most (`PerTool`, `ToolCallLimit.Of`) is refused
  as that call's tool result and the work goes on, up to `MostRefused` (5) refusals; before, the first repeat ended the
  work as `Failed`.
- `ModelNeeds.Effort` and `ModelNeeds.ServerTools` on an agent or a skill go out on every call of its work; a streamed
  answer goes back whole (`MessageComplete.Content`: thinking, web searches, citations). Work offering a web tool the
  organization forbids is refused before it starts (`PolicyRefused`); one refused mid-work ends `Failed`. An agent's
  `Needs` is now used for its conversations. A typed job with `Effort` is not forced to call a tool (thinking models
  refuse that); the last call at the turn limit offers no web tool; a brief's provider blocks are checked before the work
  starts, and a call refused as it leaves ends the work `Failed` with the reason instead of escaping. Needs Osysharp.Llm
  3.10.0.

## 2.13.1
- A refusal that comes from the app's own rules says so, naming the rules and the account they were asked about:
  proposing an instruction outright, from somebody else's correction or for one other person ("Whoever the app's
  `TeachesAgents` or `SupervisesAgents` admits may propose any instruction outright, and both answer no for Claude
  now."), correcting a piece of work and taking a correction back. They used to say only "Whoever teaches the agents
  may propose one outright", so an account the app admits only some of the time — a person's delegate whose stated
  reason had run out — read it as "you do not teach" and went looking for a bug in the kit (PLATFORM-725). Who may is
  unchanged: the kit asks the app's rules about the account that is signed in, exactly as before.

## 2.10.0
- Its organization-policy settings name their area from the platform's list (`Area = OrgPolicyArea.Agents`), not as text.
  Needs platform 0.23.0 (`minPlatform "0.23.0"`): an older platform refuses this version by its floor.
