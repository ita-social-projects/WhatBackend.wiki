# How is it works?
BaseFileExport class contains all common methods to create and fill new .xlsx file. It is inherited by classes for specified exports. Those classes override GetName() method and have public FillFile(T request) method. Request is different depending on data which have to be accessed.
# Current Endpoints
## /api/exports/studentsClassbook
1. Mention "courseId" or "studentGroupId" to filter all course groups or exact student group.
2. In body you can mention: "startDate", "finishtDate" is optional param to filter learning period of cource groups.
3. "includeAnalytics": ["StudentPresence", "StudentMarks"] params to choose what to return.
Returns .xlsx file with sheets for every gruop and every analytics (separate sheets for marks and visits of every group).
Blank cells mean that there is no record in DB.
![](C:\Users\Vadik\Desktop\classbook.jpg)