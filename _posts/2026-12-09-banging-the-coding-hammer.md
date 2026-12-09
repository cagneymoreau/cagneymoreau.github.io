---
layout: post
title: "Banging the Coding Hammer: My Take as a Code Trades Person"
date: 2026-12-09
---

Truthfully, I take a utilitarian approach. If it doesn't affect the measurable outcome I care about, does it really matter? I'm trying to streamline. Make things faster and easier. My philosophy is simple: measure everything, iterate quickly and couple loosely.

# The state of coding
People start out reactive and move to intellectualization of their problems. In the software/firmware world, reactivity is memorizing or learning solutions and then just using them. As you gain more experience you might begin to understand why one solution is better than another. Then you can explain, compare and find new better solutions.

# AI pushes developers to grow in a new way
AI wealth is the ability to churn out massive amounts of code. The skills and goals of the developer are now running into a wall because they can't handle reviewing and organizing that codebase. The developer needs to evolve so the tools work for them. Stop finding bugs and start eliminating whole classes of bugs.

# Momentum
Before AI, it was cheaper and easier for developers to read the code than it was to build a tool that checked it. Human checking has always been less reliable. But it was more convenient. This is not the case anymore. Teams are still intellectualizing this truth and developing team consensus. People don't want to change without a reason because it de facto presents as a mistake to people outside the know. But this is a good reason to change now.

# History Lesson

This is a quick sketch of my mental model. It explains that ideas are introduced first as design patterns, then as libraries or tooling and then they get into core adoption at the language or compiler level. This diagram shows why C++ has replaced C. C++ gave users more options to succeed and less options to fail. On some timeline that matters for humans and AI. If you miss an ifdef include guard on the bottom you create an error whereas with pragma you reduce the extra bottom ifdef and therefore reduce the chance of an error.

![Language timeline](/assets/images/2026-12-hammer-language.png)

![Tools vs language features](/assets/images/2026-12-hammer-tools-vs-features.png)

# Forget what you thought you knew

Before AI when I reviewed code and it was always a task to litigate why I wanted something done a certain way. For example, when people chained function calls from an interrupt. I would have to review the code, make my point and then maybe the code would change depending on team consensus. These types of errors, even if the code runs, create sophisticated bugs that emerge when any change is implemented by human or AI. As developers we need to stop focusing on implementation and relearn what we thought we knew. A team that intellectualizes learns from each other willingly. As a particular team leans more reactive, it tends to manifest in debates or "because I said so". Implementing AI is a good time to stand back and think about how reactive your team is. Often managers want to be subject matter experts, but it's impossible to run the ball and coach the team. Team members need to pick a lane and be supportive with suggestions.

# The technique I use

The engineering now is almost exclusively at the architecture level and language level. In other words, the bits of micro have now been replaced by the files or classes of macro. I have a personal coding standard that I keep. It explains how to handle each situation micro or macro. These standards define my tools. I'll give you some quick examples of my before and after AI coding techniques.

The first example is how I used to check that there are essentially none or minimal include statements at layer level. Of course I'm injecting. Before, I would often just glance at the includes. Now I have a directory graph tool. This is the macro view and is a smaller piece of the question on what are the size and shape of my parts and how do they connect? It's more convenient because I can just scan a codebase without opening files. This also still needs to flow into a compile-ish time error which I haven't done yet.

![Folder graph of the Access Wizard codebase](/assets/images/2026-12-hammer-folder-graph.png)

The second example is processor time sharing. On single-core firmware, what does a thread buy you? Frequently complexity with little advantage. So instead the transition from business logic to RTOS you use this API instead of handling threads. Single context so avoids context stacking. Forces dev or AI to characterize their inputs. Then fails build if it doesn't work. Easy for AI to measure and test against.

```cpp
// Each job registers for run time and makes a promise
constexpr JobBudget(const char* name, std::uint32_t longest_run_microseconds, std::uint32_t share_microseconds, std::uint32_t max_delay_allowed)
...
...
// Promises must make sense
static_assert(kPromisedMicrosecondsPerSecond <= kSlowThreadCeilingMicrosecondsPerSecond);

// Force promises kept and alert at runtime to items running close to their max allowances
```

Nothing fundamental has really changed since AI has come out except focus. These former side quests for constraining the code are now the challenge. Because the tools constrain the code you eliminate whole classes of bugs, not a single instance of a bug.

You might say this isn't a fully finished concept and what about issue xyz. I'm only mentioning two examples but combine this with non-locking interrupts buffers in a single function and you get what I'm throwing down.

# Where we are going next

As you can see, I'm simply continuing on with what has already been done before. If your team isn't static asserting or using some similar method of controlling processor time, then maybe you are reviewing the code by hand? Maybe you are still reading the code and guessing how long it will take. But it's very hard to keep up with the output of AI tools in reviewing this code.

Letting go of the ego and the idea that it was complex to write so it should be complex to understand is the first step. There are instances when you need to "deep dive" and look at how something works, but let's move to making that the exception. Ultimately, good engineering puts an easy button where a question mark used to be.

![Finding bugs vs eliminating bug classes](/assets/images/2026-12-hammer-bug-classes.png)
