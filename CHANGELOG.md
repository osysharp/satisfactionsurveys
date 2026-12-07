# Osysharp.SatisfactionSurveys — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AnswerFeedbackByLink(…)` → `FeedbackAsk.AnswerByLink(…)`
  - `AnswerMyFeedback(…)` → `FeedbackAsk.AnswerMine(…)`
  - `AskForFeedback(…)` → `FeedbackAsk.AskHowItWent(…)`
  - `FeedbackAnswersAbout(…)` → `FeedbackAsk.AnswersAbout(…)`
  - `FeedbackByLink(…)` → `FeedbackAsk.ByLink(…)`
  - `FeedbackRatingOf(…)` → `FeedbackAsk.RatingOf(…)`
  - `MyFeedback(…)` → `FeedbackAsk.Mine(…)`
  - `SummariseFeedback(…)` → `FeedbackSummary.LastWeeks(…)`
  - `TakeFeedbackMail(…)` → `FeedbackLinks.TakeForMail(…)`
  - `WithdrawFeedback(…)` → `FeedbackAsk.WithdrawQuestions(…)`
- No longer public, so a project cannot call or draw them: `FeedbackAppName()` (now `FeedbackMails.AppName()`), `FeedbackLinksOf(ask)` (now `ask.MailLinks()`), `FeedbackRulesNow()` (now `FeedbackRules.Now()`), `FeedbackStageOf(ask, …)` (now `ask.StageAt(…)`), the components `FeedbackCard` and `FeedbackWeeks`, `BarHeight(…)`, `ChoiceNamed(…)`, `AnswerLines(…)`, `ApplyFeedbackReply(…)`, `AskAbout(…)`, `FeedbackViewOf(…)`, `GiveFeedbackReply(…)`, `LatestRating(…)`, `MailFeedbackQuestion(…)`, `MailWaitOf(…)`, `PercentOf(…)`, `PurgeFeedback(…)`, `Summarise(…)`, `WithdrawAbout(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.SatisfactionSurveys@1;`, then the calls above.
