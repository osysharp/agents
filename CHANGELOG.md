# Osysharp.Agents — changes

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
