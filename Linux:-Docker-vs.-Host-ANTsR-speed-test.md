Is ANTsR slower when running in docker compared to the host system itself? Results show there is no performance difference between docker and the system host.
    
## Test:
The test was conducted on a dual-CPU workstation with CentOS 7.    
10 identical analyses were run using the default `example(lesymap)` code:
```
lesydata = file.path(find.package('LESYMAP'),'extdata')
filenames = Sys.glob(file.path(lesydata, 'lesions', 'Subject*.nii.gz'))
behavior = Sys.glob(file.path(lesydata, 'behavior', 'behavior.txt'))

runtime = rep(NA,10)
for (i in 1:10) runtime[i] = system.time(lesymap(filenames, behavior, method = 'BMfast'))['elapsed']
```
After the test finished, the `runtime` values were exported with `dput(runtime)`.

## Results:
Values show seconds.
```
# host system itslef (CentOS 7)
runtimeHOST = c(59.5020000000004, 63.585, 62.1729999999998, 57.6509999999998, 61.9340000000002, 58.413, 59.5209999999997, 64.0099999999998, 58.297, 58.3209999999999)

# docker container
runtimeDOCKER = c(55.996, 62.935, 56.132, 63.205, 55.942, 57.584, 55.4350000000001, 61.788, 55.835, 54.139)

> data = data.frame(docker=runtimeDOCKER, host=runtimeHOST)
> summary(data)
     docker           host      
 Min.   :54.14   Min.   :57.65  
 1st Qu.:55.86   1st Qu.:58.34  
 Median :56.06   Median :59.51  
 Mean   :57.90   Mean   :60.34  
 3rd Qu.:60.74   3rd Qu.:62.11  
 Max.   :63.20   Max.   :64.01  
 
 
 > slower = mean(data$docker - data$host)/mean(data$host) * 100
> print(paste0('Docker is ', round(slower,0), '% slower than the host system.'))
[1] "Docker is -4% slower than the host system solution."

# run non-parametric wilcoxon test. Result is significant but t-test does not support it below.
> wilcox.test(data$docker, data$host)

	Wilcoxon rank sum test

data:  data$docker and data$host
W = 22, p-value = 0.03546
alternative hypothesis: true location shift is not equal to 0

# running t-test to see if the two solutions have different performances.
> t.test(data$docker, data$host)

	Welch Two Sample t-test

data:  data$docker and data$host
t = -1.865, df = 16.079, p-value = 0.08053
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -5.2157586  0.3325586
sample estimates:
mean of x mean of y 
  57.8991   60.3407
  

```

## Conclusion
Docker is as fast as a linux host system when running ANTsR. Docker even shows a slight performance advantage, but this difference is marginal. In sum, a more extensive use of docker images when using for ANTsR can be applied without worries of performance hit.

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
Docker version 19.03.4-rc1, build 4ba2b1c606
R v3.6.1
```
package   * version    date       lib source                           
 ANTsR       0.5.4.1    2019-11-07 [1] Github (ANTsX/ANTsR@68123f3)     
 ANTsRCore   0.7.3      2019-11-08 [1] Github (ANTsX/ANTsRCore@43d6341) 
 ITKR        0.5.2      2019-11-07 [1] Github (stnava/ITKR@fe97efa)     
 LESYMAP     0.0.0.9221 2019-11-08 [1] Github (dorianps/LESYMAP@ac22136)
```

#### Host system
```
CentOS Linux release 7.7.1908 (Core)
NAME="CentOS Linux"
VERSION="7 (Core)"
```
R v3.5.0
```
package   * version    date       lib source                           
 ANTsR       0.5.4.1    2019-11-07 [1] Github (ANTsX/ANTsR@68123f3)     
 ANTsRCore   0.7.3      2019-11-08 [1] Github (ANTsX/ANTsRCore@43d6341) 
 ITKR        0.5.2      2019-11-07 [1] Github (stnava/ITKR@fe97efa)     
 LESYMAP     0.0.0.9221 2019-11-08 [1] Github (dorianps/LESYMAP@ac22136)
```
