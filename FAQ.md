# Welcome to the External-Tools-Model-Documentation FAQ page. 

Below I describe questions that were asked frequently and point you towards the possible things to fix it. If there is something new that is not listed below, kindly let me know. I'm happy to have a closer look at it and see how we can get it working! 

## The Document model button does not appear in Power BI Desktop
There are a few things that can cause this issue. There are a few things you can check up front: 
1. Do you run the latest version of Power BI Desktop? If not, please update first. 
2. Do you have other External Tools, such as DAX Studio, Tabular Editor or ALM Toolkit successfully running? 
3. Did you put the _Data-Marc_ModelDocumentor.pbitool.json_ file in the correct location? Please check [the blogpost](https://data-marc.com/2020/07/28/external-tools-document-your-power-bi-model/) to find the correct location. 

If still nothing happens, or you don't have the External Tools folder on your PC, I advise you to install any of the above mentioned external tools that will generate this location for you during installation. 

## I clicked the button, saw the PowerShell window flickering on the screen, but nothing happened 
Most likely, this is caused by the execution policies for PowerShell configured on the computer. As far as I know, this is not something I can change in my script, but has everything to do with the setup of your PC or how your company configured it. This results in the fact that PowerShell.exe application did start, but it did not execute the script, because this was prevented by the policy. The solution to fix this, is changing the execution policy (which is a register thing on your computer. Please know, that this is all at your own risk! I cannot take any responsibility for this. 

The following steps might help you
1. Open PowerShell.exe manually
2. Execute _Get-ExecutionPolicy -List_
3. As a result, you see the current configuration of your execution policies. Most probably everything is set to undefined at this moment.
4. The easiest way to fix this, is by changing the execution policy for the current user. The ensures that this does not happen again. We need to do this by setting it to Unrestricted by executing this task: _Set-ExecutionPolicy Unrestricted -Scope CurrentUser_ (all on your own responsibility and risk!) 
5. Confirm that you want to change this. 
6. Close PowerShell and Power BI Desktop
7. Try again if it works now. 
More information about Execution Policies can be found [in this article ](https://winaero.com/blog/change-powershell-execution-policy-windows-10/)

## After opening the Power BI Template file, it fails loading with an error stating that you need to rebuild the data combination. 
The complete error might look something like below: 
`Tables - Query 'Tables' (step 'Renamed Columns1') references other queries or steps, so it may not directly access a data source. Please rebuild this data combination.
and
Loading blocked by failures with other queries.`

This error is caused by the Power BI Privacy Levels settings and has nothing to do with the authentication. In order to fix this, we have to change some settings in Power BI Desktop. Please follow these steps:

1. Open Power BI Desktop
2. Go to File
3. Options & Settings
4. Options
5. In the Global Settings go to Privacy
6. Change the Privacy Levels to "Always Ignore Privacy Level Settings"
7. Close all Power BI Desktop Instances and retry :)
![Image - Privacy settings Power BI Desktop](https://user-images.githubusercontent.com/38921736/88853551-2ddc7400-d1f0-11ea-86f9-375ba3af1eff.png)

## While loading the Power BI Template, Power BI asks permission to Run/Execute every query separately. 
This is caused by the Native Query permissions in Power BI Desktop. All queries in this data model are native queries reading the Dynamic Management Views (DMV) of the Tabular Model. There are two things you can do; 
1. Continue getting these warnings, but click run every time. 
2. Change settings in Power BI desktop to avoid this in the future. Follow the below steps to do so. 
2.1 Open Power BI Desktop
2.2 Go to File
2.3 Options & Settings
2.4 Options
2.5 In the Global Settings go to Security
2.6 Uncheck the top setting, stating "Require user approval for new native database queries"
![Approval Native Queries in Power BI Desktop](https://user-images.githubusercontent.com/38921736/88853748-7ac04a80-d1f0-11ea-88b8-3940b55376ff.png)


