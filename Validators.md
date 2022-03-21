## AccountDTO
&#32; | Not Empty | Max Length | Min Length | Extra rule | Example
----- | :-----: | :----: | :-------: | :---: | :---:
`Email` | &#10003; | 50 | | The string contains an “@” sign which is not at the beginning or the end of the string | poll.baker@example.com
`Password` | &#10003; | 30 | 8 | At least one uppercase letter, one lowercase letter one number and special character (!@#$%^&*()_+-=) | zhbzsbS_7
`FirstName` | &#10003; | 30 | | | Poll
`LastName` | &#10003; | 30 | | | Baker
`URL` | &#10003; | 200 | | |

## AttachmentRequestDTO
&#32; | Greater Than | Extra rule 
----- | :-----: | :----: 
`MentorId` | 0 |
`CourseId` | 0 |
`GroupId` | 0 |
`StudentAccountID` | 0 |
`FinishDate` | Not null | FinishDate > StartDate or FinishDate = StartDate 

## CourseDTO
&#32; | Not Empty | Max Length
----- | :-----: | :----: 
`Name` | &#10003; | 100