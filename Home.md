Welcome to the ECmean4 wiki!

A few instructions for developers: 

In the workflow, two calls at `flake8` are carried out: the first one produces errors and makes the workflow fail. It actually checks for undefined variables and syntax errors.

```
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
````

The second produce a full report under the form of a warning. Line length is set according to Github standard.

```
flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
````

It would be important to run those tests BEFORE doing a pull request or a commit on the main
A very basic way to fix the most of the minor issue that arise from coding is running `autopep8`

```
autopep8 --in-place --max-line-length=127 --recursive .
```

You can add the ``--aggressive`` flag to remove also trailing whitespaces.



