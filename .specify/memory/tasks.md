# Task List: Due Date & Proximity Warnings

**Date**: 2026-05-15  
**Status**: Ready  
**File**: `index.html` (all changes in one file)  

---

## TASK-01 — Add date utility functions

**Phase**: 1 — Data & Helpers  
**File**: `index.html` — `<script>` block, near validation constants  
**Depends on**: nothing  

Add the following four pure helper functions immediately after the `UNDO_DURATION` constant and before the DOM references block:

```js
function getTodayStr() {
  const d = new Date();
  const yyyy = d.getFullYear();
  const mm = String(d.getMonth() + 1).padStart(2, '0');
  const dd = String(d.getDate()).padStart(2, '0');
  return `${yyyy}-${mm}-${dd}`;
}

function getDaysUntilDue(dueDateStr) {
  const today = new Date(getTodayStr());
  const due = new Date(dueDateStr);
  return Math.round((due - today) / (1000 * 60 * 60 * 24));
}

function getDueDateColor(dueDateStr, completed) {
  if (!dueDateStr || completed) return null;
  const days = getDaysUntilDue(dueDateStr);
  if (days <= 1) return 'red';
  if (days <= 6) return 'amber';
  return 'green';
}

function formatDueDate(dueDateStr) {
  const [yyyy, mm, dd] = dueDateStr.split('-').map(Number);
  const d = new Date(yyyy, mm - 1, dd);
  return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
}
```

**Acceptance**: Functions exist in script scope; no console errors on page load.

---

## TASK-02 — Add CSS styles for due date badge and date input

**Phase**: 2 & 3 — Styles  
**File**: `index.html` — `<style>` block  
**Depends on**: nothing  

### 2a — Due date badge styles
Add after the `.priority-indicator` CSS block:

```css
.due-badge {
  font-size: 0.75rem;
  padding: 2px 7px;
  border-radius: 4px;
  white-space: nowrap;
  flex-shrink: 0;
}
.due-green   { background: #e8f5e9; color: #388e3c; }
.due-amber   { background: #fff3e0; color: #f57c00; }
.due-red     { background: #fdecea; color: #c62828; }
.due-neutral { background: #f1f1f1; color: #999;    }
```

### 2b — Date input in input section
Add inside the `.input-section` CSS block (after `select` styles):

```css
.input-section input[type="date"] {
  flex: 0 0 140px;
  padding: 12px 10px;
  font-size: 1rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: #fff;
  transition: border-color 0.3s;
}
.input-section input[type="date"]:focus {
  outline: none;
  border-color: #555;
}
```

### 2c — Edit modal date input
Add inside the `.modal-content` CSS block:

```css
.modal-content input[type="date"] {
  width: 100%;
  padding: 10px 12px;
  font-size: 1rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  margin-bottom: 16px;
  transition: border-color 0.3s;
}
.modal-content input[type="date"]:focus {
  outline: none;
  border-color: #555;
}
.modal-content input[type="date"]:disabled {
  background: #f7f7f7;
  color: #aaa;
  cursor: not-allowed;
}
```

### 2d — Mobile responsive rules
In the `@media (max-width: 480px)` block, add:

```css
.input-section input[type="date"] { flex: 1 1 100%; }
```

And ensure `.todo-text` supports wrap (add `flex-wrap: wrap;` to `.todo-text` if not present).

**Acceptance**: Styles load without errors; badge colors visible; date input matches existing select style.

---

## TASK-03 — Add due date input to HTML input section

**Phase**: 2 — Input Field  
**File**: `index.html` — HTML `<div class="input-section">`  
**Depends on**: TASK-02  

Insert the date input between the priority `<select>` and the add `<button>`:

```html
<input type="date" id="todoDueDate" title="Due Date (optional)" />
```

**Acceptance**: Date picker renders in input row; no layout breakage on desktop or mobile.

---

## TASK-04 — Add due date input to edit modal HTML

**Phase**: 4 — Edit Modal  
**File**: `index.html` — HTML `<div class="modal-content">`  
**Depends on**: TASK-02  

Insert after the existing `<input type="text" id="editTodoInput">` and before `<div class="modal-actions">`:

```html
<label for="editDueDateInput" style="font-size:0.85rem;color:#666;display:block;margin-bottom:4px;">Due Date (optional)</label>
<input type="date" id="editDueDateInput" />
```

**Acceptance**: Modal shows text input, then due date label + input, then Cancel/Save buttons.

---

## TASK-05 — Add DOM references for new inputs

**Phase**: 1 — References  
**File**: `index.html` — DOM references block  
**Depends on**: TASK-03, TASK-04  

Add to the DOM references section:

```js
const todoDueDate = document.getElementById('todoDueDate');
const editDueDateInput = document.getElementById('editDueDateInput');
```

**Acceptance**: Both variables accessible in all functions without `getElementById` calls at runtime.

---

## TASK-06 — Update `addTodo()` to read, validate, and store due date

**Phase**: 1 — Data Model  
**File**: `index.html` — `addTodo()` function  
**Depends on**: TASK-01, TASK-05  

Changes to `addTodo()`:
1. After the existing text validation, add due date validation:
   ```js
   const dueDateVal = todoDueDate.value;
   if (dueDateVal && dueDateVal < getTodayStr()) {
     showToast('Due date cannot be in the past.');
     return;
   }
   ```
2. Add `dueDate: dueDateVal || null` to the `newTodo` object.
3. After `todoInput.value = ''`, add `todoDueDate.value = ''` to reset the field.
4. Update the success toast to include the due date when set:
   ```js
   const addMsg = dueDateVal
     ? `Todo added — due ${formatDueDate(dueDateVal)}`
     : 'Todo added successfully!';
   showToast(addMsg);
   ```

**Acceptance**: 
- Todos created with a due date store `dueDate` in localStorage
- Todos created without a due date store `dueDate: null`
- Past dates rejected with toast; form not submitted
- Date field resets to empty after successful add

---

## TASK-07 — Update sorting in `renderTodos()`

**Phase**: 1 — Sort  
**File**: `index.html` — `renderTodos()` function  
**Depends on**: TASK-01  

Replace the single-key sort with a two-key sort:

```js
const sortedTodos = [...todos].sort((a, b) => {
  // Primary: priority descending
  const priorityDiff = priorityOrder[b.priority] - priorityOrder[a.priority];
  if (priorityDiff !== 0) return priorityDiff;
  // Secondary: tasks with due dates before tasks without
  if (a.dueDate && !b.dueDate) return -1;
  if (!a.dueDate && b.dueDate) return 1;
  // Tertiary: among tasks with due dates, earliest first
  if (a.dueDate && b.dueDate) return a.dueDate.localeCompare(b.dueDate);
  // Both without due date: preserve insertion order (id = Date.now())
  return a.id - b.id;
});
```

**Acceptance**: Within same priority, tasks with due dates appear before tasks without; earliest due date appears first.

---

## TASK-08 — Add due date badge rendering in `renderTodos()`

**Phase**: 3 — Badge Display  
**File**: `index.html` — `renderTodos()`, inside `filteredTodos.forEach()`  
**Depends on**: TASK-01, TASK-02  

After creating `priorityIndicator` and before `todoTextDiv.appendChild(span)`, insert:

```js
if (todo.dueDate) {
  const dueBadge = document.createElement('span');
  dueBadge.className = 'due-badge';
  const color = getDueDateColor(todo.dueDate, todo.completed);
  dueBadge.classList.add(color ? `due-${color}` : 'due-neutral');
  dueBadge.textContent = 'Due: ' + formatDueDate(todo.dueDate);
  todoTextDiv.appendChild(dueBadge);
}
```

Note: `todoTextDiv.appendChild(span)` (the text span) must come **after** this block.

**Acceptance**:
- Todos with due dates show a color-coded badge
- Green (7+ days), Amber (1–6 days), Red (today/tomorrow/overdue)
- Completed todos with due dates show neutral grey badge
- Todos without due dates show no badge

---

## TASK-09 — Update `openEditModal()` to populate due date field

**Phase**: 4 — Edit Modal  
**File**: `index.html` — `openEditModal()` function  
**Depends on**: TASK-01, TASK-05  

Add after `editTodoInput.value = todo.text`:

```js
editDueDateInput.value = todo.dueDate || '';
editDueDateInput.min = getTodayStr();
editDueDateInput.disabled = todo.completed;
```

**Acceptance**:
- Modal opens with existing due date pre-filled (or empty if none)
- Date field is disabled for completed tasks, enabled for active tasks
- Native date picker min is set to today

---

## TASK-10 — Update `saveEditedTodo()` to validate and save due date

**Phase**: 4 — Edit Modal  
**File**: `index.html` — `saveEditedTodo()` function  
**Depends on**: TASK-01, TASK-05  

1. Read new due date value:
   ```js
   const newDueDate = editDueDateInput.value;
   ```
2. Validate (only if not completed — disabled field returns empty string, which is safe):
   ```js
   if (newDueDate && newDueDate < getTodayStr()) {
     showToast('Due date cannot be in the past.');
     return;
   }
   ```
3. Inside the `todos.map()`, also update `dueDate`:
   ```js
   if (todo.id === editTodoId) {
     todo.text = newText;
     todo.dueDate = newDueDate || null;
   }
   ```
4. Replace the existing `showToast('Todo updated.')` with context-aware messages:
   ```js
   const originalTodo = todos.find(t => t.id === editTodoId);
   // (capture before map, or compare after)
   // If due date was cleared: "Due date removed"
   // If due date was set/changed: "Todo updated — due [formatted date]"
   // If only text changed: "Todo updated."
   ```

**Acceptance**:
- Past due dates rejected with toast
- Due date correctly saved to localStorage
- Cleared due date saves as `null`
- Toast reflects what changed

---

## TASK-11 — Update `closeEditModal()` to reset due date field

**Phase**: 4 — Edit Modal  
**File**: `index.html` — `closeEditModal()` function  
**Depends on**: TASK-05  

Add after `editTodoInput.value = ''`:

```js
editDueDateInput.value = '';
editDueDateInput.disabled = false;
```

**Acceptance**: Re-opening modal after closing always shows empty/fresh due date state.

---

## TASK-12 — Set `min` on `todoDueDate` in `init()`

**Phase**: 2 — Input  
**File**: `index.html` — `init()` function  
**Depends on**: TASK-01, TASK-05  

Add at the start of `init()`, after todos are loaded:

```js
todoDueDate.min = getTodayStr();
```

**Acceptance**: Native date picker in the add row does not allow selecting past dates.

---

## TASK-13 — Add `checkDueDateAlerts()` and call in `init()`

**Phase**: 5 — Page Load Notifications  
**File**: `index.html` — `<script>` block  
**Depends on**: TASK-01  

Add the function:

```js
function checkDueDateAlerts() {
  const urgent = todos.filter(t =>
    !t.completed && t.dueDate && getDaysUntilDue(t.dueDate) <= 1
  );
  if (urgent.length === 0) return;
  const msg = urgent.length === 1
    ? '1 task is due today or overdue!'
    : `${urgent.length} tasks are due today or overdue!`;
  showToast(msg);
}
```

Call it at the end of `init()`, after `renderTodos()`:

```js
checkDueDateAlerts();
```

**Acceptance**:
- On page load with urgent active tasks: toast appears
- On page load with no urgent tasks: no toast
- Completed tasks never trigger the alert

---

## Task Execution Order

```
TASK-01 (helpers)
TASK-02 (CSS)
    ↓
TASK-03 (HTML input)   TASK-04 (HTML modal)
    ↓                       ↓
TASK-05 (DOM refs)
    ↓
TASK-06   TASK-07   TASK-08   TASK-09   TASK-10   TASK-11   TASK-12   TASK-13
(addTodo) (sort)   (badge)  (openModal)(saveModal)(closeModal)(init min)(alerts)
```

Tasks 06–13 are independent of each other and can be implemented in any order once 01–05 are done.
