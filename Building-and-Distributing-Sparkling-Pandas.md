# PyPI

# Conda
## Configuring Conda Build
The conda build is configured via meta.yml and build.sh. Once built, you can publish a package to binstar, to appropriate channel.

Contact Juliet (@jhlch on github, @j_houg on twitter) for BinStar credentials if you need them.
There are three channels you can publish artifacts to-- main, test, and dev.

In order to create a recipe for Conda to build from, I ran:

    conda skeleton pypi sparklingpandas

in the repo's build dir.

Comment: In order to build and install the conda package locally, I mostly followed [these instructions.](http://conda.pydata.org/docs/build_tutorials/pkgs.html) This amounted to running:

    conda install conda-build
    conda config --add channels https://conda.anaconda.org/blaze #so py4j is available
    conda build sparklingpandas

We can test the packaging by installing it locally.

    conda install --use-local sparklingpandas

We should then also generate packages for all platforms:

    conda convert --platform all <path to your platform's build>
