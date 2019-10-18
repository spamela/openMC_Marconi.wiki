Follow these steps to install openMC on Marconi and run the tutorial from J.Shimwell at [https://github.com/Shimwell/openmc_workshop.git](https://github.com/Shimwell/openmc_workshop.git).

Download build scripts and environment files:
 mkdir openMC
 cd openMC
 wget https://raw.githubusercontent.com/spamela/openMC_Marconi/master/build_openMC.sh
 chmod +x ./build_openMC.sh
 wget https://raw.githubusercontent.com/spamela/openMC_Marconi/master/setup_env
 . ./setup_env

Install local user git modules
 wget https://bootstrap.pypa.io/get-pip.py && python3 get-pip.py --user
 ./build_openMC.sh pip

Install openMC
 ./build_openMC.sh openmc