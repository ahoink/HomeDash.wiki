# Overview

## What is HomeDash?
HomeDash is short for Home Dashboard. It's a web application powered by a python backend to keep track of Tasks/Chores, Expenses, and more. The intention is to reduce or prevent the need to remember what needs to be done and when. HomeDash also logs information when you complete a task or pay an expense so it can keep track of and display statistics and provides measures of productivity, average expense costs over time, expected monthly budget, etc.  

The application runs on a server (local or remote), and the web interface can be accessed from a web browser on either a mobile device, laptop, or desktop PC. 

HomeDash is still in the early stages. Despite this, I've been successfully using it for over a year and continue to expand and improve its functionality.

## What HomeDash Tracks
Currently, there is functionality implemented to track:
* Chores/Tasks
* Expenses
* Plants (watering)
* Coins (collection with dates and mint marks)
* LAN status
* Local weather
* Sunlight times

But the idea is that any kind of tracker can be added. In addition to the above list, HomeDash can also keep logs and statistics of any of the trackers to provide information that can be used to improve or maintain productivity (see screenshots for details).

## Why HomeDash?
### ...and what makes it different from other trackers or budgeting tools?
I originally created HomeDash as a tool to keep track of chores and tasks in a way that worked best for me. I couldn't keep track of what tasks I did or didn't do, or remember when I last complete a given task. Calendars and phone reminders don't work for me because strict schedules are difficult to maintain and reminders are inconvenient and unhelpful; they couldn't guarantee I would accomplish the tasks and didn't solve the problem of remembering if or when I actually completed tasks.

I developed an app so that I could create a list of periodic tasks (i.e. household chores) each with a desired frequency (e.g. vacuum at least once a week). From the web interface, I could quickly see the date when I last completed a task and could judge when I needed to do it again based on a color coding scheme (see screenshots for more details). A recently completed task would be green, and would slowly fade to yellow then red as time progressed based on the desired frequency. A "once a week" task would transition from green to yellow/orange over the span of a week, while a "once a month" task would do the same over the span of a month. If a task isn't completed within the desired frequency, it would slowly transition to red. Tapping/clicking a task in the app would mark it as completed, label it with the date, and reset the color to green. This allowed me to complete tasks at my own pace without need to keep a strict schedule, while still being mindful of how often/when I need to do them.

Then I added statistics and "scores" so I could better judge how productive I was being and which tasks may need extra attention in the future. Being able to quantify productivity also acted as a motivator to complete tasks on time. And since the "scores" were based on history and averages, it took the pressure and weight off of individual days/tasks/events.

This app worked successfully and I realized I could apply the same/similar concepts to other aspects of my life such as expenses and plant watering schedules. The biggest difference for the expense tracker is that bills unfortunately do have specific due dates, but this was easily worked around (see screenshots and expense wiki page for details). Then I realized I could track or add anything to the app and it eventually became a dashboard of trackers and information for day-to-day life and hobbies.