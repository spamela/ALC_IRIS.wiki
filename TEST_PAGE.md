## Activity log for VECMA apps

Following VECMA Hackathon on 23-24 Sept 2019 at Brunell university, recording activities.

### Running easyVVUQ with JOREK

easyVVUQ is a tool to launch varying parameter sample scans for a given application. Similarly to Dakota, it can run to launch a blackbox code. The input and output of that blackbox application need to be adapted to the tool. The input is given as a template, including specific flags to change the values of your input variables. Whereas in Dakota the flag to point to a variable value is defined as `{x1}`, for easyVVUQ the flag is defined as `$x1`. However in Dakota you are required to do the preprocessing of the input.template by hand, in your script, in easyVVUQ this is done automatically.<br/>
Following the tutorial, the blackbox step of the workflow is created by a perl script that handles the JOREK input/output. For example, you can use the following file `run_jorek.perl`
```
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/VECMA_apps/easyvvuq_jorek_test.py
```
This script expects the name of the JOREK input file as argument, ie. it is run as:
```
./run_jorek.perl intear
```
and it outputs the expected CSV format for easyVVUQ. In this case, we record the volume and the current, eg. the file `output.csv`:
```
Volume,Current
197.3787825,0.2038152
```
In order to launch easyVVUQ with this script, of course you need to have the code installed, in this case in `/marconi_work/FUA33_ELM-UK/spamela/VECMA/jorek_test/jorek`, and the template input file `intear.template`:
```
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/VECMA_apps/intear.template
```
Here it is clear that we have chosen to allow the variation of three variables, `$R_geo_input`, `$FF_0_input` and `$T_0_input`.<br/>
Finally, we launch easyVVUQ using the python script `easyvvuq_jorek_test.py`
```
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/VECMA_apps/easyvvuq_jorek_test.py
```
This is run as:
```
python3 ./easyvvuq_jorek_test.py
```
It is important to note that the parameter `replicas=2` is quite important. This is designed for code that have some random generator element to them, such that if you run twice with the same input, you might get different outputs. Of course in the case of JOREK, this is not the case, and therefore you could assume that having `replicas=1` is sufficient. However, for some reason the analysis of the final result has a bug and it expects `replicas>=2`. This was raised as an issue on the VECMA-easyVVUQ github.

### Running easyVVUQ-QCGPJ

The VECMA tool easyVVUQ runs your application in serial mode. It just creates the run-dirs with the appropriate input files and then runs each job one after the other. The QCG Pilot-Job (QCG-PJ) is designed to run applications like easyVVUQ in parallel, based on the SLURM scheduler. It has been integrated with easyVVUQ and a tutorial is available to show a simple example for this.<br/>
However, the official [EasyVVUQ Tutorial](https://github.com/vecma-project/VECMAtk/blob/master/tutorials/M12/easyvvuq-qcgpj/guide/EasyVVUQ%20%26%20QCGPJ%20-%20Tutorial.md)
 [https://github.com/vecma-project/VECMAtk/blob/master/tutorials/M12/easyvvuq-qcgpj/guide/EasyVVUQ%20%26%20QCGPJ%20-%20Tutorial.md](EasyVVUQ-QCGPJ tutorial) does not work properly (problems with python dependencies probably). Instead, to run easyvvuq-qcgpj, run the following to install directly the latest version of the tutorial:
```
git clone https://github.com/vecma-project/EasyVVUQ-QCGPJ.git
cd EasyVVUQ-QCGPJ/
module load python/3.6.4
virtualenv ./virtualenvs/easyvvuq-qcgpj2
. ./virtualenvs/easyvvuq-qcgpj2/bin/activate
pip3 install .
python3 ./tests/test_cooling_pj.py
```
this will run all the Campaign runs in /tmp/ directory...
