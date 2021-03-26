## Analysis output

The ProdGSI repository contains a monitoring package called RadMon. This package reads the information on the radiances contained in the radstat files, such as quality control flags and departure statistics, and produces a webpage with many plots such as time series of data counts for a particular instrument.  You can also directly compare two different experiments with this tool. If there are quantities that you are interested in but the RadMon package is not plotting them for you, you can use the existing RadMon code as a guide for how to read them and plot them yourself.  The radstat files contain a wealth of information.

The RadMon package can be found under the "util/Radiance_Monitor" folder within the ProdGSI. If checked out under global-workflow you will find it under "sorc/gsi.fd/util/Radiance_Monitor".

If you have questions or issues getting the package to work for you please contact the developer of RadMon: Ed Safford (edward.safford@noaa.gov).

## Forecast output

To plot NetCDF output from the forecast model users can use "ferret" (available on select HPCs). Learn more in the following ferret tutorial presentation:

https://docs.google.com/presentation/d/1bMi8gT59R8YML3SdmnXd1Emwk-aZ256e/edit#slide=id.p1