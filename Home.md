## Testing

A simple test setup can be used from within `django/projects/mysite/`. Being in a `virtualenv` and having install ipython (`pip install ipython`), it is straight forward to use `./manage.py shell` to communicate with the Catsop environment. In IPython you can edit files and run them after saving/closing with `%edit <filename>`.

Before using CATSOP you must declare a few settings in your `settings.py` file. If using a new CATSOP CATMAID installation, these should already be set up for you.

```python
## SOPNET configuration
SOPNET_COMPONENT_DIR = 'CATMAID_WRITABLE_PATH/slicemasks'
# SOPNET must connect to the same PostgreSQL database as CATMAID, but you may
# want to specify different connection parameters here so that SOPNET workers
# use different credentials. Dictionary format is the same as Django's.
SOPNET_DATABASE = DATABASES['default']
SOPNET_LOG_LEVEL = pysopnet.LogLevel.Debug
```

### Creating a segmentation configuration

To prepare CATMAID data (project and stacks) for use with CATSOP, you must create a segmentation configuration that specifies its parameters. If you have an existing project, raw image data stack and membrane probability stack to use, it can be used to create a segmentation configuration from within the virtualenv:

```python
from djsopnet.models import SegmentationConfiguration
sc = SegmentationConfiguration.create(project_id, raw_stack_id, membrane_stack_id)
print sc.id
```

Test data sets with an example stack can also be created from within the virtualenv:

```python
from tests.testsopnet import create_testdata
create_testdata()
```

This will display the segmentation configuration ID of the generated data when finished. You can copy this line into your `settings.py` file and the test class used above will make use of it if you don't provide a segmentation configuration ID to the constructor.

### Running segmentation guarantors

Once a segmentation configuration has been created, SOPNET can easily be invoked from within the Django shell. For example, to test the segment guarantor one could do:

```python
from tests.testsopnet import SopnetTest                
import pysopnet as ps                                                   
                                                                        
# Setup Sopnet environment                                              
st = SopnetTest(segmentation_configuration_id=4,      
        block_width=256, block_height=256, block_depth=10,
        core_width=1, core_height=1, core_depth=1,
        stack_scale=0, log_level=ps.LogLevel.Debug)                        
st.clear_database(clear_slices=False, clear_segments=True)              
st.setup_sopnet()                                             
st.log("Starting blockwise Sopnet")
config = st.get_configuration()                                         
                                                                        
# Test                                                                  
request = ps.point3(0,0,0)                                              
                                                                        
segmentGuarantorParameters = ps.SegmentGuarantorParameters()            
                                                                        
sg = ps.SegmentGuarantor()                                              
missing = sg.fill(request, segmentGuarantorParameters, config)          
                                                                        
print ', '.join(map(str, missing))                                                

request = ps.point3(0,0,0)                                              
sliceGuarantorParameters = ps.SliceGuarantorParameters()
slg = ps.SliceGuarantor()
slg.fill(request, sliceGuarantorParameters, config)

```

If you don't want to provide all the arguments for every test, you can also use the following variables in `settings.py`: `SOPNET_TEST_SEGMENTATION_CONFIGURATION_ID`, `SOPNET_TEST_BLOCK_WIDTH`, `SOPNET_TEST_BLOCK_HEIGHT`, `SOPNET_TEST_BLOCK_DEPTH`, `SOPNET_TEST_CORE_WIDTH`, `SOPNET_TEST_CORE_HEIGHT`, `SOPNET_TEST_CORE_DEPTH`, `SOPNET_TEST_STACK_SCALE`. The `SopnetTest` class will pick them up if you don't provide constructor arguments.

Test scripts are also provided to run each of these guarantors for you using the `SOPNET_TEST` variables defined in `settings.py`:

```python
%run testsliceguarantor.py
%run testsegmentguarantor.py
%run testsolutionguarantor.py
```