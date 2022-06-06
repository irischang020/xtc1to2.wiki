Welcome to the xtc1to2 wiki!

**Set Up Environment**
* Source psana2 environment  
`unset LD_LIBRARY_PATH`  
`unset PYTHONPATH`  
`source /cds/sw/ds/ana/conda2/manage/bin/psconda.sh`  
`conda deactivate`  
`conda activate ps-4.5.10`  
`RELDIR=/cds/home/m/monarin/lcls2` # Please use Mona's psana2 env  
`export PATH=$RELDIR/install/bin:${PATH}`  
`pyver=$(python -c "import sys; print(str(sys.version_info.major)+'.'+str(sys.version_info.minor))")`  
`export PYTHONPATH=$RELDIR/install/lib/python$pyver/site-packages`  
`export TESTRELDIR=$RELDIR/install` # for procmgr  
`export MANPATH=$CONDA_PREFIX/share/man${MANPATH:+:${MANPATH}} ` # needed by Ric to get correct libfabric man pages  

* Set up Python path to use Mona’s xtc1to2 package.  
`git clone git@github.com:monarin/xtc1to2.git`  
`export PYTHONPATH=$<PATH_TO_xtc1to2>:$PYTHONPATH `

**Launch**  
As of now, please launch the following two programs in the same node:
* Open a terminal and launch service  
       `python zmq_pull.py`
* Open another terminal and set up environment  
`source /reg/g/psdm/etc/psconda.sh`  
`conda activate ana-4.0.38-py3`  
`export PYTHONPATH=$<PATH_TO_xtc1to2>:$PYTHONPATH`  
* Launch conversion in the second terminal  
       `python zmq_push.py`


Note that the two terminals must be on the same psanagpu node so for push and pull to work.