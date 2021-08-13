# Part 1. How it is now
![Old database structure](https://user-images.githubusercontent.com/72625589/128677739-8189949e-018a-4ce9-837c-c1a9831a3739.png)

When you create **lesson**, **visit** is created for every student in the **student_group**. **Visit** holds mark for **homework_from_student** with the help of column student_mark.
### 
Each homework is related to the lesson. This way, when you evaluate homework_from_student, mark is saved in the visit. But, if there are more than one homework for one lesson, mark for one homework will overwrite mark for another homework.

### So, summing up:
-	each Lesson can have only one homework
-	logically, homework grading has nothing to do with visits

# Part 2. Homework mark and comment from mentor
![Adding comment and mark](https://user-images.githubusercontent.com/72625589/129356745-d96daea7-38c2-4c90-bcb1-077fc8e10ee1.png)
## What will change?

Mark for the homework and comment from mentor will be in homework_from_student table.

Logic connected with visit will be describe in Part 4.

## Pros:
-	due to moving evaluation into a separate table, we can use it for other logic (for instance: visit)
 
## What to do?
### STEP 1:  Change database
-	Create table **mark**.
-	Add columns id (BIGINT, PK, NN, AI), mark (TINYINT), comment (VARCHAR(1024)), evaluation_date (DATETIME, NN) and type (TINYINT, NN) into the table **mark**.  
-	Add columns mark_id (BIGINT) – FK, publishing_date (DATETIME, NN),                        is_sent (INT(1), NN) into the table **homework_from_student**.   
-	Create a link 1:1 between **mark** and **homework_from_student**.
-	Add column publishing_date to **homework** table 

### STEP 2:  Change endpoints

***
####	PUT /api/homeworks/updatemark (Update student mark for homework):
-  	    Move to HomeworkStudentController
-	    Add implementation taking into changes in the database
- 	    Add field comment to UpdateMarkRequestDto

***
####	POST /api/homeworkstudent (Adds homework from student)
-	    It will be implemented in PART 3.

***
####	GET /api/homeworkstudent (Gets student homework by student id)
-	    It will be implemented in PART 3.

***
####	GET /api/homeworkstudent/{homeworkId} (Gets student homework for Mentor by homework id)
-	    It will be implemented in PART 3.

***
####	PUT /api/homeworkstudent/{id} (Update student homework)
-	    It will be implemented in PART 3.

***
####    Endpoints in controller homework.

***
####    Endpoints in controller dashboard.

# Part 3. History of homework sending
![Adding versions](https://user-images.githubusercontent.com/72625589/129356998-37f3227c-29b9-4a5f-af6c-6adca70495dd.png)

## What will change?

Imagine situation: “Student sent his homework. Mentor reviewed it and wrote a comment about what to change. Student fixed his homework and decided to send new version of his homework”. When student send new version of his homework, old version doesn’t disappear and will be added to history.

Now about column is_sent in table homework_from_student. Imagine situation: “Student wrote some text and added some attachments to his homework, but he didn’t complete it. So, he will push the button ‘Save’. And when he is ready, he will send his homework for reviewing”. So, when student pushes ‘Save’, the record in DB is created and field is_send gets value ‘0’. Then, student adds, for instance, one more attachment and pushes ‘Save’. In this case, old version will be overwritten by new one. But old version will not be sent to history, because field is_sent has value ‘0’. When some time later student completes his homework and push the button ‘Save&Send’, column is_send gets value ‘1’ and old version will be sent to history.

## Pros: 
-	We don’t litter table homework_from_student with rarely used information (it’s rare case when we need history of homework_student. So, table homework_from_student will hold only latest) 
-	This solution affects only one endpoint
-	This solution doesn’t affect the speed of queries (for example: if at least every student has one retake, table homework_from_student becomes twice as large)


## What to do?

### STEP 1:  Change database
-	Create table **homework_from_student_history**.
-	Add columns id (BIGINT, PK, NN, AI), homework_text (VARCHAR(1024)), homework_from_student_id (BIGINT, NN) – FK, mark_id (BIGINT, NN) – FK, publishing_date (DATETIME, NN).
-	Create make many-to-many connection with table **attachment**.

### STEP 2:  Change endpoints
***
####	POST /api/homeworkstudent (Adds homework from student)
-	    Add field is_send to HomeworkStudentRequestDto
-	    Check if homework already exists. If it is and field is_sent has value ‘0’, overwrite it. But if has value ‘1’, send old version to history.
-	    Add implementation taking into changes in the database

***
####	PUT /api/homeworkstudent/{id} (Update student homework)
-	    This request has no sense now and should be deleted.

***
####	?? GET /api/homeworkstudent (Gets student homework by student id)
-	    Add implementation taking into changes in the database
-	    Add fields comment and mark to HomeworkStudentDto

***
####	?? GET /api/homeworkstudent/{homeworkId} (Gets student homework for Mentor by homework id)
-	    Add fields comment and mark to HomeworkStudentDto

# Part 4. History of homework sending
![Adding versions](https://user-images.githubusercontent.com/72625589/129358697-f488981f-afe7-4095-8add-5b3770c25e19.png)

## What will change?

Evaluation will be moved into **mark** table.

## What to do?

### STEP 1:  Change database
-      Cut columns student_mark and comment from visit table.
-      Add column mark_id into the table mark.

### STEP 2:  Change endpoints
-      Update connected endpoints

