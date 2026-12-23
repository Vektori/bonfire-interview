# Bonfire interview

An agent skill that interviews you about something new you want to build, then writes a spec that a fresh session can build from. It speaks whatever language you speak to it.

## What happens

1. You describe the idea freely, in your own words.
2. It asks whether you want a short or a long interview.
3. It reads the project and looks up outside facts, so that it only asks what you alone know.
4. It asks in rounds, and each round follows from your last answers. The questions open in the app's question dialog, where you pick a choice or write your own answer.
5. It plays back what it understood, and you correct it.
6. It writes the spec, always with a Mermaid diagram, and gives you a prompt for starting the build in a new session.

The skill stops at the spec. It does not build anything.

## Install

### Claude Code

```
git clone https://github.com/Vektori/bonfire-interview ~/.claude/skills/bonfire-interview
```

Type `/bonfire-interview` followed by your idea.

### Codex

```
git clone https://github.com/Vektori/bonfire-interview ~/.agents/skills/bonfire-interview
```

Type `/plan $bonfire-interview` followed by your idea. In Plan mode the question dialogs open on their own. After the interview, switch back to the default mode so that Codex can save the spec.

It also works without `/plan`, but then the questions wait in a queue and you open them with Shift+←.

### Claude app

Download [SKILL.md](SKILL.md), open [your skills](https://claude.ai/customize/skills/yours), and choose **Add**, then **Upload skill**.

In an app that has no question dialog, the questions come as text in the chat.

The agent can also start the interview on its own when you describe a new project or a larger feature that is still vague. You can always decline.

## Why it works this way

- **Interview first, build in a new session.** This is the workflow the [Claude Code docs](https://code.claude.com/docs/en/best-practices) suggest when you don't know exactly what you want yet.
- **Specific questions and a closing summary.** In a [study of 28 student teams](https://par.nsf.gov/servlets/purl/10105611) interviewing a customer, 21 asked vague questions and 19 ended without summarizing what they had heard.
- **Few questions that matter.** In [one experiment](https://arxiv.org/abs/2604.14624) with coding tasks and simulated users, a model that asked 3 questions on average did as well as one that asked 5. The skill asks only when your answer would change the spec.
- **Comparisons are not requirements.** When you explain something by comparing it to something else, it asks which part matters. Otherwise an agent can end up building the comparison instead of the thing.
- **A diagram in every spec.** The Mermaid diagram is there because it gives you the vision quickly: you see the whole project at a glance before you read the details.

This is a first version. If a question felt pointless, leading or missing, please open an issue.

Not affiliated with Anthropic or OpenAI.

## License

[MIT](LICENSE)
