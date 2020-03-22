## Table of contents
* [Python Zen](###python%20zen)
* [Decalogue](###decalogue)
* [Inspirations](###inspirations)

### Python Zen

```python
import this
```

__The Zen of Python, by Tim Peters__

_Beautiful is better than ugly._<br>
_Explicit is better than implicit._<br>
_Simple is better than complex._<br>
_Complex is better than complicated._<br>
_Flat is better than nested._<br>
_Sparse is better than dense._<br>
_Readability counts._<br>
_Special cases aren't special enough to break the rules._<br>
_Although practicality beats purity._<br>
_Errors should never pass silently._<br>
_Unless explicitly silenced._<br>
_In the face of ambiguity, refuse the temptation to guess._<br>
_There should be one-- and preferably only one --obvious way to do it._<br>
_Although that way may not be obvious at first unless you're Dutch._<br>
_Now is better than never._<br>
_Although never is often better than *right* now._<br>
_If the implementation is hard to explain, it's a bad idea._<br>
_If the implementation is easy to explain, it may be a good idea._<br>
_Namespaces are one honking great idea -- let's do more of those!_<br>

### Decalogue

1. Indentation

    __Four__ spaces. Always.<br>
    When using tab - set its size to __4__ spaces.<br>
    Or use PyCharm - it takes care of it for you.<br>

2. Line of code's size

    __80__-__100__ characters.<br>
    PyCharm does that work for you too.<br>

3. Naming

    __Variables, functions, methods, packages, modules__<br>
      `lower_case_with_underscores`

    __Classes and Exceptions__<br>
      `CapWords`

    __Protected methods and internal functions__<br>
      `_single_leading_underscore(self, ...)`

    __Private methods__<br>
      `__double_leading_underscore(self, ...)`

    __Constants__<br>
      `ALL_CAPS_WITH_UNDERSCORES`

    <br>

    __General convention__ <br>
    > Variable and class names should be nouns or noun phrases<br>
    > Function names should be verb or verb-object phrases <br>
    > __Hint 1:__ It is a good practice to start name of the function that returns bool variable with "is"<br>
  
   <br>
    
    __Avoid one letter variables, especially I,O,l__<br>
    > The greater the scope, the longer the identifier<br>
    > Exception: short blocks of code, where meaning of the letter is obvious, eg.<br>
    
    ```python
    for e in elements:
        print(e)
    ```
    ![One letter variables - risky](https://github.ibm.com/natalia-lis/ibm_wroc.py/blob/master/pictures/naming_err.png)

4. Import modules

    All imports should be placed at the top of the script (just after shebang and coding declaration (eg. UTF-8).<br>
    Divide them into __three__ groups, separated by one empty line.
    
    ```python
    import os         # system imports
    
    import pyautogui  # third-party imports
    
    import my_module  # local source tree imports
    ```
   
    <br>
    
    > How to import own module that isn't in the current directory?<br>
    >Just append the path to the module before
    
    ```python
    sys.append.path('PATH_TO_MODULE')
    ```

5. Documentation

    Use docstrings: ''' ''' or """ """ <br>
    For functions that are obvious oneline comment is enough. <br>
    Multiline comments should consist of:
    
    `Summary<br>
    Usage case<br>
    Arguments<br>
    Data type of returned variables` 
    
    Try to avoid comments (#) - it is said that nobody pays attention to them. <br>
    Invest your time in buliding clear code instead of comments.
    
6. Use main() function

7. (Usually) Surround assignments and relation with white space:
    `x = 5`

    No spaces are allowed for named parameter/argument assignments:
    `func(a=1,b=3)`

8. __Idioms__

    Assign one value to two variables <br>
    `a = b = 1` <br>
    `a, b = 1, 1` <br>

    Swap variables <br>
    `a, b = b, a`

9. __Avoid magic numbers__

    Magic number is a number represented by constant <br>
    Generally, name it (unless this value appears in program only once) <br>
    ```python
    import time
    
    
    PAUSE = 10
    time.sleep(PAUSE)
    ```

_To be continued_

<br>

___
### Inspirations
Based on [https://gist.github.com/sloria/7001839](https://gist.github.com/sloria/7001839)
[Good Habits for Great Coding: Improving Programming Skills with Examples in Python](https://ibmb24.skillport.com/skillportfe/main.action?path=summary/BOOKS/141387)
