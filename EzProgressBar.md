# 1. Tutorial
## 1.1 Installation
- Go to github, and copy/paste (or download) [EzProgressBar.py](https://github.com/N3ROO/EzAPI/blob/master/EzProgressBar/EzProgressBar.py). Then, do the same thing for [requirements.txt](https://github.com/N3ROO/EzAPI/blob/master/EzProgressBar/requirements.txt).

- Open a terminal in the folder where is located requirements.txt, and type:
```shell
pip install -r requirements.txt
```

- Now that you have the required libraries, you can put EzProgressBar.py in your project, by writing:
```python
from EzProgressBar import EzProgressBar
```

## 1.2 Create and update a progress bar

![EzProgressBar_Preview](https://github.com/N3ROO/EzAPI/raw/master/EzProgressBar/images/EzProgressBar_preview1.PNG)

- Create the window
```python
progress_window = EzProgressBar('My progressbar window',
                                'Sleeping',
                                'still sleeping')
```

- Update the progression at any time :
```python
progress_window.set_progress(10)
```

- Close the window once it's done :
```python
progress_window.close()
```

# 2. EzProgressBar class

- Public functions:
    - [Constructor](#211-constructor)
    - [set_progress](#212-set_progress)
    - [set_icon](#213-set_icon)
    - [set_title](#214-set_title)
    - [set_description](#215-set_description)
    - [center_window](#216-center_window)
    - [close](#217-close)
- Private function:
    - [__update__](#221-__update__)

## 2.1 Public functions
### 2.1.1 Constructor
```python
    def __init__(self, win_title, title, description, icon_path=None):
```
**Description:**

It inits the window and its components.

**Arguments:**
- `win_title {str}`: Title of the window,
- `title {str}`: Title of the progress,
- `description {str}`: Description of the progress,

**Keyword Arguments:**
- `icon_path {str}`: The path of the icon : it can be either relative or absolute (default: {'none'}).

***

### 2.1.2 set_progress
```python
    def set_progress(self, progress, title='', description=''):
```
**Description:**

It changes the information of the progress window :
- Progress : 0<x<100,
- Title : if "" then it won't change,
- Description : if "" then it won't change.

**Arguments:**
- `progress {int}`: Progression in % (between 0 and 100 included).

**Keyword Arguments:**
- `title {str}`: Title of the progress (default: {''})
- `description {str}`: Description of the progress (default: {''})

***

### 2.1.3 set_icon
```python
    def set_icon(self, icon_path):
```

**Description:**

It changes the window icon.

**Arguments:**
- `icon_path {str}`: The path of the icon : it can be either relative or absolute (default: {'none'}).

***

### 2.1.4 set_title
```python
    def set_title(self, title):
```

**Description:**

It changes the progress title.

**Arguments:**
- `description {str}`: The new title.

***

### 2.1.5 set_description
```python
    def set_description(self, description):
```

**Description:**

It changes the progress description.

**Arguments:**
- `description {str}`: The new description.

***

### 2.1.6 center_window
```python
    def center_window(self):
```

**Description:**

It centers the window.

***

### 2.1.7 close
```python
    def close(self):
```

**Description:**

It closes the window.

## 2.2. Private function
### 2.2.1 __update__
```python
    def __update__(self):
```

**Description:**

It updates the window.