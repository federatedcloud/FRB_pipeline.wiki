For all of the below examples, replace the name **joe** with your name or some other unique name.

# Basic github steps
If you have not already read [this github tutorial](http://rogerdudler.github.io/git-guide/) you should do so before proceeding.

## Clone the repository
On our container, go to `/mnt/data1` and create a directory where you want to store the code.  For example,

    mkdir joe joe/code
Navigate into the directory:

    cd /mnt/data1/joe/code
Clone the repository here:

    git clone https://github.com/federatedcloud/FRB_pipeline

## Create your own working branch
This is helpful if you are planning to make changes you will want to commit.  If you are not, you can stay on the master branch by doing nothing.

    git checkout -b joe_branch

## Change git signature
If you want to make any changes that you will commit, make sure to change the github username and email address so you get credit for your work.

    git config user.name "joe"
    git config user.email "joe@cornell.edu"

## Get the latest changes
If there have been changes to the master branch since you originally cloned the repo, you should get the latest updates.  If you are working in the master branch, you can simply do

    git pull
If you are working in your own branch, you can do either

    git merge master
OR you can do

    git rebase master

# Prepare to run the pipeline
## Make the necessary directories
At this point you will probably want to create a place to store your input data

    mkdir /mnt/data1/joe/data
And a place to store your output from the tests you are running

    mkdir /mnt/data1/joe/output
Feel free to name these however you like.

## Edit the `params.py` file
It will be **necessary** to do this _every_ run to change the `basename` if you are using `combine_mocks`.  If not, you will need to edit this file the first time, and anytime you want to change the data input file, the output location, or the pipeline settings.

### Directories
`fits_dir` - Change this to the location of the directory you created above to hold your data

    fits_dir = "/mnt/data1/joe/data"
`combinefile1` and `2` - change these to the names of the `.fits` files you are using, if you are going to do `combine_mocks`

`basename` - This is either the _output_ name of the file from the `combine_mocks` process, the _input_ name of the `.fits` file that is used for processing, or **_both_**.  If a `.fits` file already exists with this name in the `fits_dir` location when `combine_mocks` is run, it will fail.  If you are _not_ using `combine_mocks`, make sure this name matches the name of the data file you will be processing (minus the `.fits` extension).

`search_dir` - Change this to the location of the directory you created above to hold your output.  You may want to add a subfolder (which will be automatically created if it doesn't exist) for a specific run.

    search_dir = "/mnt/data1/joe/output/test1/"

### Processing Steps
These are binary defines where `0` means don't run and `1` means run.  Each step has a basic description in the comments.  Edit these _per run_ to turn on/off the functionality you want.

### Script Locations
As of right now, the version of PRESTO on the container is newer than the version that was used in the PALFA2 pipeline that was modified by Laura Spitler, so we have to use an older version of `single_pulse_search.py` with some modifications so that we get the correct output for the modulation index calculation to use.  This modified script `mod_sp.py` is included in the spitler_pipeline, so you should modify this path to your version of the script.

The `palfa_mi` path is the modulation index calculation.  It shouldn't need to be modified unless you want it to be.

### Processing Parameters
#### PRESTO Command Parameters
These parameters serve as inputs and flags for PRESTO commands.  These will need to be modified as you see fit to work with the data you are using.  For more information on the particular options for a PRESTO command, try running it from the command-line without any flags, such as:
    rfifind
This will produce informative output about the functionality and options for `rfifind`

#### Maskdata
These are flags used when calling `mask_data`, the modified version of `prepdata`.  These shouldn't need to be modified unless you want to do something different than the normal spitler_pipeline processing.

#### Plotting
This area is currently under construction, so use at your own risk.

# Run the pipeline
Once you are sure that you have all the parameters set correctly in `params.py`, you can simply run the command:

    python run_search.py