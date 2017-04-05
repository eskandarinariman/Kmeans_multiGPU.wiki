# 5 April
for calling a kernel its prototype should be defined in c code (header is preferred), then in the body should be in .cu file with extern "C" at the beginning of it.       
in header: `int callKernel();`          
in .cu file: `extern "C" int callKernel(){     
    kernel<<<,>>>();          
}`