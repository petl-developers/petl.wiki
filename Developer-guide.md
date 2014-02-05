**How do I contribute to ``petl``?**

[The usual GitHub way](https://help.github.com/articles/using-pull-requests): fork the repo, make a pull request. Please run the unit tests before submitting a PR. Please also include unit tests for any new features or functionality you develop.

**How do I run the unit tests?**

The unit tests are designed to be run using [nose](https://nose.readthedocs.org/en/latest/). If you've installed nose you should be able to just run ``nosetests`` from the repo root directory.

**Can ``petl`` have dependencies on 3rd party libraries?**

No, ``petl`` should have no dependencies other than the Python standard library. This to keep life as simple as possible both for maintainers and for first-time installers. If you want to develop a feature which requires a third party library, you can contribute it to the [``petlx`` repository](https://github.com/alimanfoo/petlx) which is a collection of extensions to ``petl``.