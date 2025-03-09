- <a href="#how-do-i-become-more-productive-with-intellij">How do I become more productive with Intellij?</a>
- <a href="#what-was-wrong-with-the-old-website">What was wrong with the old website?</a>
- <a href="#why-isnt-my-linter-formatting-the-code">Why isn't my linter formatting the code?</a>
- <a href="#why-isnt-intellij-restarting-the-application-after-changes">Why isn't IntelliJ restarting the application after changes?</a>
- <a href="#how-do-i-fix-application-context-load-failure-in-the-tests">How do I fix application context load failure in the tests?</a>

## How do I become more productive with Intellij?

One of the most effective ways to increase coding speed in the project is to become proficient with the IntelliJ key bindings that are most useful to you. Numerous cheat sheets are available for this purpose, such as [this one](https://resources.jetbrains.com/storage/products/intellij-idea/docs/IntelliJIDEA_ReferenceCard.pdf) by JetBrains. It's advisable to identify the actions you use most frequently and consult the cheat sheet whenever you find yourself thinking, "This could be done faster".

Additionally, keep in mind that you have the flexibility to remap keys by navigating to `File | Settings | Keymap`.

## What was wrong with the old website?

The previous website has effectively fulfilled its purpose for many years. However, we have reached the conclusion that it has become outdated, and our members no longer wish to continue working with the existing technology stack. This decision is compounded by other issues we have encountered with dependencies and is aligned with the motivations discussed in [[What is the website for?]].

## Why isn't my linter formatting the code?

There could be various reasons for the issues you're encountering, but the most probable causes are either the absence of the correct plugin or misconfigured formatting preferences. To resolve your problems, please read [this section](https://github.com/NIAEFEUP/website-niaefeup-backend/wiki#linting) carefully for guidance on potential solutions.

## Why isn't IntelliJ restarting the application after changes?

Encountering this issue during project setup is fairly common. To address it:

1. First and foremost, carefully read through [this section](https://github.com/NIAEFEUP/website-niaefeup-backend/wiki#running) for potential fixes and follow the instructions provided.

2. If the problem persists, consider exploring some solutions outlined in [this thread](https://stackoverflow.com/questions/12744303/intellij-idea-java-classes-not-auto-compiling-on-save).

3. If none of the suggested solutions resolve the issue, you can always manually restart the application by pressing `Shift + F10`.

## How do I fix application context load failure in the tests?

If you are positive this is not due to changes in your code, delete the `website-be-h2-db.mv.db` file in your `/home` folder, and re-run the tests.