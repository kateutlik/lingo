# Overview

This document describes an application idea - 
an internal corporate glossary / terminology management system (in knowledge-management terms sometimes called a controlled vocabulary or enterprise dictionary).
The name should therefore communicate three things quickly:

1. It helps people understand jargon
2. It is fast to search
3. It is an official source of truth

Here is the original idea author comment on the app nature:
> I work in a huge organization, where they use a lot of abbreviations. It is often hard to understand what an abbreviation means esp for new joiners but also for people who work long for different departments. I would like to develop an app that would allow users to search through the list of abbreviations and give them explanation. these abbreviations should be saved in the data base. there should be possibility for admins to add new, edit and approve edits. for users it should be possbile to add new and suggest edits but this would need review of an admin

My colleague has said that they have in their company a chat-bot in Slack, that allows you to run a slash command + abbreviation and see related results. I think it's a good idea, however we don't have Slack in the company, we have MS Teams.

I imagined a simple website that allows you these things:
- search for an abbreviation and see related results
- see frequently searched abbreviations
- a way to suggest an edit or a new entry
- a way for admins to accept these edits / new entries and manage them
- and API that allows to use these features
- an MCP capability to integrate with GitHub Copilot (default AI tool in my org)

For now I want to simply prototype with fake data and host it wherever. As an option - I have a personal account in AWS, but I am open to suggestions, for example I heard good things about Cloudflare, Digital Ocean. The important part is a low cost, lets say no more than $10 a month.

Auth layer can be something free tier like Auth0.
