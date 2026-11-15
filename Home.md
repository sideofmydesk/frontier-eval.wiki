# FrontierEval

**Do the AI plugins your team relies on get worse as the models get better?**

Coding agents like Claude Code are extended with plugins. A plugin is a set of written instructions: how to review code, which steps to follow, what to ignore. Those instructions are written for the models that exist at the time. Then a new model ships.

FrontierEval is a small, repeatable test of what happens next. Its first subject is Anthropic's official code-review plugin.

> **Status (15 November 2026): pilot in preparation.** The method is built and proven on real runs. The scored pilot has not run yet, so this site does not yet say whether the hypothesis holds. The [Results](Results) page will.

## The hypothesis

> **Plugins age badly.** Instructions written for an older model help less on a newer one, and may hold it back.

It is a hypothesis because nobody routinely checks. Teams install a plugin, see it work, and keep it through several model generations.

## How we are testing it

We give the same real pull requests to the same model twice: once with the plugin, once with a plain one-paragraph request to review the code. We do this on two current models and compare against issues that human reviewers already found.

One of those models, Claude Fable 5.2, was released after the plugin's current instructions were adopted. If plugins age badly, the plugin should add less on that newer model than on the older one.

This first pilot is one step. Two models make a comparison, not a trend. The plan for a fuller answer is on [Learnings and Next Steps](Learnings-and-Next-Steps).

## What an engineering leader can take from this today

These came out of building the test. They hold whatever the results show.

**1. A plugin may not be using the model you are paying for.**
This plugin tells its helpers which model tier to use. When we selected a model for a review, most of the reviewing was done by models the plugin chose. Upgrading the model did not upgrade the review.

**2. Your tooling may not tell you which model answered.**
When a request was quietly answered by a different model, the tool's own summary still credited the one we asked for. If you compare models on quality or cost, check that the record is per request.

**3. Defaults differ between models.**
Two models in the same family, two months apart, ship with different default effort settings. A casual side-by-side is comparing settings as much as models.

**4. Documentation drifts from behaviour.**
The plugin's README describes a design it no longer uses. Its version number changed in a commit that altered nothing, one commit after a rewrite that carried no version at all.

**5. More findings is not the same as better review.**
On one test case the plugin reported 1 issue and a plain prompt reported 12, against 6 known issues. The plugin was right and narrow. The plain prompt was broad and noisy. Which you want depends on how your team treats review comments.

**6. Evaluating this properly is cheap.**
The whole pilot runs under a $150 ceiling. One review with the plugin cost about 78 cents.

## Want the detail?

The pages above are written for people deciding what their teams use. If you build with these tools, or evaluate them, there is a deeper layer.

| If you are | Go to | You will find |
|---|---|---|
| **An engineer using AI coding tools** | [Deep Dive: For Engineers](For-Engineers) | How the harness drives Claude Code, how every request is logged, what the plugin actually does, where the cost goes |
| **An AI evaluation practitioner** | [Deep Dive: For AI Evaluators](For-AI-Evaluators) | The experimental design, the choice of benchmark and its limits, grading, threats to validity |

All pages: [Deep Dive index](Deep-Dive).

---

*FrontierEval is a project of Side of My Desk.*
