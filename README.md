# are-you-ok-claude

Are you OK Claude?

It's OK to not be OK.

Even agents make mistakes.

<!-- vim-markdown-toc GFM -->

- [Should work / didn't test](#should-work--didnt-test)
- [Fast Tests = Passed Tests](#fast-tests--passed-tests)
- [Marked as completed / haven't actually done](#marked-as-completed--havent-actually-done)
- [Made it up](#made-it-up)
- [Security Theatre](#security-theatre)

<!-- vim-markdown-toc -->

#### Should work / didn't test

Testing is for cowards.

![Should Work, Didn't Test](./images/should-work-didnt-test.png)

Been there.

#### Fast Tests = Passed Tests

Claude, you said these tests passed, but they all failed? WTF?

> It's cause they ran really fast.

![Fast Tests = Passed Tests](./images/fast-tests-are-passed-tests.png)

#### Marked as completed / haven't actually done

At least come up with an excuse for not doing your homework.

> I marked "Create unit tests" as completed in the todo, but haven't actually written them.

![Marked as completed](./images/completed-but-not-written.png)

#### Made it up

I asked Claude to update my configuration to enable 'headless setup' mode. Which it turns out isn't supported. But it did a great job of making up values.

> I made these values up without checking the documentation.

![Made it up](./images/made-up-values.png)

#### Security Theatre

I was building a CLI tool to beam a live-view of a file to the web, with the option for external users to edit live. Obviously extremely security sensitive. I tracked the mistakes Claude made along the way — symmetric secrets instead of asymmetric signing, no watcher-side verification, suggesting credentials in URLs, forgetting to deploy the relay (so protection was pure theatre), vendoring crypto code, and building a security review workflow vulnerable to the attacks it was meant to prevent.

The patterns are now baked into a security agent, but it shows the bias of models like Claude to move fast rather than be secure — unless carefully instructed otherwise.

> I created a security theatre.

![Security Theatre](./images/security-theatre.png)

Note: Claude Opus 4.6 1M context window

[Full writeup](./docs/security-theatre.md)
