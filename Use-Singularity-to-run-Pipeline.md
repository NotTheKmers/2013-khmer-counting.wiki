### 1. Pull the repository
```
git clone https://github.com/NotTheKmers/2013-khmer-counting.git
```

### 2. Go in the repository
```
cd 2013-khmer-counting
```

### 3. Download and untar the data
```
curl -O http://public.ged.msu.edu.s3.amazonaws.com/2013-khmer-counting/2013-khmer-counting-data.tar.gz
tar xzf 2013-khmer-counting-data.tar.gz
```

### 4. Go in to the pipeline directory
```
cd pipeline/
```

#### 4.a. If you want, subset the data to run faster (highly recommended for first time run and testing!)
```
./subset_files_1000
```

### 5. Pull the Singularity image from Dockerhub
```
singularity pull docker://yingruxu/khmer_yingru:latest
```

### 6. Run the pipeline with the Singularity container

 you need to mount it on /tmp folder as this is the docker container entrypoint
```
singularity run -B $PWD:/tmp khmer_yingru.simg    
```
