# To-Do List: Due Date & Notification Feature Specification

**Date**: 2026-05-15  
**Status**: Clarified  
**Feature**: Due Dates & Proximity Warnings  

---

## Job To Be Done

**Target Customer**: Any user who has tasks to manage.

**Jobs**: When I have something that I need to do, I want to make sure I don't forget, so I can complete those tasks with the proper priority. I need to add a due date for those tasks and make sure I get notified if that due date is near.

---

## Context & Pain

### Existing Alternatives
Today, users add things to their calendar to remember.

### Pain Point
Calendars have other things in them like meetings, and it can be confusing, with items overlapping and clutter.

### Hypothesis
If we enable due dates on todo items with proximity warnings, users will be able to manage their tasks properly without needing to rely on the calendar, keeping one space for tasks and their calendar for events only.

---

## Solution Concept

Users can set a due date on each task in the todo list. Due dates:
- Are **optional** — tasks can be added without a due date
- Can be today or any future date; past dates (before today) are rejected
- Today as a due date immediately shows Red (urgent)
- Can be edited at will as long as the task is not completed
- Cannot be set or edited on completed tasks; displayed as read-only (no color warning) on completed tasks
- If a task's due date passes while still active (overdue), it shows Red — same as "due today"
- Display with color-coded proximity warnings as the date approaches:
  - **Green**: Due date is 7+ days away
  - **Amber**: Due date is 1–6 days away
  - **Red**: Due date is today, tomorrow, or overdue

---

## Current State

The application is a single-file vanilla JavaScript todo list with:
- CRUD operations (Add, Read, Update, Delete)
- Three priority levels (High, Medium, Low) with automatic sorting
- Filtering (All, Active, Completed)
- Edit via modal dialog
- Local persistence via localStorage
- Input validation: 3–100 characters, alphanumeric start, specific punctuation allowed
- Responsive design for mobile, tablet, desktop
- Minimalist UI: text input, select dropdown, buttons, modal, toasts, icon indicators

---

## Feature Requirements

### Functional Requirements

1. **Due Date Input**
   - Add date input field to the input section (alongside priority dropdown)
   - Accept date in format: YYYY-MM-DD (HTML5 `<input type="date">`)
   - Date picker must default to no value on focus (empty/unset)
   - Due date must be today or in the future; reject strictly past dates (before today) with validation error
   - **Optional** field: user can add todo without setting due date

2. **Due Date Display**
   - Show due date on each todo item next to priority indicator
   - Display format: "Due: May 20" (month + day, abbreviated)
   - Color-coded indicator (circle or badge):
     - Green: 7+ days away
     - Amber: 1–6 days away
     - Red: today, tomorrow, or overdue (past due date on active task)
   - If no due date set, show no indicator
   - On completed tasks: due date shown without color indicator (read-only, neutral)

3. **Due Date Editing**
   - Clicking the due date text opens the edit modal (or extends modal to include due date field)
   - Due date can be changed only if task is not completed
   - If task is completed, due date field is visible but disabled/read-only; no color warning shown
   - Save edited due date with same validation (must be today or future date; past dates rejected)

4. **Due Date Constraints**
   - Cannot set or change a due date on a completed task (field is read-only)
   - Completing a task locks the due date (displayed read-only, no color warning)
   - Due date can be cleared (removed) only if task is active
   - Clearing due date triggers toast notification
   - Past dates (strictly before today) are rejected with validation error

5. **Notifications (Toast-Based Only)**
   - **Toast messages only** — no browser push notifications
   - On page load: show toast if any active task is due today, tomorrow, or overdue
     - Example: "2 tasks are due today or overdue!"
   - On adding a task with due date: show toast confirming (e.g., "Task added — due May 20")
   - On editing a task's due date: show toast confirming (e.g., "Due date updated to May 22")
   - On completing a task with due date: the due date is kept but locked; no removal toast
   - On clearing a due date: toast "Due date removed"
   - All notifications follow existing toast pattern: 3.5 seconds, dismiss after

6. **Sorting & Filtering**
   - Sorting priority remains unchanged: high > medium > low (primary)
   - Secondary sort within same priority: tasks **with** due dates first (sorted ascending, earliest first), then tasks without due dates
   - Filter "Active" and "Completed" work as before
   - No new filter for due dates; proximity warning is visual only

7. **Data Persistence**
   - Each todo object now includes optional `dueDate` field (ISO 8601 format, e.g., "2026-05-22")
   - localStorage key remains `'todos'`
   - Migration: existing todos (without dueDate) are loaded as-is; no data loss

---

## Non-Functional Requirements

### Responsiveness
- Due date input must be responsive on mobile (stacked layout or font-size adjustment)
- Due date display on todo items must not overflow on mobile
- Color indicators must be visible on all screen sizes

### Browser Compatibility
- HTML5 `<input type="date">` supported in modern browsers (fallback to text input acceptable)
- Date calculations use native JavaScript `Date` object
- No additional polyfills required

### Performance
- Sorting with secondary due date comparison must not cause lag even with 100+ todos
- Color recalculation happens only on render (no polling or real-time updates)
- No new API calls or external dependencies

### Accessibility
- Due date input labeled clearly ("Due Date")
- Color indicators have text label fallback ("7+ days", "1–6 days", "Today")
- Keyboard navigation supports date field focus and interaction

---

## UI Changes Summary

### Input Section
- **Before**: Input text field | Priority dropdown | Add button
- **After**: Input text field | Priority dropdown | Due date input | Add button
- Layout: flex wrap, responsive breakpoint at 480px

### Todo Item Display
- **Before**: [Checkbox] [Priority indicator] [Text] | [Edit] [Delete]
- **After**: [Checkbox] [Priority indicator] [Due date indicator + text] [Text] | [Edit] [Delete]
- Due date indicator positioned before text, next to priority

### Edit Modal
- **Before**: Title + Text input + Cancel/Save
- **After**: Title + Text input + Due date input + Cancel/Save
- Due date field disabled if task is completed

### Toast Messages (New Examples)
- "Due date set to May 22"
- "You have 1 task due today!"
- "Task completed — due date removed"

---

## Constraints Adherence

✅ **Vanilla-First**: Uses native `<input type="date">` and `Date` object only  
✅ **Single-File**: All code remains in index.html  
✅ **Clarity Over Complexity**: Visual color coding is intuitive; no hidden state  
✅ **Priority First-Class**: Priority sorting remains primary; due date is secondary sort  
✅ **Input Validation**: Due date validation (must be future) enforced before save  
✅ **Responsive Design**: Mobile, tablet, desktop tested  
✅ **Local-First**: Data persisted in localStorage only  
✅ **Minimalist UI**: Date input, color badge, no new modal or sidebar  

---

## Clarification Log

| Question | Decision |
|---|---|
| Is due date required? | Optional — tasks can be added without a due date |
| Can today be set as due date? | Yes — today is allowed and immediately shows Red |
| What happens to due date on completion? | Kept visible but locked (read-only, no color warning) |
| What happens when a task is overdue? | Red indicator — same as "due today" |
| Notification type? | Toast messages only (no browser push notifications) |
| Sort order for tasks without due dates? | Tasks with due dates first (earliest first), then tasks without |

---

## Success Criteria

- [ ] Users can add due dates to new todos
- [ ] Due dates are validated (future only) and rejected with clear error
- [ ] Color indicators show correct proximity (Green 7+, Amber 1-6, Red today/tomorrow)
- [ ] Completed tasks cannot have due dates set or edited
- [ ] Due dates persist across page reloads
- [ ] Mobile and desktop layouts remain clean and responsive
- [ ] No new dependencies or build steps introduced
- [ ] All existing functionality (CRUD, filters, priorities, undo) works unchanged
