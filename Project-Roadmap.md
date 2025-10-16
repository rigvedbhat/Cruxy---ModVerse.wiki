# Project Roadmap

This roadmap outlines the planned features, improvements, and milestones for Cruxy. It is intended for contributors, collaborators, and the community to understand the future direction of the project.

---

## Phase 1: Core Enhancements (Current)

* Fully stable Discord bot with essential cogs:
  - Moderation (`/set_moderation`, `!warnings`, `!resetwarnings`)
  - AI Commands (`/buildserver`, `@Cruxy` chat)
  - Event Scheduling (`/event`)
  - General Commands (`/level`, `/afk`)
  - Server Utilities (`/reactionrole`, `/serveredit`, `/serverinfo`)
* Profanity detection with configurable limits and punishments.
* Persistent user XP and level tracking.
* Fully asynchronous database operations using `aiosqlite`.

---

## Phase 2: Usability Improvements

* Dashboard for server owners to visualize server structure, warnings, and events.
* Enhanced logging system for moderation actions.
* Richer AI interactions with improved prompt handling.
* Multi-language support for commands and AI responses.
* Slash command autocomplete and suggestions.

---

## Phase 3: Expanded Automation

* Customizable templates for server builds.
* Advanced role & permission management automation.
* Scheduled automated events and reminders with recurring options.
* AI-assisted role naming and category organization.

---

## Phase 4: Multi-Platform Expansion

* Abstract core logic into a platform-agnostic **Core API**.
* Adapter implementations for Slack, Telegram, and other chat platforms.
* Centralized user account system across multiple platforms.
* Multi-server management with global dashboard.

---

## Phase 5: Community & Open-Source Initiatives

* Public repository of verified server templates.
* Plugin system for third-party cogs and extensions.
* Community feedback integration for AI improvements.
* Documentation improvements and tutorials for contributors.

---

## Future Vision

* AI-driven server recommendations based on community size, activity, and topic.
* Predictive moderation using historical behavior patterns.
* Full automation of server growth analytics and engagement strategies.
* Modular microservice architecture for easy scaling and maintenance.

---

## Notes

* Each phase is iterative; features may overlap or shift based on community feedback and technical feasibility.
* Contributors are encouraged to suggest features, improvements, and optimizations through GitHub issues and discussions.
