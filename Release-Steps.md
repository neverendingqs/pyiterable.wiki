# Introduction
This page outlines the steps for creating a new release. This assumes:

* The latest build on master is passing on [Travis CI](https://travis-ci.org/neverendingqs/pyiterable)

# Creating a Release

## setup.py

Update [setup.py](https://github.com/neverendingqs/pyiterable/blob/master/setup.py) to the latest semantic version (e.g. `version='0.1.0',`)

## Read the Docs
Note: all features are not considered complete unless the code docs are completed!

Documentation updates include:

* Update the [release notes](http://pyiterable.readthedocs.org/en/latest/#release)

## PyPI

Run the following (based on [Packaging your Project](https://python-packaging-user-guide.readthedocs.org/en/latest/distributing.html#packaging-your-project)):

* `python setup.py sdist`
* `python setup.py bdist_wheel`
* `twine upload dist/* -r pypi` or `twine upload dist/* -r pypitest` (based on `./pypirc` contents)

## Github
The Github-related work includes:

* Create a new tag for the release; example: `git tag -m "v0.1.0" v0.1.0 d15801747226e1b76f420b66d309d94c3348affa`
* Push the tags to the repo: `git push origin v0.1.0`
* Draft a new release at the [releases page](https://github.com/neverendingqs/pyiterable/releases), and include a link to the [release notes](http://pyiterable.readthedocs.org/en/latest/#release). Releases should be named after the semantic version number (e.g. `0.1.0`).

# Notes

## Useful Links

* [Packaging and Distributing Projects](https://python-packaging-user-guide.readthedocs.org/en/latest/distributing.html)
* [Semantic Versioning 2.0.0](http://semver.org/)
* [Test PyPI Server](https://wiki.python.org/moin/TestPyPI)

## Removing a tag from remote

If you made a mistake with tagging, run [git push --delete origin tagname](http://stackoverflow.com/questions/5480258/how-to-delete-a-remote-git-tag) to remove the tag from remote.

## Installing from the test PyPI server
This is useful if you want to upload it to the test server to test it out first. Run `pip install -i https://testpypi.python.org/pypi pyiterable`