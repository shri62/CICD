CI/CD Reflection
1. The "Why"
The biggest reason to use CI/CD is that releases become safe and the same every time. Today a person has to remember every step, and one forgotten step already crashed our site. A pipeline does every step in the same order each time, so it can't forget.

For the product: Tests run automatically, so bugs get caught before users see them.
For the team: Developers spend less time on manual releases and fixing crashes. They have more time to build new features.
_____________________________________________________________________________________________
2. The "How": CI vs. CD
Continuous Integration (CI): Every time a developer pushes code, the computer builds it and runs the tests. This checks that the new code works with the rest of the project.
Continuous Deployment (CD): If the tests pass, the computer puts the code on the server and restarts the app by itself.
Where CI ends and CD begins: CI ends when the build and tests pass. CD begins right after, when the passing code is sent to the server.

Push code → Build → Test (CI ends) → Deploy (CD starts)
________________________________________________________________________________________________
3. Tool Comparison
I recommend GitHub Actions. The article gives these reasons:

Easy setup if you already use GitHub. The article says setup is instant. You add a file in .github/workflows and you're done. The startup already uses GitHub, so there is nothing new to install.
Free for small teams. GitHub Actions gives 2,000 free Linux minutes per month. The article names it the cost winner for startups that stay in the free tier. GitLab CI gives only 400 free minutes. Jenkins costs $0 for the software, but the article says you still pay for servers, plugins and DevOps hours.
Many ready-made tools. The Marketplace has 13,000+ actions the team can reuse instead of writing everything from scratch.
__________________________________________________________________________________________________
4. Flexibility vs. Simplicity
Jenkins is better when a company has old systems and needs full control. The article's example is a legacy team with on-prem servers and Java 8.

For example, a company's app runs on its own servers, and its rules say the code can't go to an outside cloud. GitHub Actions is built for the cloud, so it doesn't fit. Jenkins can run on the company's own machines. It also has 3,000+ plugins, so it can connect to almost any tool. It costs more to maintain, but it is the only option that follows the company's rules.
_________________________________________________________________________________________________
5. Personal Connection
In my rest-countries project (React + TypeScript), one manual step was running npm run build on my own computer before pushing my code. This command checks for type errors and builds the final site. I had to remember to run it every time, and I had to read the terminal output myself to see if something broke. If I forgot, a broken version could be pushed and deployed.

A CI/CD pipeline with GitHub Actions would do this automatically. On every push, it would install the packages, run the type check and build, and show a green check or red X on GitHub. If the build passes, it could deploy the site. This would save time and make sure broken code never goes live, even when I forget. It is the same kind of forgotten-step mistake that caused the outage in the scenario.
