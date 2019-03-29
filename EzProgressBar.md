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

##