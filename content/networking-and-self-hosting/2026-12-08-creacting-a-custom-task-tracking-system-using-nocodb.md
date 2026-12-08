---
title: Creacting a Custom Task Tracking system using NocoDB
description: I created a custom task tracking system to meet my needs using NoCoDB as nothing else did.
date: 2026-12-08T14:17:00
draft: false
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

![](/images/uploads/20261208-145045.png)

_WHat the quick access mobile form looks like_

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

# How You can build this Project

**These instructions where AI generated and have not been throughly validated by me, please proced with caution.  Treat them as a guide along the path not an authoritative list of what to do.**

## Overview

You will create five tables:

| Table | What it holds |
| --- | --- |
| Projects | The big ongoing things (job search, a homelab build) and how many work days each may go untouched |
| Tasks | Suggestions for what to do next; only ever completed by hand |
| Logs | One row per piece of work you did, stamped with the work day it happened on |
| Work Days | One row per day you chose to count |
| Counter | A single row holding the current work day number |

What you need before starting:

- NocoDB installed and working, with an account that can create bases
- Home Assistant, used in Step 7 to start work days and stamp logs (any tool that can send web requests could do the same job)
- Optional: a Cloudflare Tunnel and Cloudflare Access, to reach NocoDB from your phone (Step 8)

## Step 1: Create the base and the Projects table

Start with the table that everything else hangs off.

1. In NocoDB, create a new base, for example "Tracker".
2. Add a table named **Projects**. NocoDB creates it with an Id and a Title field; Title is the project name.
3. Add the fields below.

| Field | Type | Purpose |
| --- | --- | --- |
| Description | LongText | What the project is, in a sentence or two |
| Status | SingleSelect: Active, Paused, Finished | Only Active projects can be flagged |
| Nudge | Number | How many work days a project may go without a log, for example 5 |

Leave the link and calculated fields for Steps 2 to 5. They need the other tables to exist first.

## Step 2: Create the Tasks table

Tasks are suggestions, not deadlines, and are only ever completed by hand.

1. Add a table named **Tasks** with these fields:

| Field | Type |
| --- | --- |
| Status | SingleSelect: To do, In progress, Done |
| Notes | LongText |

2. Go back to Projects and add a field named **Tasks**. Set the type to Links, choose the Tasks table, and set the relation to Has Many.
3. NocoDB adds the matching field to the Tasks table. Make it visible if it is hidden and rename it **Project**.

Nothing in this system changes a task's Status automatically. A task can collect logs and stay "In progress" for as long as you like.

## Step 3: Create the Logs table

A log is anything you did, whether or not a task covers it.

1. Add a table named **Logs** with these fields:

| Field | Type | Notes |
| --- | --- | --- |
| Notes | LongText | Optional detail; Title holds the one-line summary |
| Work Day | Number | Leave empty by hand; Step 7 fills it in automatically |

2. In Projects, add a Links field named **Logs** to the Logs table, relation Has Many. Rename the matching field that appears in Logs to **Project**.
3. In Tasks, add a Links field named **Logs** to the Logs table, relation Has Many. Rename the matching field in Logs to **Task**.

Every log should have a project. The task is optional, which is what lets you log small jobs that have no task.

## Step 4: Create the Work Days and Counter tables

A work day is a day you decide to count. Everything is measured in these, not calendar days.

1. Add a table named **Work Days** with a Number field called **Day Number** and a Date field called **Date**.
2. Add a table named **Counter** with a Number field called **Value**.
3. In Counter, create exactly one row (Title "Work day counter", Value 0). Its Id will be 1; Step 7 refers to it.
4. In Projects, add a Links field named **Counter** to the Counter table, with relation Many to Many.
5. Link every project to that single Counter row.

Step 5 reads the current work day through this link. A project that is not linked to the Counter row never gets flagged, so link each new project to the Counter row when you create it.

## Step 5: Add the Needs attention flag to Projects

Three calculated fields in Projects do the work.

1. Add a Rollup field named **Current Work Day**. Link field: Counter. Rollup field: Value. Function: max.
2. Add a Rollup field named **Last Log Work Day**. Link field: Logs. Rollup field: Work Day. Function: max.
3. Add a Formula field named **Attention** containing:

```plain
IF({Status} = "Active", IF({Current Work Day} - {Last Log Work Day} >= {Nudge}, "Needs attention", "On track"), "")
```

4. Create a grid view of Projects named "Needs attention" and filter it to rows where Attention is "Needs attention".

A project with no logs yet has no Last Log Work Day, so its flag stays blank. Add a first log such as "Project created" to start its clock.

If the formula rejects a field, check that the field names match exactly, including capitals and spaces.

## Step 6: Create form views for fast data entry

1. For each of Projects, Tasks and Logs, create a new view of type Form.
2. In the Logs form, show Title, Project, Task and Notes. Hide Work Day, because Home Assistant fills it in.
3. Optionally add a short description at the top of the form, such as "What did you work on?"
4. On the Logs form, open Share, turn on the public link and copy it. You need this link in Step 8.

Use the public link, not the form inside your signed-in NocoDB. NocoDB does not support its own forms in mobile browsers, but the shared form works.

## Step 7: Set up Home Assistant

NocoDB's own "record created" workflow trigger did not fire in this build, so Home Assistant starts work days and stamps new logs instead. Home Assistant 2024.8 or newer is assumed. Home Assistant keeps the work day number and copies it into NocoDB.

**A. Get an API token and the table IDs**

1. In NocoDB, open your account settings, go to Tokens, create a token and copy it.
2. In Home Assistant, add it to `secrets.yaml` as `nocodb_token: "your-token"`.
3. Find the table ID for Logs, Counter and Work Days. NocoDB shows it in the table's details and API snippets.

**B. Create the work day helper**

1. In Home Assistant, go to Settings, Devices & services, Helpers, Create helper, Number.
2. Name it "Work day", minimum 0, maximum 100000, step 1, display mode Input field. Its entity ID becomes `input_number.work_day`.

**C. Add the web requests**

Add this to `configuration.yaml`, replacing the capitalised placeholders with your NocoDB address and table IDs, then restart Home Assistant:

```plain
rest_command:
  nocodb_update_counter:
    url: "http://NOCODB_HOST:PORT/api/v2/tables/COUNTER_TABLE_ID/records"
    method: patch
    headers:
      xc-token: !secret nocodb_token
      Content-Type: application/json
    payload: '[{"Id": 1, "Value": {{ work_day }} }]'
  nocodb_add_work_day:
    url: "http://NOCODB_HOST:PORT/api/v2/tables/WORK_DAYS_TABLE_ID/records"
    method: post
    headers:
      xc-token: !secret nocodb_token
      Content-Type: application/json
    payload: '{"Day Number": {{ work_day }}, "Date": "{{ now().date() }}"}'
  nocodb_stamp_log:
    url: "http://NOCODB_HOST:PORT/api/v2/tables/LOGS_TABLE_ID/records"
    method: patch
    headers:
      xc-token: !secret nocodb_token
      Content-Type: application/json
    payload: '[{"Id": {{ log_id }}, "Work Day": {{ work_day }} }]'
```

**D. Add the "Start work day" script**

This adds one to the helper, then copies the new number into NocoDB's Counter and Work Days tables:

```plain
script:
  start_work_day:
    alias: Start work day
    sequence:
      - action: input_number.increment
        target:
          entity_id: input_number.work_day
      - action: rest_command.nocodb_update_counter
        data:
          work_day: "{{ states('input_number.work_day') | float(0) | int }}"
      - action: rest_command.nocodb_add_work_day
        data:
          work_day: "{{ states('input_number.work_day') | float(0) | int }}"
```

Put the script on a dashboard button or your phone so you can start a work day in one tap.

**E. Stamp each new log with a webhook**

1. Add this automation:

```plain
automation:
  - alias: Stamp new NocoDB log with work day
    triggers:
      - trigger: webhook
        webhook_id: nocodb_new_log_CHANGE_THIS_TO_A_LONG_RANDOM_STRING
        allowed_methods: [POST]
        local_only: true
    actions:
      - action: rest_command.nocodb_stamp_log
        data:
          log_id: "{{ trigger.json.data.rows[0].Id }}"
          work_day: "{{ states('input_number.work_day') | float(0) | int }}"
```

2. In NocoDB, open the Logs table, go to Webhooks and create one. Set the event to After Insert, the method to POST and the URL to `http://HOME_ASSISTANT:8123/api/webhook/` followed by your webhook ID.
3. Use only After Insert. An update trigger would fire again each time Home Assistant stamps a log.

**F. Test it**

1. Run the Start work day script and check that Counter and Work Days update.
2. Add a log through the form and check that its Work Day fills in within a few seconds.
3. If it does not, open the automation's trace in Home Assistant. The shape of NocoDB's webhook payload varies between versions, so adjust `trigger.json.data.rows[0].Id` to wherever the log's Id appears in the trace.

## Step 8: Set up remote access and the phone shortcut

1. Make sure a Cloudflare Tunnel (the `cloudflared` container) is running. In Cloudflare Zero Trust, add a public hostname such as `tracker.example.com` that points to `http://NOCODB_HOST:PORT`.
2. In Cloudflare Zero Trust, go to Access, Applications, and add a self-hosted application for that hostname.
3. Add a policy that allows only your email address, with One-time PIN as the login method. Set the session duration to one month, so you enter a new code about once a month.
4. On your phone, open the Logs form's public link (from Step 6) on your tunnel hostname in **Samsung Internet**.
5. Open the browser menu, choose Add page to, then Home screen.

Tapping the new icon now opens the Logs form directly. Brave, Chrome and Firefox all opened the NocoDB home page instead of the form, including with Chrome's install option, which is why this step uses Samsung Internet.
