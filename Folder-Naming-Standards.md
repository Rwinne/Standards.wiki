# Project Standards

All projects need to follow the naming standard and should be backed up on the server at the end of every day.

The first main for any project will start with the corresponding letter and workcell number. At the end of every day, you will need to update the server with the latest mains for each of your projects:

- **Direct Series / Direct Series+ machines:** update the **Machine Software Folder**
- **Engineered / Custom machines:** update the **Programming Folder**

---

## Example Project

- **Project:** `ABCD1234`  
- **Workcell:** `A5678`

The first main for this project will be named:

- `A5678_M1A`

As you make changes to the main you will need to create new revs:

- `A5678_M1B`
- `A5678_M1C`
- *(continue as needed)*

---

## Before Turnover to QA

Before turning over a project to QA you will create a **dated folder** with today’s date.

### Dated Folder Naming

Use the format:

- `YYYY-MM-DD`

Example:

- `2026-02-04`

---

## Dated Folder Contents

### Workcells

Inside the dated folder will be the following for **Work Cells**:

1. Final main with a rev of `_M01`
2. Latest `CONFIG` folder
3. Latest `Lib` folder *(unused libraries removed)*
4. Latest `DEP` folder
5. PathMaster backup

### PLCs

Inside the dated folder will be the following for **PLCs**:

1. Final main with a rev of `_M01`
2. `Component’s` folder *(includes B&R and TechnoSoft folders)*
3. `Profiles` folder *(IR’s only)*

---

## Completion Email

At this point you should send out an email saying that **programming is complete** and your workcell is ready for **customer service**.

---

## Rules for Post-_M01 Changes

If any changes need to be made to the `_M01` revision:

- **Do not** create an `_M02` rev.
- Instead, change the `M01` main to an `_M1n` revision.
- After changes are complete, replace the updated main in the dated folder as `_M01`.

### Final Delivery Rule

When a project leaves PVA there should be:

- **One dated folder**
- **One `_M01` main** inside it
