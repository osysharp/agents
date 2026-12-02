# Osysharp.Agents — changes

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
