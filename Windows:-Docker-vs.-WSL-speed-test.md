If you need to use ANTsR in Windows you may ask which solution is faster when analyzing data: Docker or Windows Linux Subsystem? The following is a real-scenario test of the two solutions.

## Rationale:
Rather than testing single matrix computations, the test will try to make use of a real scenario of LESYMAP use, exploiting the default example reproducible on any computer with `example(lesymap)`.


## Test:
The comptuer was restarted before the test. The antivirus stopped. Docker and WSL were each tested in isolation, the competing solution was not active when testing each of them. The computer was not used for anything else during the tests.      
The docker solution was tested through the available RStudio GUI. The WSL was tested in command line (no GUI) and no graphic computations were performed.
The code run on each solution:
```
lesydata = file.path(find.package('LESYMAP'),'extdata')
filenames = Sys.glob(file.path(lesydata, 'lesions', 'Subject*.nii.gz'))
behavior = Sys.glob(file.path(lesydata, 'behavior', 'behavior.txt'))

runtime = rep(NA,10)
for (i in 1:10) runtime[i] = system.time(lesymap(filenames, behavior, method = 'BMfast'))['elapsed']
```
After the test is finished, the `runtime` data is exported with `dput(runtime)`.

## Results:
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
> print(paste0('WSL is ', round(slower,0), '% slower than the docker solution.'))
[1] "WSL is 53% slower than the docker solution."
```

## Conclusion
On the same machine, the docker solution is 53% faster than the WSL solution when running the LESYMAP example. What exactly is making WSL slower was not investigated; it could be the filesystem, the access to the CPU, the access to memory, etc. The WSL solution does not offer the RStudio GUI offered by the docker solution, which is another disadvantage. Microsoft is working on an improved WSL version, called WSL 2, which might be available by Spring 2020 (currently available in the fast lane of Windows Insiders as alpha version). However, maintaining and installing ANTsR will still need work, and the RStudio solution may not be available. The docker solution is faster, has a GUI, and has a fully reproducible environment. Use docker!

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
Fresh install of Ubuntu 18.04 from Microsoft Sotre, and updated in full with `apt-get update && apt-get upgrade`.     
Using R3.6.1 with latest ANTsR/LESYMAP as of Nov 7, 2019 (installed via devtools)

