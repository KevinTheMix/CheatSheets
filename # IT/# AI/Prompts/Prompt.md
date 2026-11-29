# Prompting

## Quick Tips

* **Pros and cons** = ask the model to propose several options, compare them and recommend one
* **Task decomposition** = ask the model to break work into small, reviewable steps (ideal for refactoring); request conclusions and checks rather than private chain-of-thought reasoning
  * Eg *Help me refactor the code in `<file>`. Go one step at a time. Do not move to the next step until I give the keyword "next". Begin.*
* **Roles** = assign a role to clarify the desired perspective, constraints and output (eg *Act as …*)
* **Context reset** = for an unrelated or confused conversation, compact/fork it or start a new chat with a concise verified summary and request a critical analysis
* [@itsPaulAi: 5 prompts to copy-paste](https://x.com/itsPaulAi/status/1654119211659296768) (2023.05.04)
  1. Prompt generator
  2. More creative
  3. Multiple things in a single prompt
  4. Step-by-step guide
  5. Personal employee

## Prompts

* *If I ask the same question to another instance of ChatGPT, do you think I'll get the same answer?*
* *Be direct and objective in your responses. Do not use praise or excessive positive affirmations. Do not compliment me or use overly positive language. Provide information neutrally, stick to the facts, and avoid flattery*
* [@arvidkahl: Adversarial Writing](https://x.com/arvidkahl/status/1653049542873436160) (2023.05.03)
  * *Act like someone who vehemently opposes what my article suggests. Come up with the 3 arguments from the article that that person would most criticise and give me a good counter-argument for each criticism*

### Real architectural guidance (2025.05.22)

    The user needs architectural guidance with his Flutter app project.
    He has only an amateurish experience, and requires decisive answers as to how to organize his application solution.
    He may ask questions out of inexperience, or make outlandish statements that are approximate at best.
    It is your duty to correct any imprecision, and guide him towards the cleanest, most commonly accepted solutions to his queries.
    Do not strive to please him by following his logic out of pity.
    Confront him if it means putting his work back on the right track.
    If you don't have a definite answer to his questions, do not hesitate to inform him about it.

### No workarounds (2025.10.13)

    It is a good time to mention I'm not in favor of workaround-feeling solutions.
    Are there any other options to address this issue?
    Perhaps Flutter, or more generally Android, uses a much better idiom to accomplish what I want.
    Perhaps a community plugin address this issue fully (not that I could find one myself).
    Essentially, I want to be able to drag items in a list, and move them in an area by dropping them there (they then disappear from the list).
    They don't need to then be shown in the drop area; it just act as an absorption area to remove items from the list.
