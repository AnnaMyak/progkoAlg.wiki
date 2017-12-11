Welcome to the progkoAlg wiki!
**install OpenCV (c/cpp)**

with OpenMPI
to compile (Files: main.cpp, CMakeLists.txt, testimage)
1)cmake .
2)make 
3)mpiexec -n 4 ./test mario2.png

Test without OpenMPI
to compile (Files: main.cpp, CMakeLists.txt, testimage)
1)cmake .
2)make 
3)./test test.png