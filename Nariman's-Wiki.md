# 5 April
* For calling a kernel its prototype should be defined in c code (header is preferred), then in the body should be in .cu file with extern "C" at the beginning of it.       
in header: `int callKernel();`          
in .cu file: `extern "C" int callKernel(){     
    kernel<<<,>>>();          
}`

* In cuda-aware-MPI we need to set device before initialize the MPI; however, I do not know why should we set device!
* In order to use cuda-aware-MPI there is no need to modify the code! you can call send and recv for device buffers
* In building phase nvcc will build .cu and mpicc build the mpi codes, and mpicc used to link these object files; however, for run using mpiexec we need to tell the tool that we are using cuda-aware!     
simple MPI: (it is not using openMPI)    
`mpiexec -np 2 ./jacobi_cuda_normal_mpi -t 2 1`      
cuda aware MPI:  
`MV2_USE_CUDA=1 mpiexec -np 2 --exports=MV2_USE_CUDA ./jacobi_cuda_aware_mpi -t 2 1`b     

* Integeration of MPI and cuda is done. Makefile is provided to make the project   
* the executable is not tested.

