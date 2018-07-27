See our [HackMD raw notes](https://hackmd.io/yV4qDRZHTbelCLnW-YQJuA?both#Project-Bangarang-%E2%80%93-Zhang-et-al-2014---These-are-not-the-kmers-you%E2%80%99re-looking-for)

----------------------------------------------------

## 1. Origin pipeline (AWS)
Follow the README on
https://github.com/dib-lab/2013-khmer-counting

-------------------------------------------------------------------------
## 2. Jetstream pipeline
<font color='red'> Key concept is that it is actually working at this moment. Today: 2018-07-26 </font>

### 2.2 Download the datasets and corrected software_install.sh file
```
#a. login into your jetstream instance
ssh usrname@ip_adress 

#b. Navigate to your volume (or any other directory you'd like to work, such as /home/$USER)
cd /vol_b  

#c. Download or clone the git repository and dataset
git clone https://github.com/ngs-docs/ngs-scripts
git clone https://github.com/Yingru/2013-khmer-counting.git

cd 2013-khmer-counting/

#d. Download the dataset
curl -O http://public.ged.msu.edu.s3.amazonaws.com/2013-khmer-counting/2013-khmer-counting-data.tar.gz

tar xzf 2013-khmer-counting-data.tar.gz  # size: 5731M => 19 GB

#e. Install the softwares
cd pipeline/
bash software_install.sh
```

NOTE: we are aware that sometimes the installing will get interrupted, due to there are two links for the softwares are not stable. If you are lucky, clean the ` rm -r /usr/local/src/*` and re-run `bash software_install.sh` a few times, it should work.

 If you are super in-patient, try to download the files by hand: it should be the two links to `KAnalyze` and `QUAST` causing the issue.


### 2.3 Run the pipeline
- option A, you can choose to run the origin files, which may take up to a good few hours
- option B, or you can run a smaller test files, just to get a taste of how's the workflow looks like

```bash
#a. for option A (run the full files, ignore this step), to selected 1/1000 of the original size, if you want a larger test_file, use ./subset_files_10 one
./subset_files_1000   

#b. run the pipeline
make KHMER=/usr/local/src/khmer
```
- Note, you can run the **Makefile** step-by-step, for example:
`make khmer` will only run `khmer`, `make jellyfish` will only run `jelly` fish. 

Now you suppose to have all the files produced and ready to make plots.

### 2.4 Generate paper

```
#a. copyig data
make copydata

#b. Run the ipython notebook server
cd ../notebook
ipython notebook --no-browser --ip=* --port=80 &

#c. checking hostname and loggin in your brower: http://hostname
echo $hostname

#d. on the top cell, click run all

cd ../
make 
```
The final results will be the paper itself. :)

-------------------------------------------------------------------------
## 3. Docker container pipeline

### 3.1 Build container from scratch
If you like to build the docker container from scratch (which may take around 30 mins), you can build from the dockerfile/Dockerfile
```
#a. login into Jetstream instance (make sure you actually have the docker installed)
ssh username@ip_address

#b. configure container in the instance
sudo -s
edz  

#b. If you already have the github repository and the datasets, ignore this step
git clone https://github.com/Yingru/2013-khmer-counting.git
cd 2013-khmer-counting/
curl -O http://public.ged.msu.edu.s3.amazonaws.com/2013-khmer-counting/2013-khmer-counting-data.tar.gz

tar xzf 2013-khmer-counting-data.tar.gz
cd pipeline/
./subset_files_1000

#c. go get the Dockerfile, which is in the dockerfile folder. The building takes a while
cd ../dockerfile
docker build -t khmer_yingru:v1 .

#d. run the docker images
cd ../pipeline/
docker run -v `pwd`:/tmp khmer_yingru:v1 make KHMER=/usr/local/src/khmer

# If you like to only run a few command
docker run -v `pwd`:/tmp khmer_yingru:v1 make khmer

# If you like to play around with docker container interactively
docker run  -it -v `pwd`:/tmp khmer_yingru:v1 
```

### 3.2 Get the docker container from dockerhub
A more convenient way is to pull the docker container from the dockerhub, in that way you don't need to wait for building it.
```
#a. b.  steps are similar to previous one
#c. pull the docker image
docker pull yingruxu/khmer_yingru:latest

#d. run the docker images
cd ../pipeline/
docker run -v `pwd`:/tmp yingruxu/khmer_yingru:latest make KHMER=/usr/local/src/khmer
```

----------------------------------------------------------------------------

## 4. Singularity pipeline

### 4.1 An easier way (current broken! need to fix)
An easier/dirtier way to create a `singularity` images would be convert from a **Dockerfile**. Try this command:
```
#a. first install singularity
sudo apt-get install libtool
git clone https://github.com/singularityware/singularity.git
cd singularity/
git checkout 2.3.1
./autogen.sh 
./configure --prefix=/usr/local --sysconfdir=/etc
make
sudo make install


#b. check your docker image list
sudo docker images

#c. create singularity image with 4024MB space and exts file system 
singularity create -s 4024 khmer_yingru.simg

#d. build the singularity imag from dockerhub
singularity import khmer_yingru.simg docker://yingruxu/khmer_yingru:latest

#e. run the singularity image
```

----------------------------------------------------------------------------

## [5. ipython notebook]() [![Binder](https://mybinder.org/badge.svg)](https://mybinder.org/v2/gh/Yingru/2013-khmer-counting.git/master)

- Click the label, and launch to a Jupyter notebook environment. 
- Go to folder `notebook`
- You will find the `ipython-notebook`, play around with it !