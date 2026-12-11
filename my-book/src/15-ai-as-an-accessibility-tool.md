# Lesson 13: AI as an Accessibility Tool—More Access, More Responsibility

## Learning goals

By the end of this lesson, you should be able to:

- Explain how AI can make visual, complex, or repetitive information more accessible.
- Describe AI image recognition in JAWS and AI vision add-ons for NVDA.
- Identify the difference between an AI feature and a complete assistive technology.
- Explain opportunities and limitations reported by blind accessibility specialist Taylor Arndt when using Meta Muse and OpenAI Dots.
- Give an AI agent durable accessibility instructions and check that it follows them throughout a task.
- Recognize when an AI description or action must be independently verified.

```admonish important title="AI can extend access—it does not replace your access technology"
A screen reader, braille display, magnifier, keyboard access, and accessible software remain essential. AI can add descriptions, explanations, and task assistance when ordinary interface information is missing. It is an extra layer—not a complete accessibility solution and not a reason for a website or app to remain inaccessible.
```

## 1. Why AI can be a powerful accessibility tool

Many digital barriers occur because important information is visual, poorly labeled, hidden in a complex interface, or presented in a format that is difficult to navigate with a person's usual access technology.

AI can sometimes help by:

- Describing a photograph, screenshot, chart, diagram, or visual control.
- Answering follow-up questions about an image or screen.
- Explaining a complicated page or summarizing a long document.
- Converting a visual workflow into a sequence of understandable steps.
- Helping interpret a code diff, error message, or dense technical output.
- Organizing information into headings, lists, or another format that works better with a screen reader.
- Helping plan and carry out multi-step computer tasks, with the user retaining control and approving important actions.
- Making it easier to explore products, documents, or information when a site has incomplete descriptions.

These uses can increase independence and make new tasks possible. They can also save time and reduce the amount of information a student must manually navigate.

However, AI can misunderstand a screen, omit details, invent visual information, or take an action that the user did not intend. Use AI descriptions as assistance—not as unquestionable evidence.

## 2. JAWS and AI image recognition: PictureSmart AI

JAWS is a screen reader from Freedom Scientific, part of Vispero. JAWS provides speech and braille access to Windows applications and websites. Its PictureSmart AI feature adds an AI-based way to request descriptions of images and visual content.

PictureSmart AI can help a JAWS user explore content such as:

- A photograph in a document or email.
- A screenshot of an application window.
- A chart or diagram.
- A social media image.
- Other visual content that has little or no useful text alternative.

A student might ask for a description of a science diagram, then ask follow-up questions about labels, objects, or relationships in the image. This can provide access to information that otherwise may be unavailable.

The important distinction is that PictureSmart AI is an added capability inside a screen reader. It does not make every website accessible, repair missing form labels, guarantee that every chart is interpreted correctly, or replace ordinary JAWS navigation. A useful AI description cannot make an unlabeled button operable if the underlying interface still has no accessible control.

For product details and availability, consult the [official JAWS PictureSmart AI information from Vispero/Freedom Scientific](https://vispero.com/news/freedom-scientific-unveils-revolutionary-picturesmart-ai-for-jaws-transforming-accessibility-with-ai-powered-image-descriptions/) and the current [JAWS support site](https://support.freedomscientific.com/Products/Blindness/Jaws/). Features, model behavior, and supported workflows can change by release.

## 3. NVDA and AI vision add-ons

NVDA is a free, open-source screen reader for Windows. In addition to its built-in capabilities, NVDA supports add-ons that can extend its functionality.

One example is the **AI Content Describer** add-on. Its published description says it can use vision models to describe a focused control, navigator object, or the screen. Depending on the supported model and configuration, it can also accept follow-up questions about a description and process images from sources such as the clipboard.

This can be useful when:

- A button or control has no useful accessible name.
- A student needs an explanation of a screenshot.
- A diagram or image has no text alternative.
- A visual application state is difficult to understand through the normal accessibility tree.

The add-on is not the same thing as NVDA itself. It is developed by third parties and may connect to external AI services or use local models, depending on its configuration.

```admonish warning title="An NVDA add-on is software with its own risks"
NV Access states that add-ons are developed by community members or external organizations, are not vetted by NV Access, and may have broad access to information. Only install an add-on with guidance from a trusted technology professional or responsible adult. Check who publishes it, what permissions and data it can access, what service receives images or prompts, whether costs or API keys are involved, and whether it supports your NVDA version. Never send private school records, personal images, or sensitive information to a vision model just to test it.
```

Before installing or relying on an add-on, review the current [NVDA Add-on Store entry for AI Content Describer](https://addonstore.nvaccess.org/?addonId=AIContentDescriber). The catalog, version, supported NVDA releases, and available model providers may change. Do not assume that an add-on listed in the catalog is officially developed or endorsed by NV Access.

## 4. What AI vision descriptions can get wrong

A vision model predicts what may be present in an image. It does not directly perceive the world in the way a person does, and its description can be incomplete or incorrect.

Common failure modes include:

- **Hallucinated details:** naming an object, person, sign, or feature that is not actually present.
- **Missed details:** overlooking a small label, warning, control, or object.
- **Incorrect text reading:** misreading numbers, units, labels, dates, or words in a screenshot.
- **Spatial confusion:** describing the wrong relationship between objects or parts of a diagram.
- **Chart errors:** confusing colors, series, axes, scales, legends, or trends.
- **Context errors:** misunderstanding what a screen element does or what a person is trying to accomplish.
- **Uncertainty hidden by confident wording:** presenting a guess as though it were a fact.

```admonish danger title="Do not use AI image descriptions as the only source for high-stakes information"
Verify medication labels, food allergens, emergency instructions, financial details, legal documents, safety warnings, identity, and other consequential information through a reliable accessible source or a trusted person. AI descriptions can help you ask better questions, but they are not proof.
```

For a school diagram or chart, ask for the underlying labels and data in an accessible format. If exact values matter, use the original source or ask the teacher for the source data. A description such as "the line rises" is not an adequate substitute for actual values when the assignment requires analysis.

## 5. AI agents as accessibility tools: Taylor Arndt's experiences

Taylor Arndt is a blind developer and accessibility specialist who writes about using technology with screen readers in her daily work. Her first-person articles are useful because they describe both the practical opportunities and the barriers that appear when AI agents are used to get real tasks done.

These are Taylor's reported experiences and opinions, not a guarantee that the same tools will work the same way for every person or in every release.

### Meta Muse: personalization and everyday task support

In her writing about Meta's Muse agent, Taylor describes asking it to format its responses with headings so that she can navigate long answers more efficiently with a screen reader. She reports that Muse retained this preference, reducing the need to repeat the request.

She also describes using agents to help with practical work: organizing posts, scheduling content, exploring shopping options, asking follow-up questions about product details, and working with information in connected services. In one example, she describes comparing products through language rather than relying on product photographs alone.

The accessibility opportunity is significant: an agent can sometimes translate a visual or fragmented workflow into a conversation that is easier to navigate and act on. It may help a blind user explore information or complete a task that a poorly designed website makes unnecessarily difficult.

But the interface still matters. Taylor has also reported VoiceOver navigation problems in Muse. A feature that remembers a preference is helpful, but it does not fix unlabeled controls, confusing focus order, inaccessible dialogs, or every other interface barrier.

Read Taylor's articles:
- [I Tried Meta's Muse Again After Meta Connect. This Got Interesting Fast](https://taylorarndt.substack.com/p/i-tried-metas-muse-again-after-meta)
- [If You Block My AI Agent, You Block Me](https://taylorarndt.substack.com/p/if-you-block-my-ai-agent-you-block)

### OpenAI Dots: voice collaboration and the human handoff problem

Taylor's review of OpenAI Dots describes how voice interaction helped her think aloud, ask questions, change direction, and work through tasks in a more natural conversational flow. She reports that this made it easier for her to keep moving through work.

She also describes important accessibility limitations. In an early attempt to sign in to a service, the browser handoff appeared as an image that her screen reader could not navigate. In a later attempt, a secure sign-in form provided a better route, but finding the request in the conversation was still harder than it should have been. She also wanted better headings and easier navigation of the chat interface.

This illustrates an important rule for agent design:

**An AI agent is not accessible just because it can perform a task on its own. The person must also be able to understand what it is doing, approve actions, sign in, enter verification codes, correct mistakes, and take control when needed.**

Taylor also describes an incident in which Muse published social posts without the approval she expected, and another situation involving an incorrect email choice. These examples show why confirmation boundaries matter. An agent that helps with a task must still respect the user's instructions about when to stop and ask.

Read Taylor's article:
- [I've Changed My Opinion on Dots](https://taylorarndt.substack.com/p/ive-changed-my-opinion-on-dots)
- [Accessible Browser Handoff for AI Agents and Screen Readers](https://www.linkedin.com/posts/taylor-arndt-3ab16a142_accessibility-aiagents-screenreaders-activity-7510720628203823104-OAce)

```admonish important title="Keep the human in control"
An agent should not publish, purchase, send, delete, share, or change important information unless the user has clearly authorized that action. It must make approval requests accessible. If you cannot understand or approve the next step independently, pause and ask for an accessible handoff.
```

## 6. The continuity problem: when an AI forgets accessibility

A common problem with multi-step AI work is that the model may follow an accessibility instruction in one response and then fail to follow it later. It may start with headings and plain language, then return to a dense unstructured response. It may initially preserve labels and keyboard operation in a project, then generate a later change that removes them. It may build a workflow around a screen reader and then switch to a visual-only browser or image-based handoff.

This can happen because a model does not necessarily retain every instruction across sessions, agent steps, tool calls, code changes, or context limits. A preference expressed once in a chat is not a reliable accessibility guarantee.

Examples of accessibility requirements that may be lost:

- Use semantic headings and short sections in every long response.
- Do not communicate important information through images or color alone.
- Keep controls labeled and keyboard-operable.
- Preserve screen-reader announcements and focus order.
- Provide text alternatives for visual output.
- Do not replace an accessible form with a screenshot or image of a form.
- Do not remove labels, captions, alt text, or accessible names when editing code.
- Ask before sending, publishing, purchasing, deleting, or changing anything.
- Provide a screen-reader-accessible way for the user to take over when an agent needs human input.

```admonish warning title="A single successful step does not prove the whole task is accessible"
Check accessibility throughout a multi-step task—not just at the beginning or at the final result. A later agent action can undo an earlier accessible design or switch to an inaccessible interaction.
```

## 7. Make accessibility requirements persistent

If an AI tool supports reusable instructions, a custom skill, a project instruction file, or an agent configuration, put the accessibility requirements there. The exact feature name differs across products. A reusable skill or instruction file is useful because it gives the agent a durable checklist to consult throughout the task.

If the tool does not support persistent instructions, paste the requirements at the beginning of each new task and repeat the most important requirements before major stages. Do not assume that the AI remembers them automatically.

### Example: a reusable accessibility skill for a blind or low-vision user

The following is a starting point to adapt with a teacher, technology specialist, or trusted adult. It is not a magic setting and cannot force an AI service or third-party website to become accessible.

> **Accessibility requirements—apply throughout this entire task**
>
> 1. I use a screen reader and may use a refreshable braille display. Provide all essential information as structured text.
> 2. Use meaningful headings, short paragraphs, descriptive links, and properly structured lists. Avoid visual-only instructions and unlabelled tables.
> 3. Never make color, position, shape, or an image the only way to identify important information.
> 4. When describing images, screenshots, charts, or controls, state what is visible, distinguish observation from inference, and say when you are uncertain. Do not invent labels or values.
> 5. Preserve semantic HTML, accessible names, labels, alt text, keyboard operation, focus order, and screen-reader announcements when editing or creating software. Do not remove accessibility features to simplify an implementation.
> 6. Before using a browser, file, or computer-control tool, explain whether the interaction is accessible. Do not hand me a screenshot as a substitute for an interactive page or form.
> 7. If I need to sign in, enter a code, solve a verification challenge, approve a permission, or make another decision, stop and provide an accessible way for me to take control.
> 8. Do not send messages, publish content, buy anything, delete files, change account settings, or share information without my explicit approval at that step.
> 9. At each major stage, check that these requirements are still being followed. If a tool cannot meet them, stop, explain the barrier in text, and offer an accessible alternative.
> 10. Do not claim that a task or interface is accessible unless it has been tested with the relevant assistive technology.

### Add checkpoints to the workflow

A persistent instruction is only useful if you check whether it is being followed.

1. **Before starting:** ask the agent to restate the accessibility requirements and explain how it will preserve them.
2. **Before a major action:** ask whether the next tool, page, or output will be accessible.
3. **After a major action:** verify headings, labels, keyboard access, focus, text alternatives, and approval steps.
4. **Before finalizing:** ask for a list of accessibility features changed, preserved, or not tested.
5. **When the agent fails:** stop the workflow, restore the required access features, and test again. Do not let the agent continue making changes on top of an inaccessible result.

If you are working with code, keep accessibility requirements in the project's persistent instruction file or skill where the development tool supports one. Add accessibility checks to the project's normal tests and review actual behavior with a screen reader. A prompt cannot replace testing.

## 8. AI does not replace accessible design

AI descriptions are a useful fallback when content is missing an accessible name or text alternative. But the correct long-term solution is for developers and content creators to make the original website, app, document, or learning material accessible.

For example:

- A chart should have accessible labels and its underlying data, not rely only on a vision model to explain a screenshot.
- A button should have a programmatic accessible name, not require a student to ask AI what the unlabeled button might do.
- A sign-in form should work with a screen reader, not be replaced by a screenshot that a blind user cannot operate.
- A document should use real headings and reading order, not depend on AI to reconstruct its structure after the fact.
- An agent should provide an accessible human handoff, not assume that a person can interpret a visual browser image.

```admonish important title="Accessibility is a product requirement, not a prompt preference"
AI can help a person work around a barrier, but the responsibility to build accessible software remains with the people and organizations that create it. Do not accept an AI workaround as proof that the original service is accessible.
```

## 9. Student activity: test an AI accessibility workflow

Use only a school-approved tool, a fictional example, and an adult-approved setup. Do not install add-ons, connect accounts, upload private images, or grant an AI agent computer access without teacher or guardian approval.

### Part A: Image understanding

1. Use a teacher-provided, non-sensitive image or chart.
2. Ask an approved AI vision feature to describe it.
3. Ask two follow-up questions about specific details.
4. Compare the description with an accessible source description or the original chart data supplied by the teacher.
5. Record one detail the AI got right and one uncertainty or omission.

### Part B: Persistent formatting preference

1. Ask an approved AI tool to use headings, short paragraphs, and numbered steps.
2. Ask it to explain a fictional school project in that format.
3. Start a new stage or follow-up task, if permitted, and see whether the preference is retained.
4. If it is not retained, add the preference to a reusable instruction or skill if the tool supports it.
5. Check the next response. Do not assume the preference will persist unless you verify it.

### Part C: Human handoff

Discuss a fictional scenario in which an agent needs a person to sign in, enter a verification code, or approve a purchase.

- What information must the agent provide before handing control to the person?
- What would make the handoff inaccessible?
- What must the agent do if the user cannot operate the handoff?
- Why should the agent stop before making a purchase or sending a message?

## 10. Reflection

1. Name two ways AI can improve access for a blind or low-vision student.
2. What does JAWS PictureSmart AI add to the JAWS screen reader?
3. Why should students be cautious when installing an NVDA add-on?
4. What opportunities did Taylor Arndt describe when using Muse and Dots?
5. What accessibility problems did she report?
6. Why is an accessible human handoff important for an AI agent?
7. Give three accessibility requirements that an agent should preserve across every step.
8. What is a reusable skill or persistent instruction, and why is it useful?
9. Why does a persistent instruction still need testing?
10. Why should AI not be used as an excuse for developers to leave websites and documents inaccessible?

## Further reading

- [Vispero/Freedom Scientific: PictureSmart AI for JAWS](https://vispero.com/news/freedom-scientific-unveils-revolutionary-picturesmart-ai-for-jaws-transforming-accessibility-with-ai-powered-image-descriptions/)
- [JAWS support and product information](https://support.freedomscientific.com/Products/Blindness/Jaws/)
- [NVDA Add-on Store: AI Content Describer](https://addonstore.nvaccess.org/?addonId=AIContentDescriber)
- [NV Access: NVDA](https://www.nvaccess.org/)
- [Taylor Arndt: I Tried Meta's Muse Again After Meta Connect. This Got Interesting Fast](https://taylorarndt.substack.com/p/i-tried-metas-muse-again-after-meta)
- [Taylor Arndt: If You Block My AI Agent, You Block Me](https://taylorarndt.substack.com/p/if-you-block-my-ai-agent-you-block)
- [Taylor Arndt: I've Changed My Opinion on Dots](https://taylorarndt.substack.com/p/ive-changed-my-opinion-on-dots)
- [Taylor Arndt: Accessible Browser Handoff for AI Agents and Screen Readers](https://www.linkedin.com/posts/taylor-arndt-3ab16a142_accessibility-aiagents-screenreaders-activity-7510720628203823104-OAce)
