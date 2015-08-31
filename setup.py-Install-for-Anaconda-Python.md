It took me a while to get SparklingPandas working with my installation of PySpark using Anaconda Python 2.7, so I hope to save others some time.

On my systems Anaconda python is install in /opt/anaconda/...

The simplest and easiest way to get things up and running with anaconda python is the following...

1. Clone the project from github.
1. cd into the project.
1. Run the command: /opt/anaconda/bin/python2.7 setup.py install

It should be that simple.

If you run across workers not being able to find the pandas module "_ImportError: 'No module named pandas'_", add the following to spark-env.sh...

    # PythonPath for PySark Workers
    export PYTHONPATH="/opt/anaconda/lib/python2.7:/opt/anaconda/lib/python2.7/site-packages"

I also updates Anaconda's ipython to the latest, and that handled other errors relating to _hashlib.so missing a "openssl..." method.

    File "/opt/anaconda/lib/python2.7/hashlib.py", line 138, in <module> _hashlib.openssl_md_meth_names)
    AttributeError: 'module' object has no attribute 'openssl_md_meth_names'

Here is the command that I used to update ipython modules in Anaconda...

    ./bin/conda install -y ipython ipython-notebook ipython-qtconsole ipython_genutils



