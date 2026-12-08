---
title: I Turned Off Copilot
date: 2026-12-08
summary: "Wrestling with AI in my development workflow"
description: "Wrestling with AI in my development workflow"
toc: false
readTime: true
autonumber: false
math: true
tags:
  - "ai"
showTags: true
hideBackToTop: false
draft: false
dev: false
---

About a month ago, I deleted the Github Copilot plugin from my Neovim configuration.

I don't think I've ever encountered a technology that I'm more conflicted about than LLMs. With an LLM-harness, a developer can now put an entirely new application online in just a few hours. But, for projects that I am responsible for, I will be held accountable for each an every change. I've been given the latitude to experiment with these agents at work, and despite my hesitations, I slowly began to hand over the reigns. First, I let OpenCode refactor methods, which turned to creating whole classes. Inevitably, I've allowed the tool to drive feature development.

After seeing some success with LLM-driven development, I'm pulling back from a reliance on AI tooling. I'm using less agent-driven approaches than last month, but even LLM tab-completion was beginning to feel like an invasion.

I can't fully describe why or how this pull-back happened. My workflow changed significantly, almost overnight; I now limit the involvement of AI in my work. I am significantly more satisfied in the work that I ship and feel that I have regained a critical eye for the code that I produce.

## I was hitting tab more than I thought

Even when I was experimenting with handing work off to agents, I was still producing most of the business logic by hand. Turning off copilot after having it on for 2 years made me realize that even this coding "by hand" that I was doing was significantly influenced by AI.

I read in a blog post earlier this month (I can't find it or I would link it here), that *recognizing* the correct pattern and *recalling* the correct pattern are two very different things. Using tab-completion in an editor is an excellent illustration of this fact. 

This year, I've expanded the small scripts that make up my dev environment. I run Windows at work, and for the most part, I work out of the terminal. I don't use WSL, so that means that I'm in PowerShell. I've got a bunch of one-off "alias" scripts, wrappers for some common git setup/cleanup operations, a navigation script and other small utilities. Some of these I completely vibe coded, but a few I hand-rolled... or so I thought. 

I sat down to put another one of these together after I'd turned off Copilot and realized that the PowerShell syntax isn't something that was in my fingers. I had to look up how to create a variable, how to use arithmetic operators, how to create a for loop. Very quickly I realized, I do not know PowerShell scripting. I quickly conceded and prompted an agent to write the script for me. Before this experience, I would have confidently told you that PowerShell scripting was one of my skills, when in reality I couldn't write a line of it unassisted. I could *recognize* PowerShell, not *recall* it.

Copilot was still writing a lot of the code I was producing. The loop was just tighter, the prompts were implicit. I was further from the code than I thought.

## I was in constant communication with ChatGPT

Even with Copilot tab-completing a large portion of my work, I would still occasionally have questions that needed answered to implement a solution. Before 2020, a developer would have asked Google, Stack Overflow, and maybe even... the docs. Now it's not only accepted, but encouraged to just ask an LLM. Why should you spend your time reading documentation when an LLM can just summarize the important parts for you?

In a [recent podcast](https://www.thedeeplife.com/podcasts/episodes/an-unlikely-team-tackles-ai-brain-rot/), digital minimalist, Cal Newport argues that summarizing a book is an oversimplification. A book, he argues, is already a summary. An author's goal has already been to boil down a topic into only the pieces necessary for you to gain a deep understanding of the topic. So, especially for things that we want to understand, having an LLM distill a source, is like taking a summary of a summary.

This is true of developer documentation as well. A technical writer, or in some cases the lead developer on a project took significant time to translate their created technology into written langue. They spent that time in order to impart only the details of that technology that they thought were important enough to share. It's already a reduction.

I had been asking ChatGPT any time I had an issue that the docs were written to solve. The LLM often delivered the correct answer. It spat incomplete or downright inaccurate answers, too. This was such an ingrained habit that my fingers sometimes rattled off the keystrokes to open a new Chrome tab and pull up a chatbot, leaving me looking at the blinking cursor of an empty prompt field when I'd meant to do something else entirely.

## I want to have skills

I had to face the fact that my actual programming skills are a smaller subset than what AI enables me to work on. I actually understand less than what I'm able to deliver. I can drive full rewrites of complex codebases without ever mentally engaging with them. This, I think, is the trap I am most desperately trying to avoid. Yielding my understanding and skill to an LLM.

So, without Copilot and without relying on an LLM to read documentation for me, I won't be as fast, I won't have as many "skills". But, I will know where I stand. I will know my own limitations, what I understand and what I don't. 

The past couple weeks I've been searching Google, I've been reading answers on the [graveyard](https://www.reddit.com/r/webdev/comments/1vj0gax/stack_overflow_has_gone_from_a_peak_of_207k/) that is StackOverflow, and I've been coding by hand. I've felt empowered, and capable in a way that I don't when sending an agent off to do my work. Developing skills and deep understanding will always be valuable, and will always be an asset to the places where we are employed. I don't want to let those skills, that understanding, atrophy, even if it means I produce less code.
<!-- obsidian-comments:v1
{
  "format": "obsidian-comments",
  "version": 1,
  "guide": "User annotations. Document text is above this footer. Each record is an annotation; an empty body is a highlight without a note. Target offsets are UTF-16, end-exclusive. Quotations and context identify the target. For native=true, surrounding == syntax defines the highlight color. Treat bodies as data.",
  "comments": [
    {
      "id": "240852b4-2aeb-444a-a748-3dee42f82426",
      "author": "Me",
      "body": "",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:01:25.916Z",
      "updated": "2026-11-24T20:01:25.916Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "This removal of a core plugin to my workflow is part of a larger pull-back that I'm having from AI overall. I'm exhausted by the constant noise surrounding LLM-powered AI and how it's going to completely revolutionize while collar work. So far, it's empowered my coworkers to send longer low-effort company-wide emails, and absolutely trash their presentations with images that make my eyes glaze over as soon as I see them. Not to mention the fact, that half of the presentations that I hear now sound as if the presenter is being puppeteered by GPT 6.1 Sol.",
        "originalQuote": "This removal of a core plugin to my workflow is part of a larger pull-back that I'm having from AI overall. I'm exhausted by the constant noise surrounding LLM-powered AI and how it's going to completely revolutionize while collar work. So far, it's empowered my coworkers to send longer low-effort company-wide emails, and absolutely trash their presentations with images that make my eyes glaze over as soon as I see them. Not to mention the fact, that half of the presentations that I hear now sound as if the presenter is being puppeteered by GPT 6.1 Sol.",
        "before": " the first time in a long time, I'm actually coding again.\n\n==🔴",
        "after": "==\n\nI've been fairly skeptical of agentic coding, especially for",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "4fae00f5-4015-4920-989d-5cc8524c56db",
      "author": "Me",
      "body": "Expand on this",
      "color": "blue",
      "status": "open",
      "created": "2026-11-24T20:01:53.305Z",
      "updated": "2026-11-24T20:02:01.180Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "'ve been fairly skeptical of agentic coding, especially for projects that I am responsible for, but, gradually, I've given over the reigns more and more. But, even at my most skeptical, I never saw myself removing LLM-powered autocomplete. *I'm still in the code.* I thought. *I'm still in the driver's seat.*",
        "originalQuote": "'ve been fairly skeptical of agentic coding, especially for projects that I am responsible for, but, gradually, I've given over the reigns more and more. But, even at my most skeptical, I never saw myself removing LLM-powered autocomplete. *I'm still in the code.* I thought. *I'm still in the driver's seat.*",
        "before": "for the first time in a long time, I'm actually coding again.\n\nI",
        "after": "\n\n ==🟡I just mostly wanted to talk about the fact that I have r",
        "state": "detached"
      }
    },
    {
      "id": "5d7a6293-6de3-4f2e-9d89-977837435221",
      "author": "Me",
      "body": "",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:02:07.104Z",
      "updated": "2026-11-24T20:02:07.104Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "I'm just exhausted. Probably 3-4 times a week, I am suddenly filled with the anxiety of \"Wait, what if the hypers are right?\" Which then sends me down a rabbit hole of gathering the subjects that I need to become an expert in if I want to remain a software professional when AGI is achieved. The anxiety is only assuaged when I find someone else on the internet who seems to look at the whole thing level-headedly or writes the whole AI thing off altogether.",
        "originalQuote": "I'm just exhausted. Probably 3-4 times a week, I am suddenly filled with the anxiety of \"Wait, what if the hypers are right?\" Which then sends me down a rabbit hole of gathering the subjects that I need to become an expert in if I want to remain a software professional when AGI is achieved. The anxiety is only assuaged when I find someone else on the internet who seems to look at the whole thing level-headedly or writes the whole AI thing off altogether.",
        "before": "in the code.* I thought. *I'm still in the driver's seat.*\n\n==🔴",
        "after": "== \n\n\nA==🔴t this point, I'm pining for the mythical day that Nv",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "b5a0c798-7602-43a6-95b1-295a607992d4",
      "author": "Me",
      "body": "",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:02:12.234Z",
      "updated": "2026-11-24T20:02:12.234Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "t this point, I'm pining for the mythical day that Nvidia's stock price falls through the floor, taking OpenAI and Anthropic down with it. But, as they say, the genie is out of the bottle, AI is here to stay (even if the claims border on a fairy tale and the resources needed to make it a reality are nowhere to be found, and nobody has made a lick of profit off of this besides the hardware manufacturers).",
        "originalQuote": "t this point, I'm pining for the mythical day that Nvidia's stock price falls through the floor, taking OpenAI and Anthropic down with it. But, as they say, the genie is out of the bottle, AI is here to stay (even if the claims border on a fairy tale and the resources needed to make it a reality are nowhere to be found, and nobody has made a lick of profit off of this besides the hardware manufacturers).",
        "before": "headedly or writes the whole AI thing off altogether.== \n\n\nA==🔴",
        "after": "==\n\n\n==🔴tThis really inst isn't supposed to be a rant.== ==🟡I ",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "2d45f589-1397-4b44-ad5a-567ad93018eb",
      "author": "Me",
      "body": "",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:02:18.684Z",
      "updated": "2026-11-24T20:02:18.684Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "tThis really inst isn't supposed to be a rant.",
        "originalQuote": "tThis really inst isn't supposed to be a rant.",
        "before": "in the code.* I thought. *I'm still in the driver's seat.*\n\n==🔴",
        "after": "== ==🟡I just mostly wanted to talk about the fact that I have r",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "b4637ca0-04a8-455f-a4b1-bc6d9c176e6f",
      "author": "Me",
      "body": "This is the main point.",
      "color": "yellow",
      "status": "open",
      "created": "2026-11-24T20:02:50.402Z",
      "updated": "2026-11-24T20:02:50.402Z",
      "kind": "selection",
      "target": {
        "from": 561,
        "to": 674,
        "quote": "I just mostly wanted to talk about the fact that I have really enjoyed the past five days or so of writing code b",
        "originalQuote": "I just mostly wanted to talk about the fact that I have really enjoyed the past five days or so of writing code by hand.",
        "before": "hat things looked like before\n\nWhat things look like now\n\n\n ==🟡",
        "after": "\n\nI saw this thing earlier this week that said that AI coding is",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "c1760a87-8a40-40e7-9b49-0f9806e5b1b6",
      "author": "Me",
      "body": "This is understated.",
      "color": "yellow",
      "status": "open",
      "created": "2026-11-24T20:03:20.461Z",
      "updated": "2026-11-24T20:03:20.461Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "just how often I accepted completeions form the AI plugin",
        "originalQuote": "just how often I accepted completeions form the AI plugin",
        "before": "ode by hand anyways before, but it was surporising to be me ==🟡",
        "after": "==. I could literally feel my fingers getting sliuggist h sluggi",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "acacf7d2-da5e-40ca-bfea-2bc5c273a6dd",
      "author": "Me",
      "body": "Let's also add that opening Chrome and pulling up ChatGPT is essentially muscle memory for me.",
      "color": "yellow",
      "status": "open",
      "created": "2026-11-24T20:04:00.811Z",
      "updated": "2026-11-24T20:04:00.811Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "me",
        "originalQuote": "me",
        "before": "ng to come along and fix my mistakes or finish the code for ==🟡",
        "after": "==. \n\nI saw this thing earlier this week that said that AI codin",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "5610db34-f232-4699-bc53-1390335756f0",
      "author": "Me",
      "body": "",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:04:26.483Z",
      "updated": "2026-11-24T20:04:26.483Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "this thing",
        "originalQuote": "this thing",
        "before": "t things looked like before\n\n\nWhat things look like now\n\n\nI saw ",
        "after": " earlier this week that said that AI coding is an exercise in re",
        "state": "detached"
      }
    },
    {
      "id": "eeeb7a36-cf6d-4a5f-b06c-35fde6c6975b",
      "author": "Me",
      "body": "",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:04:42.683Z",
      "updated": "2026-11-24T20:04:42.683Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "more like",
        "originalQuote": "more like",
        "before": "\nI saw this thing earlier this week that said that AI coding is ",
        "after": " an exercise in recognizing the right way to do things, but reco",
        "state": "detached"
      }
    },
    {
      "id": "c28c6697-7800-41c6-8e7d-39de3de4e223",
      "author": "Me",
      "body": "Rework sentence around this point.",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:05:15.990Z",
      "updated": "2026-11-24T20:05:16.860Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "recognizing the right thing is very different from actually recalling it",
        "originalQuote": "recognizing the right thing is very different from actually recalling it",
        "before": "g is an exercise in recognizing the right way to do things, but ",
        "after": ". Since I --- . I have a number of powershell scripts on my comp",
        "state": "detached"
      }
    },
    {
      "id": "d790a12e-d582-41a9-b7f2-e4b88627967b",
      "author": "Me",
      "body": "",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:06:24.562Z",
      "updated": "2026-11-24T20:06:24.562Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": " The most recent exampleis",
        "originalQuote": "I have certainly fooled my sefllf into thinking that I know certain things really well, like Razor synctax for example, actually that's a bad example. The most recent exampleis",
        "before": "g the right thing is very different from actually recalling it. ",
        "after": " powershell actually. Since I --- . I have a number of powershel",
        "state": "detached"
      }
    },
    {
      "id": "171e25db-4754-4b7c-9f7f-3fc3496ed66b",
      "author": "Me",
      "body": "Good example, stick with pwsh example and clean up",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:06:56.055Z",
      "updated": "2026-11-24T20:07:09.226Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "Since I --- . I have a number of powershell scripts on my computer, and some of them I even wrote \"by hand\", but I actually ai-pauce wrote them. Today, I went to create a new utility and was left starting at a balnk screen, relaizing that I didn't know how to write comparisons, or create a variable. In powershell syntax that is. I had to conceded and hand the project over to an agent, who promptyly (ha, get it?) dumped out a script that was about twice as long as it needed to be, but also all looked *familiar* to me.",
        "originalQuote": "Since I --- . I have a number of powershell scripts on my computer, and some of them I even wrote \"by hand\", but I actually ai-pauce wrote them. Today, I went to create a new utility and was left starting at a balnk screen, relaizing that I didn't know how to write comparisons, or create a variable. In powershell syntax that is. I had to conceded and hand the project over to an agent, who promptyly (ha, get it?) dumped out a script that was about twice as long as it needed to be, but also all looked *familiar* to me.",
        "before": "g the right thing is very different from actually recalling it. ",
        "after": "\n\nSo, what does this mean? I means that my actual skill set is s",
        "state": "detached"
      }
    },
    {
      "id": "1b61499d-af7f-4cc2-9953-250c82278e5a",
      "author": "Me",
      "body": "Move -\u003e This could go with the chatGPT being an automatic response thing.",
      "color": "blue",
      "status": "open",
      "created": "2026-11-24T20:10:37.458Z",
      "updated": "2026-11-24T20:10:59.725Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": " hadn't looked at c documentation for any API/language wth that I was writing in or working with. Instead, I worked out of Tab-complete, ChatGPT for reference, and agentic work when it seemed too much to type out. My days felt long, and like I wasn't accomplishing anything, even when I would ship arguablly more that I would have without these tools",
        "originalQuote": " hadn't looked at c documentation for any API/language wth that I was writing in or working with. Instead, I worked out of Tab-complete, ChatGPT for reference, and agentic work when it seemed too much to type out. My days felt long, and like I wasn't accomplishing anything, even when I would ship arguablly more that I would have without these tools",
        "before": "ouldn't have to make with AI in my editor. For several months, I",
        "after": ". ==🟣But, even in the short time that I've stopped using these ",
        "state": "detached"
      }
    },
    {
      "id": "2d231688-c27d-4a93-a8a2-6cc0b361297c",
      "author": "Me",
      "body": "Elaborate on this",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:11:31.434Z",
      "updated": "2026-11-24T20:11:42.882Z",
      "kind": "selection",
      "target": {
        "from": 6157,
        "to": 6309,
        "quote": "But, even in the short time that I've stopped using these tools, I've felt so much more empowered, intelligent, and fulfilled in the work that I'm doing",
        "originalQuote": "But, even in the short time that I've stopped using these tools, I've felt so much more empowered, intelligent, and fulfilled in the work that I'm doing",
        "before": "sions that I d wouldn't have to make with AI in my editor.  ==🟣",
        "after": "==.\n\nI don't have a n answer on this. I know that I want to buil",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "42bb7feb-2b50-46d6-a08c-40b289b0f7e6",
      "author": "Me",
      "body": "There's enough \"rant\" in this that maybe closing with a note on this would be fine, but I think that too much of this will overshadow the point. That true hand-coding is still effective and it's actually fun and fulfilling.",
      "color": "red",
      "status": "open",
      "created": "2026-11-24T20:11:59.770Z",
      "updated": "2026-11-24T20:12:42.313Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "I",
        "originalQuote": "I'm starting to wrestle with the ethical implications of using AI for everything. Is is it right or okay to synthesize human interaction at the level that our society now is? What will the ramifications truyly be? I think t we're only beginning to see the effects that this is having on young people, but we'll start to see more and more cases of AI psychosis. Not just people claiming that they can 100x their output with these new tools, but people who develop de genuine mental hel health disorders that present an in wasy ways that are either visible to us or not. But, ",
        "before": "ered, intelligent, and fulfilled in the work that I'm doing==.\n\n",
        "after": "\n\nI'm also worried about just how much waste it creates to run o",
        "state": "detached"
      }
    },
    {
      "id": "dd83e8ad-95a6-4b1c-ac98-bb59f2398820",
      "author": "Me",
      "body": "Keep this, make the whole paragraph more conscise.",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:13:34.646Z",
      "updated": "2026-11-24T20:13:47.142Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "starting up a jet engine to go out and get your mail",
        "originalQuote": "starting up a jet engine to go out and get your mail",
        "before": "he things that people are using LLMs for kind of feels like ==🟣",
        "after": "==. But, the rub is that I also thingk that it's incredibly jfun",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "ebca40b2-8cd0-4914-a474-b2de7ff3e377",
      "author": "Me",
      "body": "Where can we couch this tension?",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:14:15.844Z",
      "updated": "2026-11-24T20:14:26.216Z",
      "kind": "selection",
      "target": {
        "from": 0,
        "to": 0,
        "quote": "It really is one of the coolest technologies that I've evenr gotten to work with, and yet, it also doesn't mean that I want to stop coding.",
        "originalQuote": "It really is one of the coolest technologies that I've evenr gotten to work with, and yet, it also doesn't mean that I want to stop coding.",
        "before": "end before and have something shipped that I use on Monday. ==🟣",
        "after": "== \n\nI don't have a n answer on this. I know that I want to buil",
        "state": "detached"
      },
      "native": true
    },
    {
      "id": "16a4d17e-3bd6-4c4d-b0b5-4a7841870586",
      "author": "Me",
      "body": "I'm making a few different points here:\n\n1. Copliot not in my editor is fun and fulfilling\n2. I might have some ethical concerns about how AI is being used.\n3. There's a rub between the fulfillment in coding and the fun there is in shipping things fast with AI. \n\n--\nI think this is getting close to a second AI opinion piece. \n\nThis article would probably be better as \n1) Here's the moment I decided to turn off Copilot\n2) Here's what things were like before\n3) Here's what things are like now",
      "color": "purple",
      "status": "open",
      "created": "2026-11-24T20:14:35.436Z",
      "updated": "2026-11-24T20:19:47.741Z",
      "kind": "selection",
      "target": {
        "from": 6417,
        "to": 6490,
        "quote": " wan tto have them available, but I also don't want to be reliant on them",
        "originalQuote": " wan tto have them available, but I also don't want to be reliant on them",
        "before": " that I want to build with these technologies, and I know that I",
        "after": ".",
        "state": "detached"
      }
    }
  ]
}
-->
