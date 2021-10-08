# Report 1

**Simple report to have basic numbers about code coverage**
1. Use PowerShell to install Coverlet Console

   `dotnet tool install -g coverlet.console`
2. Build the project 

   `dotnet build`
3. Create report
   ```
   `coverlet  route to the main project dll --target "dotnet" --targetargs "test --no-bulid"`
   ```
   e.g.
   ```
   `coverlet WhatBackend\CharlieBackend.Api\bin\Debug\netcoreapp3.1\CharlieBackend.Api.dll --target "dotnet" --targetargs "test --no-bulid"`
   ```
![test](https://drive.google.com/file/d/1wpAjboGyMp8pBXQAQGd8JsEHbf-D4CWx/view?usp=sharing)
