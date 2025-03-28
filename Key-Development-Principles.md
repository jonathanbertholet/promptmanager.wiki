Hi ! 

For any future contributors, I wanted to share a few key product principles that guide how we think about and build Open Prompt Manager.

## Intro 

Open Prompt Manager actually began as Simple Prompt Manager. It started off with minimal features—basically just a dropdown embedded in the ChatGPT input area.

<img width="699" alt="image" src="https://github.com/user-attachments/assets/daa46590-ebf5-44fb-ad89-492f8483c822" />

The extension popup wasn’t particularly polished back then, but it functioned much like it does today. Once the core functionality was in place, the next step was deciding where to take the project.

## Core principles

The purpose of a prompt manager is simple: **load a prompt with as few steps or interactions as possible**. Simplicity is the goal.

- Minimize friction. Avoid unnecessary clicks. Triggers like hover, hot corners, or keyboard shortcuts are preferred over button clicks.

- Keep auxiliary features intuitive. For example, prompt variables only introduce a different workflow if they’re present. If not, everything works as usual.

- Default to simplicity. New features should feel like natural extensions—not added complexity.

- Prioritize clean UX/UI. Stick to modern design standards and ensure accessibility wherever possible.


## Support for new LLM Platforms 

* Release updates every 4–6 months to add support for new major LLM platforms (with rare exceptions).

* Avoid supporting LLM wrappers unless there's a strong case for it.

* Batch new platform support in a single update cycle.


**Why?**

* Every permissions update disables the extension for everyone, often leading to mass uninstalls. Many users don’t realize it’s just added platform support.

* Each platform has its quirks—especially in how they handle inputs—so it's important to reduce ongoing maintenance complexity.

