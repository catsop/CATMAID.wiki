## Testing

A simple test setup can be used from within `django/projects/mysite/`. Being in a `virtualenv` and having install ipython (`pip install ipython`), it is straight forward to use `./manage.py shell` to communicate with the Catsop environment. In IPython you can edit files and run them after saving/closing with `%edit <filename>`.

To e.g. test the segment guarantor one could do:

```
from tests.testsopnet import SopnetTest, print_locations                
import pysopnet as ps                                                   
                                                                        
# Setup Sopnet environment                                              
st = SopnetTest(project_id=2, raw_stack_id=3, membrane_stack_id=4,      
        block_width=256, block_height=256, block_depth=10, core_width=1,
        core_height=1, core_depth=1, loglevel=3)                        
st.clear_database(clear_slices=False, clear_segments=True)              
st.setup_sopnet(loglevel=3)                                             
st.log("Starting blockwise Sopnet")
config = st.get_configuration()                                         
                                                                        
# Test                                                                  
request = ps.point3(0,0,0)                                              
                                                                        
segmentGuarantorParameters = ps.SegmentGuarantorParameters()            
                                                                        
sg = ps.SegmentGuarantor()                                              
missing = sg.fill(request, segmentGuarantorParameters, config)          
                                                                        
print_locations(missing)                                                

request = ps.point3(0,0,0)                                              
sliceGuarantorParameters = ps.SliceGuarantorParameters()
slg = ps.SliceGuarantor()
slg.fill(request, sliceGuarantorParameters, config )

```

If you don't want to provide all the IDs ans sizes for every test, you can also use the following variables in `settings.py`: `SOPNET_PROJECT_ID`, `SOPNET_MEMBRANE_STACK_ID`, `SOPNET_RAW_STACK_ID`, `SOPNET_BLOCK_WIDTH`, `SOPNET_BLOCK_HEIGHT`, `SOPNET_BLOCK_DEPTH`, `SOPNET_CORE_WIDTH`, `SOPNET_CORE_HEIGHT`, `SOPNET_CORE_DEPTH`, `SOPNET_CATMAID_HOST`, `SOPNET_COMPONENT_DIR`, `SOPNET_LOGLEVEL`. The `SopnetTest` class will pick them up if you don't provide constructor arguments.

Test data sets can also be created from within the virtualenv:

```
from tests.testsopnet import create_testdata
create_testdata()
```

It will display the IDs of the generated project and stacks when it finished. You can copy these lines into your `settings.py` file and the test class used above will make use of it if you don't provide these IDs to the constructor.