- [accounts](#accounts)
- [attachments](#attachments)
- [courses](#courses)
- [dashboard](#dashboard)
- [events](#events)
- [homeworks](#homeworks)
- [homeworkstudent](#homeworkstudent)
- [imports](#imports)
- [lessons](#lessons)
- [mentors](#mentors)
- [schedules](#schedules)
- [secretaries](#secretaries)
- [student_groups](#student_groups)
- [students](#students)
- [themes](#themes)
---

## accounts
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/v2/accounts/auth` | + | + | + | + | +
`PUT /api/v2/accounts/role/grant` |  |  |  | + |
`PUT /api/v2/accounts/role/revoke` |  |  |  | + |
`POST /api/v2/accounts/reg` | + | + | + | + | +
`GET /api/v2/accounts` |  |  |  | + |
`GET /api/v2/accounts/NotAssigned` |  |  | + | + |
`PUT /api/v2/accounts/password` | + | + | + | + |
`POST /api/v2/accounts/password/forgot` | + | + | + | + | +
`POST /api/v2/accounts/password/reset/{guid}` | + | + | + | + | +
 
---
## attachments
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/v2/attachments` | + | + | + | + |
`POST /api/v2/attachments/attachments` | + | + | + | + |
`GET /api/v2/attachments/{attachmentId}` | + | + | + | + |
`DELETE /api/v2/attachments/{attachmentId}` | + | + | + | + |

---
## courses
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/v2/courses` |  |  | + | + |
`GET /api/v2/courses/isActive` | + | + | + | + |
`PUT /api/v2/courses/{id}` |  |  | + | + |
`DELETE /api/v2/courses/{id}` |  |  | + | + |
`PATCH /api/v2/courses/{id}` |  |  | + | + |

---
## dashboard
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/v2/dashboard/studentsClassbook` |  | + | + | + |
`POST /api/v2/dashboard/studentsResults` |  | + | + | + |
`POST /api/v2/dashboard/studentClassbook/{studentId}` | + | + | + | + |
`POST /api/v2/dashboard/studentResults/{studentId}` | + | + | + | + |
`POST /api/v2/dashboard/studentGroupResults/{courseId}` |  | + | + | + |

---
## events
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`GET /api/v2/events/{id}` |  |   | + | + |
`PUT /api/v2/events/{id}` |  | + | + | + |
`DELETE /api/v2/events/{id}` | + | + | + | + |
`PATCH /api/v2/events/{id}` | + | + | + | + |

---
## homeworks
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/v2/homeworks` |  | + |  | + |
`GET /api/v2/homeworks/{id}` | + | + |  | + |
`PUT /api/v2/homeworks/{id}` |  | + |  | + |

---
## homeworkstudent
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/homeworkstudent` | + |  |  |  |
`GET /api/homeworkstudent` | + |  |  |  |
`GET /api/homeworkstudent/{homeworkId}` |  | + |  |  |
`PUT /api/homeworkstudent/{id}` | + |  |  |  |

---
## imports
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/imports/groups/{coursId}` |  | + | + | + |
`POST /api/imports/students/{groupId}` |  | + | + | + |
`POST /api/imports/themes` |  | + | + | + |

---
## lessons
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/lessons` |  | + |  | + |
`GET /api/lessons` |  | + | + | + |
`POST /api/lessons/assign` |  |  | + | + |
`PUT /api/lessons/{id}` |  | + |  | + |
`GET /api/lessons/{id}` | + | + | + | + |

---
## mentors
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/mentors/{accountId}` |  |  | + | + |
`POST /api/mentors/lessons` |  | + |  |  |
`GET /api/mentors/active` |  | + | + | + |
`GET /api/mentors/{id}` |  | + | + | + |
`GET /api/mentors` |  |  | + | + |
`PUT /api/mentors/{mentorId}` |  |  | + | + |
`GET /api/mentors/{id}/groups` |  | + | + | + |
`GET /api/mentors/{id}/courses` |  | + | + | + |
`DELETE /api/mentors/{id}` |  |  | + | + |
`PATCH /api/mentors/{id}` |  |  | + | + |
`GET /api/mentors/{id}/lessons` |  | + | + | + |

---
## schedules
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/schedules` |  |  | + | + |
`GET /api/schedules/{id}` |  |  | + | + |
`POST /api/schedules/events` | + | + | + | + |
`PUT /api/schedules/events/updateRange` |  |  | + | + |
`PUT /api/schedules/events/{scheduledEventID}` |  |  | + | + |
`GET /api/schedules/events/{scheduledEventID}` |  |  | + | + |
`PUT /api/schedules/eventOccurrences/{eventOccurrenceID}` |  |  | + | + |
`GET /api/schedules/event-occurrences` |  |  | + | + |
`DELETE /api/schedules/{eventOccurrenceID}` |  |  | + | + |
`DELETE /api/schedules/events/{scheduledEventID}` |  |  | + | + |

---
## secretaries
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/secretaries/{accountId}` |  |  |  | + |
`GET /api/secretaries` |  |  | + | + |
`GET /api/secretaries/active` |  |  | + | + |
`PUT /api/secretaries/{secretaryId}` |  |  |  | + |
`DELETE /api/secretaries/{secretaryId}` |  |  |  | + |
`PATCH /api/secretaries/{secretaryId}` |  |  |  | + |

---
## student_groups
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/student_groups` |  | + | + | + |
`PUT /api/student_groups/{id}` |  | + | + | + |
`GET /api/student_groups` |  | + | + | + |
`GET /api/student_groups/{id}` |  | + | + | + |
`GET /api/student_groups/{id}/homeworks` |  | + |  | + |

---
## students
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`POST /api/students/{accountId}` |  |  | + | + |
`GET /api/students/{id}` |  | + | + | + |
`GET /api/students` |  | + | + | + |
`GET /api/students/{id}/lessons` | + | + | + | + |
`GET /api/students/active` |  | + | + | + |
`GET /api/students/{id}/groups` |  | + | + | + |
`PUT /api/students/{studentId}` |  |  | + | + |
`DELETE /api/students/{id}` |  | + | + | + |
`PATCH /api/students/{id}` |  | + | + | + |
`POST /api/students/lessons` | + |  |  |  |

---
## themes
&#32; | Student | Mentor | Secretary | Admin | NotAssigned
----- | :-----: | :----: | :-------: | :---: | :--:
`GET /api/themes` |  | + | + | + |
`POST /api/themes` |  | + | + | + |
`PUT /api/themes/{themeId}` |  | + | + | + |
`DELETE /api/themes/{themeId}` |  | + | + | + |