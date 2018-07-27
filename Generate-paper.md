### Once you have successfully run the pipeline, you can create the paper!
If you have not run the pipeline yet, see:
- https://github.com/NotTheKmers/2013-khmer-counting/wiki/Use-Docker-to-run-Pipeline
or
- https://github.com/NotTheKmers/2013-khmer-counting/wiki/Use-Singularity-to-run-Pipeline

### 1. Copy data
```
make copydata
```

### 2. Run the ipython notebook server
```
cd ../notebook
ipython notebook --no-browser --ip=* --port=80 &
```

### 3. checking hostname and login in your browser: http://hostname
```
echo $hostname
```

### 4. on the top cell, click run all
```
cd ../
make 
```