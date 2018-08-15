Welcome to the AOS-Lesson wiki!

Order of Operations:
1. Test code in python notebook
2. Write functions to modularize code and clean it up
3. Create a .py script of code so that you can run it outside of the notebook, more efficiently
4. Debugging all the time!

* [Anaconda](https://anaconda.org/)
* [Community curated packages for installation (checked version, etc.)](https://conda-forge.org/)
Add this to the command line: 'conda config --add channels conda-forge' to check forge for the latest installation when downloading a package

Create an environment for each project to install your packages. Project-specific and can control the versions better. You can send this .yml environment file to share the environment you are using for a project and they can download the same material. This is good for sharing, documentation, and checking your versions of packages. 

* conda info --envs (check what environments you have)
* conda env export -n pyaos-lesson -f environment.yml (export environment)
* cat environment.yml (look at what's in the environment .yml file you just created)
* source activate pyaos-lesson (active the environment you want to use; use 'source' when in bash or 'conda', use just 'active name' when in python)

Before opening Jupyter Notebook for the project, first 'source activate env_name' in bash shell. Then, open the notebook within the specific environment, rather than the base environment, which now has all of your necessary packages.

Visualization
* [cmocean](https://matplotlib.org/cmocean/)

Python Debugging with the **pdb** function
* 'import pdb' #python debugging 
* 'pdb.set_trace()' #put a 'tracer' into code to help with debugging while in the command line.
* Type 'n' for next line
* At the pdb checkpoint, you can look into code like 'month' or 'print(cube)' to figure out if the files are loading properly, the input parameters are good, etc.
* to exit the debugger, type 'c'. It exits the script that is running.

Using **argparse** to run your python script from the shell:
* has its own syntax separate from python, since it is used as an interface to connect bash shell script (terminal) to your python script.
* Added the option to add gridlines (T/F), when you change the default code to include the option of 
* 'python plot_precipitation_climatology.py data/pr_Amon_ACCESS1-3_historical_r1i1p1_200101-200512.nc  Aug --gridlines test.png'

Version Control
* git
* git init (initialize git control)
* git status (check status)
* git add 'filename'
* git commit -m "Initial commit of precip script"
* git diff (look at the difference between versions of the code)
* git log (all commits, messages, and commit unique identifiers)
* git diff HEAD (compare with most recent version, at the 'head' of the repository)
* git diff HEAD~3 (compare with most recent version, at the 'head' of the repository)
RESTORE code:
* git checkout HEAD filename (e.g. git checkout HEAD plot_precipitation_climatology.py)
To connect to online GitHub repository:
* create the online repository on github, and get the https:// link
In the terminal, type:
* git remote add origin 'link'
You can call it whatever you want, but the 'origin' is the online repo that your local files are being stored in
* git push origin master (push the origin to master)

Data Provenance:
* pip install cmdline-provenance (install the command-line provenance -- append history attribute of the netCDF file to include a record of the changes made)