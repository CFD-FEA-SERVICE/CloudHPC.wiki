# Pricing

The cloudHPC pricing is intended to be as simple as possible to users. The basic unit of the pricing is the vCPU Hours and it represents 1vCPU used for 1 hour. The base cost of a vCPU Hour is reported in the dedicated page of [our portal](https://cloudhpc.cloud/#pricing). The platform use does not consider any other cost beyond these: if one specific month you do not execute analysis then you are not going to be charged anything.

The whole system is post-paid: every month you can run your analysis. At the end of the month you are going to receive an email which summarizes the total vCPU Hours used and, after 3 to 7 days, the transaction is made on the selected [payment method](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/Set-up-your-billing-account).

# Monitor monthly use

The DASHBOARD menu allows you to monitor the monthly vCPU hour usage completed. The hours of simulations consumed are collected for different types of RAM used multiplied for the number of vCPU used.  The data are collected for months and years.

<p align="center">
   <img width="800" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_21_DASHBORAD.png">
</p>
 
The first three columns show the usage for the three different types of RAM, in order to estimate the bill.

Consequently, in the DASHBOARD menu are collected the vCPU hours used for all the simulations, classified by their RAM definition. Hence, if a simulation of 5 hours is pursued with 4 vCPU of 4 Gb RAM each, the number of hours is collected in the second column “_standard_” and is equal to 4 x 5 = 20 vCPU hours.

# Email notification of consumption

CloudHPC sends automatic consumption notification everytime an assigned threshold (or its multiple) gets hit. The default threshold for all accounts is 250€ which leads to a notification at 250€, 500€, 750€, etc.

<p align="center">
   <img width="400" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/NotificationConsumption.jpg">
</p>

It's important to keep in mind that these notifications are just quick calculation and may be subjected to underestimation (or overestimation) of the real consumption of your account. They do not consider, for example, thee progressive discount which is applied by default at the end of each month.