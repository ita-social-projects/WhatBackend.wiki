# Report 1

**Simple report to have basic numbers about code coverage**
1. Use PowerShell to install Coverlet Console

   `dotnet tool install -g coverlet.console`
2. Build the project 

   `dotnet build`
3. Create a report
   ```
   coverlet  route to the main project dll --target "dotnet" --targetargs "test --no-bulid"
   ```
   e.g.
   ```
   coverlet WhatBackend\CharlieBackend.Api\bin\Debug\netcoreapp3.1\CharlieBackend.Api.dll --target "dotnet" --targetargs "test --no-bulid"
   ```
You will see this kind of output in your Developer PowerShell window

![test](https://github.com/maksymiu4e/pictures/blob/main/Screenshot%202021-10-08%20152827.png)

# Report 2

**More detailed report with a full overview about code coverage**

For some cases basic numbers may be enough for you but if you want to have more detailed information to find out whіch methods are covered you need to perform a few additional steps.

4. Add NuGet package to your Test project

   `coverlet.collector`
5. Create report xml file

   `dotnet test --collect:"XPlat Code Coverage"`
6. Install tool reportgenerator

   `dotnet tool install -g dotnet-reportgenerator-globaltool`
7. Convert your report from xml to html
   ```
   reportgenerator -reports:"route to xml report (generated at step 5)" -targetdir:"coverageresults" -reporttypes:Html
   ```
   e.g.
   ```
   reportgenerator -reports:"C:\Users\maksy\source\repos\WhatBackend\CharlieBackend.Api.UnitTes\TestResults\f904c22b-d1a5-4473-8c08-3bf1f0b2b440\coverage.cobertura.xml" -targetdir:"coverageresults" -reporttypes:Html
   ```
8. Go To coverageresults folder and open Index.html.
If everything is done correctly you will have such kind of report

![test](https://github.com/maksymiu4e/pictures/blob/main/report%202.png)
# How to exclude things from report

If you want to have more accurate numbers you will probably need to exclude parts of the code that don't need to be covered by tests.
There are two ways of doing that:
1. Add attribute
   `[ExcludeFromCodeCoverage]`
2. Add a statement to the script at step 3
   `--exclude "[*]CharlieBackend.Panel*"`
(in this case whole CharlieBackend.Panel namespace will be excluded)
# WHAT project Code Coverage Report

**Report is valid for 09.10.2021**

[WHAT Report](https://docs.google.com/presentation/d/150SDmWptQV4CZmPMeBUvhCCJu2DLYnga/edit?usp=sharing&ouid=107663181232848035988&rtpof=true&sd=true)