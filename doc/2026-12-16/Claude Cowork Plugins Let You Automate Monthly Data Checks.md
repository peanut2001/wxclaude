# Claude Cowork Plugins Let You Automate Monthly Data Checks

- 来源: 未知
- 发布时间(UTC): 2026-12-16 03:13:00
- 原文链接: https://www.geeky-gadgets.com/anthropic-claude-cowork-5-5-tutorial/

----

Title: Claude Cowork Plugins Let You Automate Monthly Data Checks

URL Source: http://www.geeky-gadgets.com/anthropic-claude-cowork-5-5-tutorial/

Final URL: https://www.geeky-gadgets.com/anthropic-claude-cowork-5-5-tutorial/

Published Time: 2026-12-16T11:13:00+00:00

Markdown Content:
![Image 1: Anthropic Claude Cowork program packaging multiple prompts into reusable plugins](https://www.geeky-gadgets.com/wp-content/uploads/2026/12/claude-cowork-5-5-plugins-guide.webp)

Reusable data checks and monthly reports can be built by asking **Claude Cowork** to create skills and package them into a plugin. It’s an AI workspace that can analyze the files in a folder you choose. Mo Chen found that the reporting workflow could produce an **HTML report** you can open in a browser, alongside a summary and notes on data issues. Below you’ll learn how to define each Claude skill’s instructions, bundle the saved skills into a plugin and request a report from a fresh chat.

## Claude Cowork: Turn Repeat Prompts Into Plugins

**TL;DR Key Takeaways :**

*   Claude Cowork requires a paid subscription, with Claude Pro as the minimum.
*   Saved skills preserve instructions for reuse, while plugins bundle skills with components such as connectors, slash commands and sub-agents.
*   The Data Check skill reads available data dictionaries and metric definitions, then checks data health before answering questions.
*   The Monthly Report skill compares revenue, order count and average order value with the preceding month for the top five countries.
*   In the tutorial, a plain-language request for the October 2026 report triggered the plugin and produced an HTML report.

**Claude Cowork** lets you save instructions for work you want to repeat, so you do not have to write the same request in every chat. Anthropic introduced plugins to combine skills with other components, including connectors, slash commands and sub-agents.

Cowork is available on paid Claude subscription plans, with Claude Pro as the minimum and no Max subscription required. Opus 5.5 with medium effort is recommended and, in Chen’s view, is more than sufficient for this exercise, though he suggests Sonnet would also suffice for small datasets. For the workflow below, you can start with individual questions, save two skills and bundle them into a plugin.

## Prepare the Data and Ask Claude

Start a new Cowork chat and select the folder containing the data you want to analyze. Choose **Always allow** to make it the working folder for the session.

For the tutorial’s fictional store dataset, customer and order records sit alongside reference documents that give Claude context before it calculates anything:

*   **Customers CSV:** Contains customer records.
*   **Orders CSV:** Contains order records.
*   **Data dictionary:** Describes the data in the folder.
*   **Metric definitions:** Defines the metrics used for analysis.

Ask Claude to read the data dictionary and metric definitions, then explain what the data contains and what questions you can ask about it. A follow-up prompt can request revenue by month and a chart; in the tutorial, Claude returned a table and bar chart and flagged recent orders that had not yet completed.

A **single prompt**, much like a Google Search, suits a one-off question, but you need to enter the instruction again to repeat it. Chen considers reusability the biggest difference among prompts, skills and plugins: a saved skill keeps the instruction for later use.

## Create a Data Check Skill

Ask Claude to create a skill called **Data Check**. Specify that it should read any data dictionary and metric definitions Markdown files before analysis, run a quick health check, list the main issues in one line each, and then answer your question.

Tell Claude to keep the skill general and use whichever dictionary and definitions files are in the working folder. This is intended to make it reusable with new datasets rather than tying it to the first folder.

Claude creates the skill for you to inspect, and its contents may differ from one user to another. Review and adjust it if needed, then select **Save**; you can find it through **Plugins**, **Skills**, **My Skills** and All.

## Create a Monthly Report Skill

Return to the chat and ask Claude to create a second skill called **Monthly Report**. Specify the figures, comparisons and output format you want each time you request a report.

For the store-data workflow, the skill asks for revenue, order count and average order value for the requested month, compared with the preceding month, for the top five countries. It also asks for one chart that marks an unfinished month and a three-sentence summary.

Ask Claude to put the final files in a reports folder and, as with the data check, use whichever data dictionary and metric definitions are present. Save the generated skill, then save it again from the expanded details page; it appears under Plugins, Skills and **All Skills**.

## Bundle the Skills Into a Plugin

With both skills saved, ask Claude to bundle Data Check and Monthly Report into one plugin, which Chen considers an advanced, agentic approach suited to more complex workflows. Creating plugins through the interface has improved considerably, and Chen suggests that building and failing quickly can lead to success through iteration. The tutorial calls the plugin **Data Analysis Toolkit**, but you can choose another name for it and its skills.

You can state in the request that you want to install the plugin and share it with your team. Claude packages the skills, after which you can save the plugin and find it under Plugins and **Toolkit**.

## Run the Plugin From a New Chat

Start another Cowork chat and connect the data folder. You can then request a report in plain language, such as “Give me the October 2026 report,” without naming the plugin.

For that request, Claude loaded the monthly report skill, read the metric definitions, called the plugin and performed a health check. It returned key numbers, a three-sentence summary and the data issues it handled, then added an **HTML report** to the folder that you could open in a browser.

The useful idea, in our view, is the final step: asking for “the October report” in plain words and letting saved skills do the rest. Writing the instructions once, then dropping the prompting, is what makes this more than a clever chat. We think a saved skill can repeat a mistake as easily as a good habit. Check its output against the raw data before sharing the plugin with a team, and re-read the skill’s instructions whenever your data changes.

The main work is defining the reporting routine you want to reuse, rather than composing each month’s request from scratch. You can carry that routine across datasets, though getting the plugin working smoothly takes time and practice. If you regularly analyze new datasets, building a reporting plugin in Claude Cowork is a good project to try for turning recurring requests into reusable work.

Here are more detailed guides and articles that you may find helpful on Anthropic Claude Cowork.

*   [12 Claude Cowork Tips for Projects, Folders and Skills](https://www.geeky-gadgets.com/hidden-claude-cowork-tricks/)
*   [How to Use Claude Cowork for Files, Web Tasks and Plugins](https://www.geeky-gadgets.com/claude-cowork-automations-guide-2026/)
*   [Claude Cowork Easily Automates Local File & Folder Tasks on macOS](https://www.geeky-gadgets.com/automated-receipt-tracking/)
*   [12 Claude Features for Automating Everyday Workflows](https://www.geeky-gadgets.com/claude-features-workflow-automation/)
*   [Claude Cowork vs OpenAI Codex: Files, Automation and Pricing](https://www.geeky-gadgets.com/claude-cowork-vs-openai-codex/)

Media Credit: [Mo Chen](https://www.youtube.com/watch?v=GYKtFD-bjoo)

Filed Under: [AI](https://www.geeky-gadgets.com/category/artificial-intelligence/), [Guides](https://www.geeky-gadgets.com/category/guides/)

**Disclosure:** Some of our articles include affiliate links. If you buy something through one of these links, Geeky Gadgets may earn an affiliate commission. Learn about our [Disclosure Policy](https://www.geeky-gadgets.com/disclosure-policy/).