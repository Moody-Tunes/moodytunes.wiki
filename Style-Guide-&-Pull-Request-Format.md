This page contains information on code styling and proper way to open pull requests/issues to have code merged into MoodyTunes.


# Style Standards
When in doubt, use PEP8. It's the standard style guide for Python, incorporated in some fashion by many organizations who use the language. You can read the whole [document on PEP8](https://www.python.org/dev/peps/pep-0008/), but by and large follow these rules and you'll be okay:

### Variable Naming

Variables and functions should be named using `snake_case_syntax`

Classes should be named using `CamelCaseSyntax`

Modules (.py files) should be named using `snake_case_syntax`

Settings (in common.py, common_foo.py) should be named using `UPPER_CASE_WITH_UNDERSCORES`

### Multi-Line Formatting

We use a 120 character line limit. If your code line is longer, use multi line formatting to separate function calls. For nested calls, you can use indentation to align the arguments.

```python
logger.info(
    'Making a super long logging call with {variable_a} and {variable_b}'.format(
        variable_a='my_one_var',
        variable_b='my_other_var'
    )
)
```

### Line Spacing

Two line breaks between class definitions. One line between function declarations.

```python
class MyModule(object):
    var = 'name'

    def some_method(self):
        print('Doing some work...')


class MyOtherModule(objects):
    var = 'other_name'

    def some_other_method(self):
        print('Doing some other work...')
```

### Imports    

Imports should start with standard library imports, then Django imports, then third party imports, then our imports. Each import section should be alphabetized with one newline between each section. When importing many features from one module, you can specify a tuple of objects to import with each object being on a separate line.

```python
import csv
import os

from django.conf import settings

from requests import request

from base.module import (
    my_module_one,
    MyModuleClass,
    MyModuleException,
    helper_function
)
from libs.utils import helper_function
from tunes.models import Emotion
```

If you're using the pre-commit hooks, we use [importanize](https://pypi.org/project/importanize/) to automatically format imports, so you shouldn't have to worry about doing this manually.

### General Syntax ("The Pythonic Way")

Explicit is better than implicit.

Errors should never pass silently. Unless explicitly silenced.

Simple is better than complex. Complex is better than complicated.


# Opening Pull Requests and Issues
We welcome all suggestions for improvements to this project, and simply ask that you follow a standard protocol for contributions:

### 1. Open An Issue

To keep track of the changes made to the codebase, we ask that any changes have an associated issue documenting the reason for the changes and what is expected to be completed. You can open an issue [on the Github Issue page](https://github.com/Moody-Tunes/moodytunes/issues), please try to follow the convention for ticket structure which can be found [in our wiki](https://github.com/Moody-Tunes/moodytunes/wiki/Ticket-Format).

### 2. Write Your Code

After you've written the issue, you can get to working on it. You should checkout a feature branch while doing your work on the ticket.

Branch naming convention: `{ticket_number}-{short-description-here}`
ex. `2-create_spotify_script`

### 3. Open The Pull Request

 Once you've finished writing the feature (and applicable unit tests) open a pull request on Github ([reference](https://help.github.com/articles/creating-a-pull-request/)). The base branch should be `master` for the pull request.