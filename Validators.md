## AccountDTO
&#32; | Not Empty | Max Length | Min Length | Extra rule 
----- | :-----: | :----: | :-------: | :---: 
`Email` | &#10003; | 50 | | The string contains an “@” sign which is not at the beginning or the end of the string
`Password` | &#10003; | 30 | 8 | At least one uppercase letter, one lowercase letter one number and special character (!@#$%^&*()_+-=) 
`FirstName` | &#10003; | 30 | |
`LastName` | &#10003; | 30 | |
`URL` | &#10003; | 200 | |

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