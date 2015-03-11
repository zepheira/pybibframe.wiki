# pybibframe developer notes

## Release

You need Github & PyPI update access.

    #Update README.md
    vi README.md
    #Update setup.py LONGDESC with README.md. You can use http://johnmacfarlane.net/pandoc/try/ though you might have to split the conversion in two since it seems to have a length limit
    #Upload to PyPI Test then check the package page at https://testpypi.python.org/pypi/pybibframe
    python setup.py sdist upload -r pypitest
    #Upload to PyPI
    python setup.py sdist upload -r pypi
    #Select tag name
    export RELEASETAG=v0.9.0 #This works for bash. Tweak to taste.
    #Tag release
    git tag -a $RELEASETAG -m "Release of version $RELEASETAG" #Must be double, not single quotes
    #Push the tag to Github
    git push origin $RELEASETAG
    #Hmm how about git push --tags origin master ?
    #Bump version for next release
    vi lib/version.py

Note: if you make a mistake tagging you can undo it using:

    git tag -d $RELEASETAG
    git push origin ":refs/tags/$RELEASETAG"

Assumes you've set up `index-servers` in [`~/.pypirc`](https://docs.python.org/2/distutils/packageindex.html#pypirc) akin to:

    # Tells distutils what package indexes you can push to
    [distutils] 
    index-servers =
        pypi
        pypitest

    # authentication details for live PyPI
    [pypi]
    repository: https://pypi.python.org/pypi
    username: {{your_username}}
    password: {{your_password}}

    # authentication details for test PyPI
    [pypitest]
    repository: https://testpypi.python.org/pypi
    username: {{your_username}}
    password: {{your_password}}