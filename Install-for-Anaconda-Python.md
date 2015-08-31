It took me a while to get SparklingPandas working with my installation of PySpark using Anaconda Python 2.7, so I hope to save others some time.

On my systems Anaconda python is install in /opt/anaconda/...

The simplest and easiest way to get things up and running with anaconda python is the following...

1. Clone the project from github.
1. cd into the project.
1. Run the command: /opt/anaconda/bin/python2.7 setup.py install

It should be that simple.

If you run across workers not being able to find the pandas module, add the following to spark-env.sh...

    # PythonPath for PySark Workers
    export PYTHONPATH="/opt/anaconda/lib/python2.7:/opt/anaconda/lib/python2.7/site-packages"


