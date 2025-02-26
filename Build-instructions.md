# Build process

## Linux

You can follow the instructions listed for the Docker image : https://github.com/fhamonic/gecot_docker/blob/main/Dockerfile

## Windows (x86)

Install the conan package manager (https://docs.conan.io/2) and 

    pip install conan

In a dedicated folder clone the following git repositories:

    git clone https://github.com/fhamonic/melon.git
    git clone https://github.com/fhamonic/mippp.git
    git clone https://github.com/fhamonic/gecot.git

Install the provided conan profile:

    copy gecot/misc/mingw_gcc13 %HOMEPATH%/.conan2/profiles/

Then build each repository:

    cd melon
    git checkout cbcf358
    conan create . -u -b=missing -pr=mingw_gcc13
    cd ../mippp
    git checkout e5b5f71
    conan create . -u -b=missing -pr=mingw_gcc13
    cd ../gecot
    git checkout 32982d2
    conan build . -of=build -b=missing -pr=mingw_gcc13


# Install MILP solvers

## CBC

### Using coinbrew :

#### Ubuntu requirements

    sudo apt install build-essential git gcc-9 g++-9 cmake gfortran

#### Manjaro requirements

    pacman -Sy install base-devel git cmake gcc-fortran

#### Instructions
    mkdir coinor
    cd coinor
    git clone https://github.com/coin-or/coinbrew
    ./coinbrew/coinbrew fetch Cbc:releases/2.10.12
    ./coinbrew/coinbrew build Cbc:releases/2.10.12 --enable-cbc-parallel

then either add to your .bashrc :

    export PATH="$PATH:<path_to>/coinor/dist/bin/"

or specify the path to cbc using the parameter --cbc-path=<path_to>/coinor/dist/bin/cbc




## Gurobi : https://www.gurobi.com/

Register and download gurobi : https://www.gurobi.com/features/academic-named-user-license/

    ./linux64/bin/grbgetkey <licence_key>
    cd linux64/src/build
    make
    mv libgurobi_c++.a ../../lib

then add to your .bashrc :

    export GUROBI_HOME="<path_to>/linux64"
    export PATH="$PATH:$GUROBI_HOME/bin"
    export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$GUROBI_HOME/lib"
