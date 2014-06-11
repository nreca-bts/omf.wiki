### Installation Issue
#### For Windows:

#### For Linux:

NOTE: the following problems happened in a Debian Linux system. The commands may differ from different distribution os Linux systems.

1. **freetype** error when install matplotlib
    ```bash
    ============================================================================
                            * The following required packages can not be built:
                            * freetype
    ```
    It is a dependency of matplotlib, and pip won't install a system-level dependencies. You need to install:
    ```bash
    crn@debian:~/omf-0.1$ sudo apt-get install libfreetype6-dev 
    ```

2. GCC compile:
    ```bash
    gcc: error trying to exec 'cc1plus': execvp: No such file or directory
    error: Setup script exited with error: command 'gcc' failed with exit status 1
    Error in atexit._run_exitfuncs:
    ```
    It is because system using `gcc` to compile matplotlib, instead of using `g++`. To fix it:
    ```bash
    crn@debian:~/omf-0.1$ sudo apt-get install g++
    ```


3. **Python.h** missing:
    ```bash
    ./CXX/WrapPython.h:58:20: fatal error: Python.h: No such file or directory
    compilation terminated.
    error: Setup script exited with error: command 'gcc' failed with exit status 1
    Error in atexit._run_exitfuncs:
    ```
    Python.h is nothing but a header file. It is used by gcc to build applications. You need to install a package called python-dev. This package includes header files, a static library and development tools for building Python modules, extending the Python interpreter or embedding Python in applications. To fix it:
    ```bash
    crn@debian:~/omf-0.1$ sudo apt-get install python-dev
    ```

4. Missing png libs:
    ```bash
    /usr/include/features.h:165:0: note: this is the location of the previous definition
    src/_png.cpp:10:20: fatal error: png.h: No such file or directory
    compilation terminated.
    error: Setup script exited with error: command 'gcc' failed with exit status 1
    Error in atexit._run_exitfuncs:
    ```

5. Nonetype error:
    ```bash
    File "/usr/lib/python2.7/distutils/command/config.py", line 248, in try_link
        self._check_compiler()
      File "/tmp/easy_install-w3AiAT/numpy-1.8.1/numpy/distutils/command/config.py", line 46, in _check_compiler
      File "/usr/lib/python2.7/distutils/command/config.py", line 103, in _check_compiler
        customize_compiler(self.compiler)
      File "/tmp/easy_install-CbBzw1/matplotlib-1.3.1/setupext.py", line 194, in my_customize_compiler
    TypeError: 'NoneType' object is not callable
    Error in atexit._run_exitfuncs:
    Traceback (most recent call last):
      File "/usr/lib/python2.7/atexit.py", line 24, in _run_exitfuncs
        func(*targs, **kargs)
      File "/usr/lib/python2.7/multiprocessing/util.py", line 284, in _exit_function
        info('process shutting down')
    TypeError: 'NoneType' object is not callable
    Error in sys.exitfunc:
    ```
    It is because the when checking the system error, you need to change system encoding from __ascii__ to __utf-8__. To fix it in python command:
    ```bash
    crn@debian:~/omf-0.1$ python 
    Python 2.7.3 (default, Mar 13 2014, 11:03:55) 
    [GCC 4.7.2] on linux2
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import sys
    >>> sys.getdefaultencoding()
    'ascii'
    >>> reload(sys)
    <module 'sys' (built-in)>
    >>> sys.setdefaultencoding("UTF-8")
    >>> sys.getdefaultencoding()
    'UTF-8'
    ```

6. `numpy` and `matplotlib` error:
    ```bash
    Cannot compile 'Python.h'. Perhaps you need to install python-dev|python-devel.
    ```
    It is highly recommended to install numpy and matplotlib separately. Since the compile processing in omf installation is a bit intricate. 
    ```bash
    $ sudo pip install numpy, matplotlib
    ```         