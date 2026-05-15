# Implementation Plan: Due Date & Proximity Warnings

**Date**: 2026-05-15  
**Status**: Ready  
**Stack**: Vanilla HTML/CSS/JavaScript — single file, no build tools, no frameworks  

---

## Overview

All changes are contained within `index.html`. The plan is split into 5 sequential phases, each self-contained and verifiable before proceeding.

---

## Phase 1: Data Model & Helper Functions

**Goal**: Add `dueDate` to the todo data model and introduce all date utility functions before touching any UI.

### 1.1 — Extend Todo Data Model
- Add optional `dueDate` field (ISO 8601 string, e.g. `"2026-05-22"`) to todo objects created in `addTodo()`
- Default to `null` if no date is selected
- Existing todos loaded from localStorage without `dueDate` will have it as `undefined` — treat as `null` throughout

### 1.2 — Add Date Utility Functions (pure, no side effects)
Introduce these functions in the `<script>` block near the validation constants:

```js
// Returns today's date as YYYY-MM-DD string (local time, no UTC offset)
function getTodayStr() { ... }

// Returns days between today and a YYYY-MM-DD string (negative = overdue)
function getDaysUntilDue(dueDateStr) { ... }

// Returns 'green' | 'amber' | 'red' | null based on days remaining
// null if no dueDate or task is completed
function getDueDateColor(dueDateStr, completed) { ... }

// Returns formatted display string: "May 20", "Jun 3", etc.
function formatDueDate(dueDateStr) { ... }
```

**Rules for `getDueDateColor`**:
- `completed === true` → `null` (no color)
- days < 0 (overdue) → `'red'`
- days === 0 (today) → `'red'`
- days === 1 (tomorrow) → `'red'`
- days >= 2 && days <= 6 → `'amber'`
- days >= 7 → `'green'`

### 1.3 — Update `addTodo()` to capture due date
- Read value from `#todoDueDate` input
- Validate: if value present, must not be strictly before today (reject with toast)
- Include `dueDate: value || null` in the new todo object
- Reset `#todoDueDate` to empty after successful add

### 1.4 — Update Sorting in `renderTodos()`
Current sort: `priorityOrder[b.priority] - priorityOrder[a.priority]`  
New secondary sort within same priority:
- Tasks with `dueDate` come before tasks without
- Among tasks with `dueDate`: sort ascending (earliest first)
- Among tasks without `dueDate`: keep stable (insertion order via `Date.now()` id)

---

## Phase 2: Input Section — Due Date Field

**Goal**: Add the date picker to the input row without breaking the existing layout.

### 2.1 — Add `<input type="date">` to HTML
Insert between the priority `<select>` and the add `<button>`:
```html
<input type="date" id="todoDueDate" title="Due Date (optional)" />
```

### 2.2 — Style the date input
Add to the existing `.input-section` CSS block:
- `flex: 0 0 140px` (fixed width, sits between priority and add button)
- Same padding, font-size, border, border-radius, focus style as the existing `select`
- On mobile (`max-width: 480px`): full width `flex: 1 1 100%`, stacked

### 2.3 — Set min attribute dynamically on render
In `init()`, set `document.getElementById('todoDueDate').min = getTodayStr()` so the date picker natively restricts past dates (UX improvement; JS validation still enforces).

---

## Phase 3: Todo Item Display — Due Date Badge

**Goal**: Show due date on each todo item with the correct color coding.

### 3.1 — Add due date badge in `renderTodos()`
After the priority indicator and before the text `<span>`, conditionally create a due date element:
```js
if (todo.dueDate) {
  const dueBadge = document.createElement('span');
  dueBadge.className = 'due-badge';
  const color = getDueDateColor(todo.dueDate, todo.completed);
  if (color) dueBadge.classList.add(`due-${color}`); // due-green, due-amber, due-red
  else dueBadge.classList.add('due-neutral');         // completed: grey, no color
  dueBadge.textContent = 'Due: ' + formatDueDate(todo.dueDate);
  todoTextDiv.appendChild(dueBadge); // inserted before span
}
```

### 3.2 — Add `.due-badge` CSS styles
```css
.due-badge {
  font-size: 0.75rem;
  padding: 2px 6px;
  border-radius: 4px;
  white-space: nowrap;
  flex-shrink: 0;
}
.due-green  { background: #e8f5e9; color: #388e3c; }
.due-amber  { background: #fff3e0; color: #f57c00; }
.due-red    { background: #fdecea; color: #c62828; }
.due-neutral { background: #f1f1f1; color: #999; }
```

### 3.3 — Prevent overflow on mobile
Ensure `.todo-text` has `flex-wrap: wrap` or `gap` handles the badge gracefully on small screens. No text truncation.

---

## Phase 4: Edit Modal — Due Date Field

**Goal**: Extend the existing edit modal to include a due date input. No new modal.

### 4.1 — Add due date input to modal HTML
Inside `.modal-content`, after the existing text input and before `.modal-actions`:
```html
<label for="editDueDateInput" style="font-size:0.85rem; color:#666; display:block; margin-bottom:4px;">Due Date (optional)</label>
<input type="date" id="editDueDateInput" />
```

### 4.2 — Add `editDueDateInput` to DOM references
```js
const editDueDateInput = document.getElementById('editDueDateInput');
```

### 4.3 — Populate modal in `openEditModal()`
- Set `editDueDateInput.value = todo.dueDate || ''`
- Set `editDueDateInput.min = getTodayStr()`
- If `todo.completed === true`: `editDueDateInput.disabled = true` (read-only)
- If `todo.completed === false`: `editDueDateInput.disabled = false`

### 4.4 — Save due date in `saveEditedTodo()`
- Read `editDueDateInput.value`
- Validate: if value present and task not completed, must not be before today (toast on error)
- Update `todo.dueDate = value || null`
- If due date changed and not cleared: show toast "Due date updated to [formatted date]"
- If due date cleared: show toast "Due date removed"

### 4.5 — Reset `editDueDateInput` in `closeEditModal()`
- Set `editDueDateInput.value = ''`
- Set `editDueDateInput.disabled = false`

---

## Phase 5: Page Load Notifications

**Goal**: Alert users to urgent tasks on page load via toast.

### 5.1 — Add `checkDueDateAlerts()` function
Called once at the end of `init()`:
```js
function checkDueDateAlerts() {
  const urgent = todos.filter(t => !t.completed && t.dueDate && getDaysUntilDue(t.dueDate) <= 1);
  if (urgent.length === 0) return;
  const msg = urgent.length === 1
    ? '1 task is due today or overdue!'
    : `${urgent.length} tasks are due today or overdue!`;
  showToast(msg);
}
```

### 5.2 — Call `checkDueDateAlerts()` in `init()`
After `renderTodos()` is called.

---

## Change Summary Table

| File | Section | Change |
|---|---|---|
| `index.html` | `<style>` | Add `.due-badge`, `.due-green`, `.due-amber`, `.due-red`, `.due-neutral`; add `input[type="date"]` styles in `.input-section`; add mobile responsive rule |
| `index.html` | HTML input section | Add `<input type="date" id="todoDueDate">` |
| `index.html` | HTML modal | Add label + `<input type="date" id="editDueDateInput">` |
| `index.html` | JS constants | Add `getTodayStr()`, `getDaysUntilDue()`, `getDueDateColor()`, `formatDueDate()` |
| `index.html` | `addTodo()` | Read & validate `todoDueDate`; include in new todo object; reset after add |
| `index.html` | `renderTodos()` | Update sort (secondary due date); add due badge rendering |
| `index.html` | DOM refs | Add `editDueDateInput`, `todoDueDate` references |
| `index.html` | `openEditModal()` | Populate and enable/disable `editDueDateInput` |
| `index.html` | `saveEditedTodo()` | Validate and save `dueDate`; show confirmation toast |
| `index.html` | `closeEditModal()` | Reset `editDueDateInput` |
| `index.html` | `init()` | Set `min` on `todoDueDate`; call `checkDueDateAlerts()` |
| `index.html` | NEW: `checkDueDateAlerts()` | Toast on page load if urgent tasks exist |

---

## Constraints Checklist

- [x] Vanilla HTML/CSS/JS only — no libraries, no imports, no build tools  
- [x] Single file (`index.html`) — all changes in one file  
- [x] No new modals or pages — edit modal extended in place  
- [x] localStorage key unchanged (`'todos'`) — backward compatible  
- [x] Existing validation rules unchanged  
- [x] Priority sort is primary; due date sort is secondary  
- [x] Mobile responsive — date input stacks on small screens  
- [x] Toast-only notifications — no browser permission prompts  
