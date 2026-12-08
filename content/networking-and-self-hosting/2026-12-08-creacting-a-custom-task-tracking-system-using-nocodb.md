---
title: Creacting a Custom Task Tracking system using NocoDB
description: I created a custom task tracking system to meet my needs using NoCoDB as nothing else did.
date: 2026-12-08T14:17:00
draft: true
tags:
  - Task Tracking
  - Project Management
  - Productivity
  - Self-Hosted
  - NocoDB
  - Home Assistant
  - Automation
  - Homelab
  - Home Automation
categories: []
showComments: true
---

### **What I wanted, and some general problems with other task trackers**
 
Having tried a few task trackers in the past, I have a few specific problems with all of the solutions I've tried. For context, I've been using Todoist to keep track of daily tasks like walking the dogs for quite a few years now, and it works okay-ish for that use case: daily or weekly recurring tasks that need to be completed at a set time and date. Tasks are either incomplete or complete, everything is based around due dates, and projects have a set task list and are complete when all tasks are completed.

I'm currently seeking employment opportunities and completing a lot of home automation and homelab-style projects, which don't fit neatly into a task- and time-oriented design. It doesn't matter what time I finish most of these types of tasks, as there is no deadline. What does matter is that I keep working on these projects on a regular schedule. Tasks are more suggestions of what could be done next than fixed things to do. Reminders are more like "Hey, you haven't worked on this project for a while, maybe do that, or don't. Whatever, it's chill."
 
### **What I built: first draft**
 
I couldn't find anything that matched what I wanted. There are similar concepts in sales management, where clients go cold if they haven't been contacted in a while, and interactions with clients get logged against that client, but having a whole redundant sales system attached to a task tracking system is questionable, to say the least. A few projects had elements of what I wanted, but none were mature, stable and complete, so I decided to build something myself.

I went with NocoDB to build it, as I was already using it for a coursework tracking database. I decided to have three tables: Projects, Tasks and Logs. Projects is where the big things go: my homelab projects, job searching and home automation projects. These have tasks assigned to them. Tasks are only ever marked as complete manually, so they can be marked as worked on without being completed. Logs is where I record anything I have done. If a project hasn't had any logs assigned to it for a period of time I define, called the nudge, it gets marked as needing attention. All tables have a form view set up for easier data entry. I created a shortcut for Logs on my phone home screen (more on this below) so I can access the log quickly from anywhere.

NocoDB is accessible from anywhere over a Cloudflare tunnel, protected by Cloudflare Access control.

### **Setting up a quick-access mobile form**
 
So, I thought adding a shortcut to the form for the Logs table to my home screen would work. Unfortunately, NocoDB doesn't support forms on mobile browsers. No worries, I thought, I'll use the public share link. This worked better, but unfortunately, Brave, Chrome and Firefox all open the NocoDB home page, which is not exactly handy for quickly logging a task. I also tried Chrome's "Install webpage" option, with the same result. Thankfully, Samsung Browser doesn't display this behaviour, so I get the one-click, open-the-form behaviour I wanted, with Cloudflare Access allowing one month of access before requiring a new code.

### **Adding work days**
 
I quickly realised a problem: if I don't do any work for a few days, for example if I go on holiday, everything is marked as needs attention when I get back to work, which is less than helpful. Rather than using actual days to mark progress, I decided to introduce the concept of work days.

My initial concept was to create two new tables, Work Days and Counter. When I add a row to the Work Days table, a workflow would increase a counter in the Counter table by one, representing a new work day started. Any logs created would have the current work day attached, so the "project needs work" field could use the difference between the work day number of the last log and the current work day number to figure out how many work days have passed since a log was last entered for a specific project.

Unfortunately, the record-created trigger in NocoDB workflows never fired. I don't know if this is a bug, or if it only works in the paid business version. Thankfully, a Home Assistant script can trigger a new work day, and a webhook tells Home Assistant when a new log entry is added, so it can be stamped with its work day.

### **Future additions**
 
Currently I plan to make:

- A recurring tasks system, so tasks can respawn after a certain number of work days, or possibly on a certain day or date, like every Wednesday or the 3rd of every month.
- A project health system. Rather than a simple needs-attention flag, each project would have a counter that ticks up every work day, with each task or log entry reducing that number by a set amount. Once the number reaches a maximum, the project is flagged as needing attention. That way, minor tasks don't reset the counter when realistically they shouldn't.
- I have a Pebble Index 01 ring. Allowing it to add tasks, logs and projects seems a no-brainer, as long as it can be done robustly.
- Minor interface tweaks, such as a way of changing the state of a task from the log form, and a dropdown menu in the Projects table to show all the log entries.
