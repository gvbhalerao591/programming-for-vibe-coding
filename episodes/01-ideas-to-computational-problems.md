---
title: "From Ideas to Computational Problems"
teaching: 80
exercises: 40
---

:::::::::::::::::::::::::::::::::::::: questions

- How do I describe what I want in a way that a computer or AI agent can implement?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Break a larger task into smaller, ordered steps.
- Identify inputs, outputs, variables, and state.
- Describe conditions, loops, functions, dependencies, and data flow.
- Write pseudocode for a simple application.
- Use pseudocode to guide and verify an AI-generated implementation.

::::::::::::::::::::::::::::::::::::::::::::::::

## Introduction

Imagine asking an AI coding agent:

> Build me an application to manage my daily tasks.

The agent may produce a working-looking application, but what does *manage* mean? Can users add tasks, complete them, delete them, or keep them after refreshing the page? If we do not specify these details, **the agent will make assumptions**.

In this lesson, we will turn an idea into a **computational workflow** and then into **pseudocode** that another person or an AI coding agent can implement and test. Our running example is a simple task manager.

Pseudocode describes program steps in structured, everyday language. It lets us explain what should happen without knowing the exact syntax of a programming language. We will build up this description a little at a time, then bring the pieces together in Section 8.

## 1. From an Idea to a Computational Problem (10 minutes)

A computational problem can be described in terms of information, operations, decisions, and expected results. Before building, ask what the application must actually do.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: What's missing? (3 minutes)

A friend says, "I want an application to manage my daily tasks." Write three questions you would ask before implementing it. Compare your questions with a partner.

:::::::::::::::::::::::::::::::: solution

### Example discussion

- What information is required to add a task?
- What happens when a task is marked complete?
- Should tasks remain available after the page is refreshed?
- What happens if someone tries to add an empty task?

There is no single correct list: the purpose is to uncover hidden assumptions.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

![Three-panel meme: a learner asks an AI to make their to-do list shorter; the AI deletes all 47 tasks, but the learner meant help completing them.](fig/computers-ai-intentions-meme.png)

**Key idea:** Computers require explicit behaviour. AI agents can guess, but their guesses may not match your intentions.

## 2. Breaking a Problem into Smaller Steps (15 minutes)

**Decomposition** means dividing a large task into smaller responsibilities. A task manager might need to add, display, complete, and delete tasks. Start with one feature: adding a task.

```text
1. User enters a task description
2. User clicks Add
3. Application checks the description
4. Application saves a valid task
5. Application displays the updated task list
```

Checking a description, saving a task, and displaying the list are **actions**: jobs the application carries out. Each action may involve several smaller steps. For now, we describe what each job must achieve; we can work out its implementation later.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Complete a task (5 minutes)

Write the steps that should happen when a user marks a task as completed. Which steps must happen in a particular order?

:::::::::::::::::::::::::::::::: solution

```text
1. User selects a task
2. User clicks Complete
3. Application identifies the selected task
4. Application changes its completed status to true
5. Application saves the updated task
6. Application refreshes the displayed task list
```

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

The purpose of this exercise is to help you think more concretely about the sequence of events and actions needed for a feature in your task manager.

Adding, completing, and deleting a task each need their own clear sequence. Next, we will identify the information those actions use and change.

## 3. Inputs, Outputs, Variables, and State (15 minutes)

Let's follow the **Add Task** feature from the previous section. Our task list is empty, and we want to add `Buy snacks`. In the image below, the learner says "Add 'Buy snacks'." In our application, this means typing `Buy snacks` into the task-description box and clicking **Add**.

An **input** is information supplied to a process; an **output** is what the process produces. For this action:

| Part | What happens in our task manager |
| --- | --- |
| Input | The description `Buy snacks`, submitted when the user clicks Add |
| Process | Check the description, add the task, and update the task count |
| Output | The message `Task added!` and an updated list showing `Buy snacks` |

If the description is empty, the application should show an error message and leave the task list unchanged. We will describe that decision in the next section.

A **variable** names a value used by the program. We will use `task_description` to name the text entered by the user:

```text
task_description = "Buy snacks"
```

Read `=` here as "give this variable this value". Quotation marks identify text. When the user submits the form, the application checks the current value of `task_description` before adding it to the list.

In the image, `tasks` names the list of tasks, and `task_count` names the number of tasks in that list. Before we add anything:

```text
tasks = []
task_count = 0
```

Here, `[]` represents an empty list. After adding `Buy snacks`, the values are:

```text
tasks = ["Buy snacks"]
task_count = 1
```

The variable names stay the same, but their values change. If the user next enters `Read paper`, the value of `task_description` becomes `"Read paper"`; the application can then use that value to add another task. These examples describe the information we need; you do not need to memorise programming syntax.

**State** is the information that represents the application's current situation. The two examples above are snapshots of part of our task manager's state: first there are no tasks, then there is one. The input triggers a change to that state, and the application displays the result as output.

Our task manager also needs to track whether each task is complete. Adding `Buy snacks` creates an incomplete task. Marking it complete later changes its completion status, but there is still one task, so `task_count` remains `1`.

**Persistence** means keeping this information so we can return to it later. Seeing `Buy snacks` on screen does not prove it will survive closing the browser. If that is a requirement, the application must store the tasks and their completion statuses and reload them when we return. The task count can be worked out again from the stored list.

![A learner inputs "Add Buy snacks". The variables tasks and task_count name values: the state changes from an empty list and zero tasks to a list containing Buy snacks and one task. The output displays "Task added!" and the updated list.](fig/inputs-outputs-variables-state-meme.png)

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Add one more task (3 minutes)

Our task manager now contains `Buy snacks`. The user enters `Read paper` and clicks **Add**.

1. What is the input, and what output should the user see?
2. What are the values of `tasks` and `task_count` after this action?
3. What information should survive closing the browser if the user wants to continue managing these tasks tomorrow?

:::::::::::::::::::::::::::::::: solution

1. The input is the description `Read paper`, submitted by clicking Add. The output is a success message and an updated list showing both tasks.
2. The new values are:

   ```text
   tasks = ["Buy snacks", "Read paper"]
   task_count = 2
   ```

3. The application should store both task descriptions and their completion statuses, then reload them when the user returns. It can calculate the count from the restored list. Displaying the tasks today is not enough to establish that they have been saved for tomorrow.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## 4. Conditions and Decision-Making (15 minutes)

A **condition** is a question with a true/false answer. The application uses that answer to choose which actions to carry out. In our task manager, we need to decide whether to accept the description submitted when the user clicks **Add**.

We already have a name for that input: `task_description`. Its value might be `"Buy snacks"`, an empty string (`""`), or only spaces (`"   "`). Our rule is to reject an empty or whitespace-only description. Whitespace includes spaces that do not form a visible description.

### Describe the actions before writing the decision

We will use these action words in our pseudocode:

| Action | Meaning in our task manager |
| --- | --- |
| `ADD` | Put the accepted description into the task list |
| `SET` | Give a variable an updated value, such as the new task count |
| `SAVE` | Store the task list so it can be loaded again later |
| `DISPLAY` | Show information to the user, such as a message or the task list |

These words describe the jobs we want done. They are not commands we can assume every programming language provides. `DISPLAY` has the same everyday meaning as "show"; we will use `DISPLAY` consistently in this section.

In an implementation, we can group instructions into a **function**: a named, reusable job. For example, a function called `saveTask` could contain the instructions needed to store a task. We will explore functions in [Section 6](#functions-naming-smaller-jobs-10-minutes). For now, we can describe an action without writing its implementation, and one pseudocode action does not have to correspond to exactly one function.

### Choose a branch with IF and ELSE

`IF` introduces the condition. The indented actions below it run when the answer is true. `ELSE` introduces the actions for when the answer is false:

```text
IF task_description is empty or whitespace only
    DISPLAY "Please enter a task"
ELSE
    ADD task_description to tasks
    SET task_count to the number of tasks in tasks
    SAVE the updated task list
    DISPLAY "Task added!" and the updated task list
```

The indentation groups the actions belonging to each **branch**, or possible route. The application follows one branch for this decision:

| Value of `task_description` | Is it empty or whitespace only? | Actions taken |
| --- | --- | --- |
| `""` | True | Display the error message; leave the list and count unchanged |
| `"   "` | True | Display the error message; leave the list and count unchanged |
| `"Buy snacks"` | False | Add the task, update the count, save the list, and display the result |

Notice that **true** here means the input is missing a meaningful description. A true condition is not automatically a successful outcome: it depends on the question we asked. The condition chooses the route; the actions carry out the work.

![A robot checkpoint asks whether a task description is empty or only spaces. Yes or true leads to DISPLAY an error without changing the list. No or false leads through ADD, SET COUNT, SAVE, and DISPLAY, adding Buy snacks and showing the updated list.](fig/conditions-decisions-actions-meme.png)

### Extend the task manager: priority

For the next exercise, imagine we add a priority selector with two choices: `"High"` and `"Normal"`. This is an additional input, alongside the description. We give the selected value the variable name `task_priority`. For a high-priority task, for example:

```text
task_priority = "High"
```

We want the application to display high-priority tasks with a warning and other tasks normally. This decision changes how a task is displayed; it does not change the number of tasks.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Priority warning (4 minutes)

Using `task_priority`, `IF`, `ELSE`, and the `DISPLAY` action, write pseudocode for this rule: if a task has high priority, display the task with a priority warning; otherwise, display the task normally. Check your rule for both `"High"` and `"Normal"`.

:::::::::::::::::::::::::::::::: solution

```text
IF task_priority is "High"
    DISPLAY the task with a priority warning
ELSE
    DISPLAY the task normally
```

For `"High"`, the condition is true and the first display action runs. For `"Normal"`, it is false and the second display action runs. Neither branch adds, deletes, or completes a task.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## 5. Repetition and Loops (10 minutes)

In Section 4, we decided how to display one task. But our list now contains `Buy snacks` and `Read paper`. How do we display both? What if the user eventually adds 100 tasks?

A **loop** repeats a block of actions. A **for-each loop** carries out those actions once for each item in a collection, such as our task list:

```text
FOR EACH task IN tasks
    DISPLAY task
```

Here, `tasks` is the whole list introduced in Section 3. `task` is a variable that refers to the item currently being processed. On each pass through the loop, it refers to the next item. The indented action is the work to repeat.

| Pass through the loop | Current value of `task` | Action |
| --- | --- | --- |
| First | `Buy snacks` | Display Buy snacks |
| Second | `Read paper` | Display Read paper |

After the last task, this loop stops. If the list is empty, the indented action runs zero times. If there are 100 tasks, the same instructions run once for each of those 100 tasks.

This loop only displays information. It does not add, complete, or delete tasks: the list still contains two tasks and `task_count` stays `2` in our example. Repeating an action does not necessarily change the application's stored information.

### Repeat a decision for each task

In the priority-enabled task manager from Section 4, each task also keeps its selected priority. Suppose our list contains:

| Task description | Priority |
| --- | --- |
| Buy snacks | Normal |
| Read paper | High |

We can put the priority decision **inside** the loop. On each pass, we set `task_priority` to the current task's priority before checking it:

```text
FOR EACH task IN tasks
    SET task_priority to the current task's priority
    IF task_priority is "High"
        DISPLAY the task with a priority warning
    ELSE
        DISPLAY the task normally
```

The extra indentation shows that the decision belongs inside the loop. The loop selects each task in turn; the condition selects the display action for that task. Buy snacks is displayed normally, then Read paper is displayed with a priority warning.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Follow the loop (3 minutes)

Use the two tasks and priorities in the table above.

1. How many times does the priority condition get checked? Which display action runs on each pass?
2. If we add a third task, do we need another copy of the `IF` / `ELSE` instructions? How many passes will the loop make when we next display the list?
3. If the user later deletes all the tasks, how many times will the loop's indented actions run?

:::::::::::::::::::::::::::::::: solution

1. The condition is checked twice: once for each task. For Buy snacks, `task_priority` is `"Normal"`, so the normal display action runs. For Read paper, it is `"High"`, so the display action with a priority warning runs. Each task is displayed once.
2. We reuse the same instructions. On the next display of the three-task list, the loop makes three passes, selecting the third task and its priority on the final pass.
3. Zero times. With no tasks in the list, there is no current task to process. A message such as "No tasks yet" would need a separate action outside this loop.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

![Three panels show the same loop displaying Buy snacks normally on its first pass and Read paper with a high-priority warning on its second. The loop then stops. Both tasks remain incomplete and task_count stays 2. An empty list would result in zero passes.](fig/loops-and-priority-cartoon.png)

## 6. Functions: Naming Smaller Jobs (10 minutes)

After adding a task, we need to display the updated list. After completing a task, we need to display it again. We can give this job a name and reuse its instructions whenever it is needed.

A **function** is a named, reusable job with a clear responsibility. It groups the instructions needed to carry out that job. As we saw in Section 4, a pseudocode action describes what we want done; a function is one way to organise the instructions that do it.

### Define a job, then call it

**Defining** a function gives the job a name and describes its instructions. **Calling** a function asks the program to carry out those instructions. Defining the job does not run it immediately.

Suppose we put Section 5's display loop, including its priority decision, into a function named `displayTasks`. After updating the list, we can call it like this:

```text
displayTasks(tasks)
```

The parentheses contain the information supplied to the job: here, our `tasks` list. With `Buy snacks` and `Read paper` in the list, this **one function call** would make two passes through its loop, displaying one task on each pass. We can call the same function again after the list changes.

The loop repeats instructions for each item; the function gives the whole job a reusable name. We choose names such as `displayTasks` to explain their purpose; these are not built-in commands every language provides.

### Supply an input and receive an answer

Another useful job is checking whether a task description is valid. We already described that decision in Section 4. Now we can define a function for it:

```text
FUNCTION validateTask(description)
    IF description is empty or whitespace only
        RETURN false
    ELSE
        RETURN true
END FUNCTION
```

Read this definition as follows:

- `FUNCTION` starts the definition; `validateTask` is the job's name.
- `description` is a **parameter**: a name for input the function receives.
- `RETURN` ends this function call and sends a value back to the code that called it, the **caller**.
- `END FUNCTION` marks the end of the definition.

For example, we can call the function with an actual value:

```text
validateTask("Buy snacks")
```

`"Buy snacks"` is the **argument** supplied by this call. Inside the function, the parameter `description` receives that value. In our application, `validateTask(task_description)` would instead supply the current value of the input variable introduced in Section 3.

This function returns `true` when the description is valid and `false` when it is empty or whitespace only. Notice the question being answered: **is this a valid description?** In Section 4, we asked **is the description empty?** The same input can give different true/false answers to different questions.

A **return value** goes back to the caller. Returning `true` does not display the word "true", add a task, or save anything. The caller uses that answer to choose the next actions. Other functions may display information, save data, return values, or combine those responsibilities.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Check a task description (3 minutes)

Use the `validateTask` definition above.

1. In the call `validateTask("Buy snacks")`, identify the parameter in the definition and the argument supplied by the call.
2. What does the function return for `"Buy snacks"`? What does it return for `"   "` (three spaces)?
3. Does either call add or save a task? What should the caller do with each answer in our Add Task workflow?

:::::::::::::::::::::::::::::::: solution

1. The parameter is `description`. The argument is `"Buy snacks"`; it becomes the value of `description` during that call.
2. It returns `true` for `"Buy snacks"` and `false` for three spaces. The same instructions handle both inputs.
3. Neither call adds, saves, or displays a task. For `true`, the caller can follow Section 4's valid-input route: add the task, update the count, save the list, and display the result. For `false`, it should display the error message and leave the list unchanged.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

![Two separate calls reuse the same validateTask function. In the first call, the parameter description receives Buy snacks and the function returns true to the caller. In the second, it receives three spaces and the function returns false. Neither call adds or saves tasks.](fig/functions-task-checking-cartoon.png)

## 7. Dependencies and Data Flow (10 minutes)

We now have actions, conditions, loops, and functions. How do we connect them so that each job receives the information it needs at the right time?

Revisit adding `Read paper` when `Buy snacks` is already in our task list. Before this action, `task_count` is `1`. We will keep the priorities from Section 5: Normal for Buy snacks and High for Read paper.

### What must happen first?

A **dependency** exists when a step needs information or a result from another step before it can do its job correctly. In our Add Task workflow:

- Checking the submitted description needs the text the user entered.
- Adding the task needs a successful validation result and the original description.
- Saving the updated list needs the new task to have been added.
- Reporting that saving succeeded must wait until the updated list has been stored successfully.

These are dependencies between workflow steps. They explain why putting the right actions in the wrong order can produce the wrong behaviour.

For a valid description, our chosen workflow is:

```text
Read input -> Check description -> Update list and count -> Save -> Display result
```

Saving and displaying are separate jobs. A program could display a changed list before saving it, but that alone would not prove persistence. In our workflow, we confirm successful saving after it happens; if saving fails, the application should not claim it succeeded.

### Where does the information go?

**Data flow** describes where information comes from, how operations use or change it, and where results go. Dependencies ask **"What must happen first?"** Data flow asks **"What information goes where?"**

| From | Information passed on | Used by |
| --- | --- | --- |
| The task-description box | `task_description = "Read paper"` | `validateTask(task_description)` |
| `validateTask` | A returned answer: `true` in this example | The caller's condition, which chooses the valid-input route |
| The original input and current task list | The description `Read paper` and the list containing Buy snacks | The actions that add the task and update the count |
| The update actions | The updated `tasks` list, containing Buy snacks and Read paper | The saving action and `displayTasks(tasks)` |
| `displayTasks(tasks)` | The displayed list, with a priority warning for Read paper | The user |

The validation answer controls the route; **it does not replace the original description**. We still need `"Read paper"` to create the task. Passing `true` to the saving action instead of the updated list would pass the wrong information to that job.

The update also sets `task_count` to `2`. The same updated list is used for saving and displaying. Calling `displayTasks(tasks)` once uses Section 5's loop to display both tasks, checking each task's priority. Saving the list does not itself update the screen.

### What if the description is invalid?

If the user submits only spaces instead of Read paper, `validateTask` returns `false`. The caller follows the error route: display "Please enter a task" and skip adding, updating the count, and saving. Our original `"Buy snacks"` task remains, and `task_count` stays `1`.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Connect the jobs (3 minutes)

Start with `"Buy snacks"` in the list and revisit adding `"Read paper"`.

1. Put these action cards in our workflow's order: **Display the result**, **Save the updated list**, **Check the description**, **Read the input**, **Update the list and count**.
2. Choose one pair of steps and explain the dependency. Name the information passed between them.
3. Now replace `"Read paper"` with three spaces (`"   "`). Which actions should be skipped, and what should happen to the list and count?

:::::::::::::::::::::::::::::::: solution

1. `Read the input -> check the description -> update the list and count -> save the updated list -> display the result`. Confirm successful saving only after it succeeds.
2. For example, checking depends on reading the input because `validateTask` needs the entered description. Saving depends on updating the list because it needs the list containing the new task, not the old one. Other explanations are valid if they identify the prerequisite and the information needed.
3. Skip updating the list and count and saving. Display the error message instead of the success result. The list still contains only Buy snacks and the count remains `1`; the spaces-only description is not added.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

![A task relay starts with Buy snacks already in the list. The caller sends Read paper to validateTask, receives true, and keeps the original description. It adds Read paper, updates the count to 2, saves the updated list, then displays both incomplete tasks with a priority warning for Read paper.](fig/dependencies-data-flow-cartoon.png)

## 8. Putting the Task Manager into Pseudocode (15 minutes)

We have described the parts of our task manager. Now we will connect them into one readable plan. Use this as a worked reference: you do not need to memorise it or type it into a programming language.

Our requirements are to add, complete, and delete tasks; reject empty or whitespace-only descriptions; show High-priority tasks with a warning; keep the task count correct; and restore saved tasks when we return.

Each task now keeps its description, its selected priority (`"High"` or `"Normal"`), and whether it is complete. Earlier, `tasks = ["Buy snacks"]` was a shorthand for a list containing one task. In the full application, each item also carries that task's priority and completion status. The selected task means the item the user chose in the interface.

We will reuse two functions:

- `validateTask(task_description)` checks the supplied description and returns `true` for valid input, as in Section 6.
- `displayTasks(tasks)` uses Section 5's loop to display every task with its completion status and the appropriate priority warning.

`CALL` means run a function. `LOAD`, `CREATE`, and `FIND` are descriptive action words: retrieve stored tasks, make a new task, and locate the item the user selected. As with `SAVE`, their implementation depends on the eventual programming language and tools.

### Start with the saved state

```text
START TASK MANAGER
    LOAD stored tasks into tasks, or use an empty list if none exist
    SET task_count to the number of tasks in tasks
    CALL displayTasks(tasks)
```

The count is worked out from the loaded list. With no saved tasks, it is `0`; after loading Buy snacks and Read paper, it is `2`.

### Add a task using the validation answer

```text
WHEN user clicks Add
    READ the entered description into task_description
    READ the selected priority into task_priority
    IF validateTask(task_description) returns true
        CREATE a new task with this description, this priority, and completed = false
        ADD the new task to tasks
        SET task_count to the number of tasks in tasks
        SAVE tasks
        CALL displayTasks(tasks)
        IF saving succeeded
            DISPLAY "Task added!"
        ELSE
            DISPLAY "Task shown, but saving failed"
    ELSE
        DISPLAY "Please enter a task"
```

The caller uses the validation answer to choose a branch. It still uses the original `task_description` and `task_priority` to create the task. The task starts incomplete: adding Buy snacks does not mean the snacks have been bought.

The saving job must report whether it succeeded. If saving fails in this design, the in-memory list has already changed and is displayed, but the change has not been confirmed as stored. The message makes that distinction clear. We are specifying the required behaviour; the AI implementation must supply the saving and failure-handling details.

### Complete a selected task

```text
WHEN user clicks Complete for a task
    FIND the selected task in tasks
    IF the task exists
        SET that task's completed status to true
        SAVE tasks
        CALL displayTasks(tasks)
        IF saving succeeded
            DISPLAY "Task completion saved"
        ELSE
            DISPLAY "Completion changed, but saving failed"
    ELSE
        DISPLAY "Task not found"
```

Completing a task changes its status, not the number of tasks. Its description and priority remain available when the list is saved and displayed.

### Locate the concepts in the plan

| Concept | Where it appears |
| --- | --- |
| Decomposition | Separate startup, add, complete, save, and display jobs |
| Input | Read a description and selected priority |
| Variables | `task_description`, `task_priority`, `tasks`, and `task_count` name values |
| State | The current task list, priorities, completion statuses, and count |
| Condition | Choose a branch using a validation answer or whether a task exists |
| Loop | `displayTasks` visits each task and checks its priority |
| Function | Call `validateTask` or `displayTasks` to run a named job |
| Return value | The validation answer goes back to the caller |
| Dependency | Validate before adding; update the list before saving it |
| Data flow | Description goes to checking and adding; updated list goes to saving and displaying |
| Persistence | Save tasks and reload them when the application opens |
| Output | Show task rows, priority warnings, counts, and outcome messages |

The displayed view should include the total task count, worked out from the supplied list. Different implementations may calculate that count when needed instead of keeping a separate `task_count` variable. The required behaviour is that the count agrees with the list.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Add deletion (5 minutes)

Continue the same application. Write pseudocode for clicking **Delete** on a selected task.

1. What must happen before removing it?
2. Which state changes, and what must be saved and displayed afterwards?
3. What should happen if the selected task cannot be found?

Check your plan against deleting Read paper from a list containing Buy snacks and Read paper. The remaining count should be `1`. Deleting the last remaining task should give a count of `0`.

:::::::::::::::::::::::::::::::: solution

```text
WHEN user clicks Delete for a task
    FIND the selected task in tasks
    IF the task exists
        REMOVE the selected task from tasks
        SET task_count to the number of tasks in tasks
        SAVE tasks
        CALL displayTasks(tasks)
        IF saving succeeded
            DISPLAY "Task deletion saved"
        ELSE
            DISPLAY "Task removed from this view, but saving failed"
    ELSE
        DISPLAY "Task not found"
```

Only the selected task is removed. When it is not found, the list and count stay unchanged and the application does not report a successful deletion. After a successful save, reopening should show only the remaining tasks.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

## 9. From Pseudocode to an AI Coding Agent (10 minutes)

Our pseudocode is now a specification: a description of the behaviour we expect. We can give that specification to an AI coding assistant and check its implementation against it.

The instructor will compare the two requests below and demonstrate a few checks using a prepared example. Generating and inspecting two entire applications is an optional practice activity. You can complete the core exercise using the observation card below without an AI account.

### Compare the requests

**Vague request:**

> Build me a simple task manager.

This leaves the agent to choose features, validation rules, saving behaviour, and what to display.

**Request based on our worked example:**

> Build a small task manager in the teaching environment we are using. Follow the attached pseudocode. Users can add, complete, and delete selected tasks. Each task keeps a description, a High or Normal priority, and a completion status. Reject empty or whitespace-only descriptions without changing the list. Display every task, show a warning for High priority, and show the correct total count. New tasks start incomplete; completing a task does not change the count. Deleting removes only the selected task and updates the count. Save descriptions, priorities, and completion statuses and reload them when we reopen the application. Confirm saving only after it succeeds; otherwise show a clear failure message. Explain your plan and assumptions before writing code. Avoid extra features, and provide checks for the stated requirements.

The second request reuses decisions we have already made. The instructor can supply the implementation environment; learners do not need to choose a programming language, a framework, or a storage technology here.

### Decide what evidence would count

An **acceptance check** is a concrete action and expected result used to assess a requirement. Start with a clear practice list and record what you actually observe.

| Check | Expected result |
| --- | --- |
| Add Buy snacks with Normal priority, then Read paper with High priority | Two incomplete tasks; total count `2` |
| Submit an empty description and then three spaces | An error for each; no additional tasks |
| Inspect the two task rows | Read paper has a priority warning; Buy snacks does not |
| Complete Buy snacks | Its status changes; the count stays `2` |
| Close and reopen after successful saving | Both descriptions, priorities, and completion statuses are restored |
| Delete Read paper, then reopen after successful saving | Only Buy snacks remains; count `1` |
| Delete the final task | Empty list; count `0`; the app still responds |

A saving-failure check can use an instructor-provided failure scenario: the application must not claim that unsaved changes are stored. If a check cannot be performed, record **not tested**. If a required control is missing, record the missing feature rather than assuming it works.

### Use the prepared example as evidence

The [supplied task managers](../learners/setup.md) demonstrate adding, completing, deleting, and browser saving. They are **partial starters for this specification**: neither version includes a priority selector, priority warnings, or a visible total count. Their implementation also makes its own function and variable choices.

The version labelled **solution** repairs the whitespace-validation bug used in Topic 2; it is not a completed implementation of every requirement above. Identifying the remaining gaps is part of evaluating software against a specification.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Check before accepting (4 minutes)

Using the prepared **starter**, check adding Buy snacks, submitting three spaces, and finding the priority selector. Alternatively, use this prepared observation card:

| Action in a fresh starter list | Observed result |
| --- | --- |
| Add Buy snacks | One task row appears |
| Submit three spaces | A second row appears with no visible description |
| Look for a priority selector | No priority selector is present |

1. Which stated requirements are met or violated by this evidence?
2. Write one focused request to the AI describing an observed problem and the expected behaviour.
3. Name one additional check you would need before accepting the full application.

:::::::::::::::::::::::::::::::: solution

Adding a normal description works in the observed case. The spaces-only submission violates the validation rule, and the missing priority selector prevents users choosing the required priority. The observations do not establish correct completion, deletion, priority warnings, or persistence.

One focused request is:

> Submitting three spaces adds a blank task. Reject empty or whitespace-only descriptions with a clear message and leave the task list unchanged. Show the changed code and explain how to check a normal description, an empty string, and spaces only.

Additional checks can come from the acceptance table, such as completing a task without changing the count or reopening after a successful save. Observing one correct behaviour does not establish all the others.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

A detailed specification makes intended behaviour easier to communicate and test. It does not guarantee correct software. Check the result, record gaps, and refine the request using evidence.

## 10. Independent Challenge: Review the Task Manager (10 minutes)

Use seven minutes for the challenge and solution discussion, then three minutes to review the overview below. The goal is to apply the concepts independently; implementing a complete application can continue in the separate practice period or as homework.

::::::::::::::::::::::::::::::::::::::: challenge

### Challenge: Repair the Add Task workflow (7 minutes)

An AI proposes this workflow for our existing task manager:

```text
WHEN user clicks Add
    READ the entered description into task_description
    READ the selected priority into task_priority
    CALL validateTask(task_description)
    SAVE tasks
    CREATE a new task with this description, this priority, and completed = false
    ADD the new task to tasks
    SET task_count to the number of tasks in tasks
    CALL displayTasks(tasks)
    DISPLAY "Task added!"
```

The starting list contains Buy snacks. We want to add Read paper with High priority.

1. Identify three problems involving the validation answer, the saving order, and the success message.
2. Explain how to repair the relevant steps. You can refer to Section 8 instead of copying the entire plan.
3. Write three acceptance checks, including an invalid-input case and a reopening check. Predict the results for a corrected implementation.

:::::::::::::::::::::::::::::::: solution

The validation answer is ignored, so invalid input can reach the add actions. Saving happens before the new task is added, so that save stores the old list. The final message claims success without checking whether saving worked.

A repair uses the returned answer in a condition. Invalid input displays an error and skips adding, updating, and saving. Valid input creates and adds the task, updates the count, saves the updated list, and displays it. Confirm saving only when it succeeds; otherwise make the failure clear. Section 8 supplies one complete version.

Example checks for a corrected implementation:

1. Add Read paper with High priority to the list containing Buy snacks. Expect two incomplete tasks, count `2`, and a priority warning for Read paper only.
2. Submit three spaces. Expect an error with no new task or count change.
3. After a successful save, reopen the app. Expect both tasks, their priorities, and their completion statuses to be restored. This check can expose saving the old list before adding the new task.

Other checks are valid if they describe an action and an observable result. Save-failure behaviour requires its own check; the three examples above do not prove it works.

::::::::::::::::::::::::::::::::::::::::
::::::::::::::::::::::::::::::::::::::::::::::::

### Recap: from an idea to a checkable application

Start with the goal: manage daily tasks. Break it into jobs, describe their behaviour in pseudocode, and decide how information moves between them. Then use those decisions to guide implementation and assess what was built.

The overview below follows adding Read paper to a list that already contains Buy snacks. Use it to explain how variables, state, conditions, loops, functions, dependencies, data flow, persistence, and output connect. A function groups instructions; a loop can sit inside that function; neither is a separate item of data passed along the workflow.

![Task-manager concept overview: a goal is broken into jobs described in pseudocode. Variables name the Read paper input and High priority. A validation function returns an answer to the caller's condition. State changes from one incomplete task to two, the updated list is saved, and a display function loops through the tasks and their priorities to produce output. Dependencies describe prerequisites, arrows show data flow, and verification checks the result against the plan.](fig/task-manager-concepts-overview.png)

[Open or save the full-size overview](fig/task-manager-concepts-overview.png) to keep as a reference.

Before moving on, explain why a returned `true`, a changed list, a stored list, and a displayed list are four different things. Use that explanation to assess the next piece of software an AI generates.

:::::::::::::::::::::::::::::::::::: instructor

## Instructor Notes

**Timing:** Section headings give total minutes, including their exercises, discussion, and solution review. The allocations below total 120 minutes: 80 minutes of explanation/demonstration and 40 minutes of exercises. Breaks are additional. These are pilot estimates to revise after a novice walkthrough.

| Section | Explanation, demonstration, and recap | Exercises |
| --- | ---: | ---: |
| 1. Clarify the problem | 7 | 3 |
| 2. Break it into steps | 10 | 5 |
| 3. Inputs, outputs, variables, state | 12 | 3 |
| 4. Conditions and actions | 11 | 4 |
| 5. Loops | 7 | 3 |
| 6. Functions | 7 | 3 |
| 7. Dependencies and data flow | 7 | 3 |
| 8. Assemble the pseudocode | 10 | 5 |
| 9. Specify and check | 6 | 4 |
| 10. Independent review and overview | 3 | 7 |
| **Total** | **80** | **40** |

**Teaching approach:** Build the task-manager workflow with learners. Ask for predictions before showing outcomes. Keep the example names and priorities consistent: Buy snacks is Normal; Read paper is High. Treat each revisit as an explicitly stated starting state, not an instruction to add another duplicate task to a previous demonstration.

**Section 8:** The pseudocode is a reference for discussion, not a typing exercise. Reuse the validator from Section 6 and the priority-aware display loop from Section 5 rather than reteaching them. No implementation-specific record syntax, task-ID scheme, or storage API is required. Explain that saving can fail after memory changes; the chosen design displays the current state and makes unconfirmed persistence clear.

**Section 9 preparation:** Use the workshop's selected AI environment. For the supplied browser examples, the implementation choices are HTML, CSS, and JavaScript with browser `localStorage`, served through the local example server. Keep those choices in setup/demonstration guidance; the learner's specification describes behaviour. Prepare any live generation before class and allow full generation and code inspection in the separate practice periods.

The supplied starter and validation solution are deliberately limited examples. Both lack priority controls, priority warnings, and a visible total count. The starter also accepts spaces-only descriptions; the validation solution rejects them. Their lack of these full-specification features should be recorded as evidence, not silently described as supported. Do not introduce their source-code syntax here; Topic 2 provides the reading and repair lesson. Use the observation card when software or AI access is unavailable.

**Section 10:** Let learners identify the flaws independently before comparing explanations. The essential findings are ignored validation, saving the old state, and claiming success without confirming saving. Accept equivalent corrected pseudocode and checks; exact wording and function names are not the assessment. Use the final three minutes for the overview and exit question.

**Common misconceptions:**

- "AI will figure out what I mean." Identify which decisions the request leaves open.
- "Pseudocode must look like real code." Assess whether another person can follow its meaning.
- "Every action must equal one function." A function may group several steps, including a loop and a condition.
- "A validation answer is the task." Follow the original description separately from the returned Boolean answer.
- "Displaying means saving." Ask for evidence from reopening after a successful save.
- "If one check passes, the app is correct." Ask which requirements remain untested or unsupported.

**Formative checkpoints:**

- What input and state does each job need?
- Which condition chooses the route, and which action changes state?
- Does the priority check happen for every task?
- What survives a successful save and reopening?
- What observation would disprove a claim that a requirement is met?

**Exit ticket:** With Buy snacks already present, explain the journey of Read paper through input, validation, state change, saving, and display. Identify one variable, one returned answer, one dependency, and the loop. Describe one check that distinguishes a visible change from a persisted change.

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::: keypoints

- Clarify the goal, inputs, expected outputs, and acceptance checks before implementation.
- Decompose the task manager into jobs and connect them with readable pseudocode.
- Variables name values; state describes the current situation; persistence keeps information for later.
- Conditions choose routes, loops repeat actions for items, and functions group reusable instructions.
- Return values go to callers; returning an answer does not itself save or display a task.
- Dependencies describe prerequisites; data flow describes which information each job needs and produces.
- Saving and displaying are separate jobs that need separate evidence.
- Evaluate AI-generated software against the specification and report missing or untested behaviour.

::::::::::::::::::::::::::::::::::::::::::::::::
