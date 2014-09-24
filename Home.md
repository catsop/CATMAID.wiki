## Testing

A simple test setup can be used from within `django/projects/mysite/`. Being in a `virtualenv` and having install ipython (`pip install ipython`), it is straight forward to use `./manage.py shell` to communicate with the Catsop environment. In IPython you can edit files and run them after saving/closing with `%edit <filename>`.

To e.g. test the segment guarantor one could do:

```
import os                                                               
                                                                        
os.environ["DJANGO_SETTINGS_MODULE"] = "settings"                       
                                                                        
from djsopnet.views import create_project_config, _clear_djsopnet       
from djsopnet.views import _setup_blocks                                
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
```

To easily create a test data set, you can use the code below. You should be in the virtualenv and run it from withing `manage.py shell`.

```
def create_testdata():                                                                      
        # Create test stack for raw data                                                    
        sr = Stack(title="Catsop Test Raw",                                                 
                image_base='http://neurocity.janelia.org/catsop/data/catsop_test_raw/',     
                resolution=Double3D(4.0, 4.0, 4.0),                                         
                dimension=Integer3D(1024, 1024, 20),                                        
                tile_height=1024,                                                           
                tile_width=1024,                                                            
                file_extension='png')                                                       
        sr.save()                                                                           
                                                                                            
        # Create test stack for membrane data                                               
        sm = Stack(title="Catsop Test Membrane",                                            
                resolution=Double3D(4.0, 4.0, 4.0),                                         
                dimension=Integer3D(1024, 1024, 20),                                        
                image_base='http://neurocity.janelia.org/catsop/data/catsop_test_membrane/',
                tile_height=1024,                                                           
                tile_width=1024,                                                            
                file_extension='png')                                                       
        sm.save()                                                                           
                                                                                            
        # Create new test project                                                           
        p = Project(title="Catsop Test")                                                    
        p.save()                                                                            
                                                                                            
        # Link both stacks to project                                                       
        psr = ProjectStack(project=p, stack=sr)                                             
        psr.save()                                                                          
        psm = ProjectStack(project=p, stack=sm)                                             
        psm.save()                                                                          
                                                                                            
        print("SOPNET_PROJECT_ID = %s", p.id)                                               
        print("SOPNET_RAW_STACK_ID = %s", sr.id)                                            
        print("SOPNET_MEMBRANE_STACK_ID", sm.id)                                            
```