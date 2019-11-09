Which solution is faster when analyzing data in Windows: Docker or Windows Linux Subsystem? Here is a test using LESYMAP and ANTsR. This is the same analysis performed with `example(lesymap)`.
    
## Test:
The test was conducted on a laptop, the computer was restarted before the test. The antivirus was stopped. Docker and WSL were each tested in isolation, the competing solution was not active when testing each of them. The computer was not used for anything else during the tests.      
The docker solution was tested through the available RStudio GUI.     
The WSL solution was tested in command line (no GUI) and no graphic computations were performed.    
A for loop was used to run 10 identical analyses as follows:
```
lesydata = file.path(find.package('LESYMAP'),'extdata')
filenames = Sys.glob(file.path(lesydata, 'lesions', 'Subject*.nii.gz'))
behavior = Sys.glob(file.path(lesydata, 'behavior', 'behavior.txt'))

runtime = rep(NA,10)
for (i in 1:10) runtime[i] = system.time(lesymap(filenames, behavior, method = 'BMfast'))['elapsed']
```
After the test finished, the `runtime` values were exported with `dput(runtime)`.

## Results:
Values indicate seconds.
```
# docker container
runtimeDOCKER = c(61.875, 53.622, 56.961, 55.859, 54.273, 54.482, 52.918, 55.779, 52.006, 54.552)

# WSL
runtimeWSL = c(87.46, 81.784, 84.053, 84.092, 84.048, 84.421, 84.0429999999999, 83.89, 84.074, 84.5139999999999)


> data = data.frame(docker=runtimeDOCKER, wsl=runtimeWSL)
> summary(data)
     docker           wsl       
 Min.   :52.01   Min.   :81.78  
 1st Qu.:53.78   1st Qu.:84.04  
 Median :54.52   Median :84.06  
 Mean   :55.23   Mean   :84.24  
 3rd Qu.:55.84   3rd Qu.:84.34  
 Max.   :61.88   Max.   :87.46 
 
 
 > slower = mean(data$wsl - data$docker)/mean(data$docker) * 100
> print(paste0('WSL needs ', round(slower,0), '% more time than the docker solution.'))
[1] "WSL needs 53% more time than the docker solution."
```

## Conclusion
Ubuntu on WSL needs 53% more time than a docker container to run the same LESYMAP example. What exactly takes more time was not investigated; could be the filesystem, the access to the CPU, the access to memory, etc. The WSL solution did not use RStudio either, therefore there was no graphic processing to hinder processing. Microsoft is working on an improved WSL version, called WSL 2, but for now WSL is not fast enough to compare with docker containers. In WSL, the user must install and update ANTsR, and it might be [a struggle to make RStudio work properly](https://github.com/rstudio/rstudio/issues/3615#issuecomment-427914311), while the docker container has all these tools ready to go in a faster solution (both from an installation and from a processing perspective).

---

## Technical details
#### Computer
```
OS Name	Microsoft Windows 10 Pro
Version	10.0.18362 Build 18362
Other OS Description 	Not Available
OS Manufacturer	Microsoft Corporation
System Name	LESIONTABLET5
System Manufacturer	Microsoft Corporation
System Model	Surface Pro
System Type	x64-based PC
System SKU	Surface_Pro_1796
Processor	Intel(R) Core(TM) i7-7660U CPU @ 2.50GHz, 2496 Mhz, 2 Core(s), 4 Logical Processor(s)
BIOS Version/Date	Microsoft Corporation 234.2706.768, 4/18/2019
```

#### Docker solution:
Docker software v.2.1.0.4 (39773), Engine 19.03.4      
Docker software settings: 2 CPUs assigned, 3584Mb of memory      
Docker image: dorianps/lesymap:20191107 DIGEST:sha256:ecda5b2bd101faec53465f1b4cb7e0d1f895ab69f096cf655170013774c95b49       
Using R3.6.1 with latest ANTsR/LESYMAP as of Nov 7, 2019 (installed via devtools)

#### WSL solution
Fresh install of Ubuntu 18.04 from Microsoft Store, and updated in full with `apt-get update && apt-get upgrade`.     
Using R3.6.1 with latest ANTsR/LESYMAP as of Nov 7, 2019 (installed via devtools)

