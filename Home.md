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