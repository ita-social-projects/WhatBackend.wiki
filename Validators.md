## AccountDTO
&#32; | Not Empty | Max Length | Min Length | Extra rule | Example
----- | :-----: | :----: | :-------: | :---: | :---:
`Email` | &#10003; | 50 | | The string contains an “@” sign which is not at the beginning or the end of the string |✔️poll.baker@example.com ❌poll.baker.example ❌@poll.baker.example ❌poll.baker.example@
`Password` | &#10003; | 30 | 8 | At least one uppercase letter, one lowercase letter one number and special character (!@#$%^&*()_+-=) | ✔️zhbzsbS_7 ✔️Ms_9FYIQ ❌пyопА23_2 ❌hdugns23 ❌YHANK!4 ❌Rsf_1
`FirstName` | &#10003; | 30 | | | ✔️Poll ✔️Вася 
`LastName` | &#10003; | 30 | | | ✔️Baker ✔️Петров
`URL` | &#10003; | 200 | | |

---
## AttachmentDTO
&#32; | Greater Than | Extra rule | Example
----- | :-----: | :----: | :----: 
`MentorId` | 0 | | 2
`CourseId` | 0 | | 2
`GroupId` | 0 | | 2
`StudentAccountID` | 0 | | 2
`FinishDate` | Not null | FinishDate > StartDate or FinishDate = StartDate | 2022-03-22T16:54:02.854Z

---
## CourseDTO
&#32; | Not Empty | Max Length | Example
----- | :-----: | :----: | :----: 
`Name` | &#10003; | 100 | Programming for IoT

---
## DashboardDto
&#32; | Not Empty | Greater Than | Extra rule | Example
----- | :-----: | :----: | :----: | :----:
`StartDate` | &#10003; | | | 2022-03-21T16:54:02.854Z
`FinishDate` | &#10003; | | FinishDate > StartDate or FinishDate = StartDate | 2022-03-22T16:54:02.854Z
`IncludeAnalytics` | Not null | | | 1
`CourseId` | | 0 | | 2
`StudentGroupId` | | 0 | | 2

---
## HomeworkDto
&#32; | Not Empty | Greater Than | Max Length | Extra rule | Example
----- | :-----: | :----: | :----: | :----: | :----:
`GroupId` | | 0 | | | 2
`CourseId` | | 0 | | | 2
`ThemeId` | | 0 | | | 2 
`FinishDate` | Not null | | | FinishDate > StartDate or FinishDate = StartDate | 2022-03-22T16:54:02.854Z
`TaskText` | &#10003; | | 65535 | | Explore a new topic
`LessonId` | &#10003; | 0 | | | 2
`AttachmentIds` | Not null | 0 | | | 2

---
## HomeworkStudentDto
&#32; | Not Empty | Greater Than | Max Length | Extra rule | Example
----- | :-----: | :----: | :----: | :----: | :----:
`HomeworkId` | &#10003; | 0 | | | 2
`HomeworkText` | &#10003; | | 65535 | | Explore a new topic
`IsSent` | | | | Must be true or false | true
`AttachmentIds` | &#10003; | 0 | | | 2
`StudentHomeworkId` | | 0 | | | 2
`StudentMark` | | >=0 | | <=100 | 90

---
## LessonDto
&#32; | Not Empty | Greater Than | Max Length |  Example
----- | :-----: | :----: | :----: | :----: 
`MentorId` | &#10003; | 0 | | 2
`LessonId` | &#10003; | 0 | | 2
`ThemeName` |  &#10003; | | 100 | C# Programming
`StudentGroupId` | &#10003; | 0 | | 2
`LessonVisits` | Not null | | | |
`LessonDate` | &#10003; | | | 2022-03-23T12:32:12.274Z

---
## MentorDto
&#32; | Not Empty | Greater Than | Max Length | Extra rule | Example
----- | :-----: | :----: | :----: | :----: | :----:
`Email` | | | 50 | The string contains an “@” sign which is not at the beginning or the end of the string |✔️poll.baker@example.com ❌poll.baker.example ❌@poll.baker.example ❌poll.baker.example@
`FirstName` | | | 30 | | ✔️Poll ✔️Вася 
`LastName` | | | 30 | | ✔️Baker ✔️Петров
`CourseIds` | &#10003; | 0 | | | 2
`StudentGroupIds` | &#10003; | 0 | | | 2

---
## ScheduledEventDTO
&#32; | Greater Than | Extra rule | Example
----- | :-----: | :----: | :----: 
`StudentGroupId` | 0 | | 2
`ThemeId` | 0 | | 2
`MentorId` | 0 | | 2
`EventEnd` | Not null | EventEnd > EventStart or EventEnd = EventStart | 2022-03-23T12:32:12.274Z

---
## ScheduledDTO
&#32; | Not Empty | Greater Than | Extra rule | Example
----- | :-----: | :----: | :----: | :----:
`GroupID` | &#10003; | 0 | | 2
`ThemeID` | | 0 | | 2
`MentorID` | | 0 | | 2
`StartDate` | &#10003; | | | 2022-03-22T12:32:12.274Z
`FinishDate` | Not null | | FinishDate > StartDate or FinishDate = StartDate | 2022-03-23T12:32:12.274Z
`Type` | Not null | | | 2
`Interval` | &#10003; | 0 | | 2
`DaysOfWeek` | Not null | | | 5
`Dates` | | >=1 | <=31 | 28
`CourseID` | | 0 | | 2
StudentAccountID | | 0 | | 2
`EventEnd` | Not null | | EventEnd > EventStart or EventEnd = EventStart | 2022-03-23T12:32:12.274Z
`LessonStart` | &#10003; | | | 2022-03-22T12:32:12.274Z
`LessonEnd` | Not null | | LessonEnd >LessonStart or LessonEnd = LessonStart | 2022-03-23T12:32:12.274Z
`RepeatRate` | &#10003; | | | 2
`DayNumber` | | >=1 | <=31 | 28

---
## SecretaryDto
&#32; | Max Length | Extra rule | Example
----- | :-----: | :----: | :----: 
`Email` | 50 | The string contains an “@” sign which is not at the beginning or the end of the string | ✔️poll.baker@example.com ❌poll.baker.example ❌@poll.baker.example ❌poll.baker.example@
`FirstName` | 30 | | ✔️Poll ✔️Вася
`LastName` | 30 | | ✔️Baker ✔️Петров

---
## StudentDto
&#32; | Max Length | Extra rule | Greater Than | Not Empty | Example
----- | :-----: | :----: | :----: | :----: | :----: 
`Email` | 50 | The string contains an “@” sign which is not at the beginning or the end of the string | | | ✔️poll.baker@example.com ❌poll.baker.example ❌@poll.baker.example ❌poll.baker.example@
`FirstName` | 30 | | | | ✔️Poll ✔️Вася
`LastName` | 30 | | | | ✔️Baker ✔️Петров
`StudentGroupIds` | | | 0 | &#10003; | 2

---
## StudentGroupDto
&#32; | Not Empty | Greater Than | Max Length | Extra rule | Example
----- | :-----: | :----: | :----: | :----: | :----:
`Name` | &#10003; | | 100 | | SX-13
`CourseId` | &#10003; | 0 | | | 2
`StartDate` | &#10003; | | | | 2022-03-22T12:32:12.274Z
`FinishDate` | Not null | | | FinishDate > StartDate or FinishDate = StartDate | 2022-03-23T12:32:12.274Z
`StudentIds` | &#10003; | 0 | | | 2
`MentorIds` | &#10003; | 0 | | | 2
`Id` | &#10003; | 0 | | | 2

---
## ThemeDto
&#32; | Not Empty | Max Length | Example
----- | :-----: | :----: | :----: 
`Name` | &#10003; | 100 | Drying of flowers

---
## VisitDto
&#32; | Not Empty | Greater Than | Max Length | Extra rule | Example
----- | :-----: | :----: | :----: | :----: | :----:
`StudentId` | &#10003; | 0 | | | 2
`StudentMark` | | <=0 | | >=100 | 90
`Presence` | Not null | | | | 
`Comment` | | | 1024 | | Explore a new topic