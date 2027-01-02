# Chapter 02: Project Folder and Virtual Environment Setup

## 1. Introduction

Before starting Django development, we need to create a project folder and a Python Virtual Environment.

A Virtual Environment helps us manage Python packages separately for each project.

## 2. Create Project Folder

Open Terminal on MacBook.

Run the following command:

```bash
mkdir django_learning
```

This command creates a folder named `django_learning`.

## 3. Navigate Into Project Folder

```bash
cd django_learning
```

This command moves us inside the project folder.

## 4. Create Virtual Environment

On macOS:
```bash
python3 -m venv .venv
```
On Windows:

```bash
python -m venv myenv

```


This command creates an isolated Python environment named `.venv`.

## 5. Activate Virtual Environment

On macOS:

```bash
source .venv/bin/activate
```
On Windows:

```bash
venv\Scripts\activate
```

After activation, you should see `(.venv)` at the beginning of your Terminal prompt.

Example:

```bash
(.venv) your-mac django_learning %
```

## 6. What Is a Virtual Environment?

A Virtual Environment is an isolated Python environment used to manage project-specific packages and dependencies.

### Advantages

1. Keeps project dependencies separate.
2. Avoids package version conflicts.
3. Makes project management easier.
4. Helps maintain clean development environments.

## 7. Useful Commands

| Command | Purpose |
|---|---|
| `mkdir folder_name` | Create a folder |
| `cd folder_name` | Enter a folder |
| `python3 -m venv .venv` | Create virtual environment |
| `source .venv/bin/activate` | Activate environment |
| `deactivate` | Deactivate environment |

## 8. Important Note

Always activate your Virtual Environment before installing Django or other project dependencies.

## 9. Practice Tasks

1. Create a folder named `django_learning`.
2. Navigate inside the folder.
3. Create a Virtual Environment.
4. Activate the environment.
5. Verify that `(.venv)` appears in Terminal.

## 10. What I Learned Today

- Creating a Django project folder.
- Using Terminal commands.
- Creating a Python Virtual Environment.
- Activating and deactivating Virtual Environment.
- Understanding project-specific dependencies.

---

**Next Chapter:** Installing Django Using pip.

**Learning Path:** Python Full Stack Development
