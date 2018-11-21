
UNF ( EVALUTION FORM)
EvaluationForm( formID, section, secName, secPercent, skillCode, skillName, rating, subskill, total, icNum, name, compName, matricNo, stuName, semester, session, badge, staffID, staffName)

FormID | FormName | Section | SecName | SecPercent | SkillCode | SkillName | Rating | SubSkill | Total
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
PRAK01 | Organization | A | Individual   assesment | 20% | 01 | Knowledge | 3 | Understanding   of organization managment | 80
  |   |   |   |   | 02 | Verbal   Communication | 3 | Clear   delivery of ideas | 80
  |   |   |   |   | 03 | Social   Skills | 3 | Self-   expression | 80
  |   | B | Project   assesment | 20% | 04 | Project   presentation | 3 | Purpose   of presentation | 80
  |   |   |   |   | 05 | Problem   solving | 3 | Problem   identification analysis |  
PRAK02 | UUM’s   supervisor | A | Project   presentation | 20% | 06 | Verbal   communication | 4 | Presentation | 80
  |   |   |   |   | 07 | Pratical | 4 | Functional   specification | 80
  |   | B | Individual   assesment | 20% | 08 | Knowledge | 4 | Understanding   of organization governance | 80
  |   | C | Project | 20% | 09 | Proposal | 4 | Project   title | 80


ICNum | Name | CompName | MatricNo | StudName | Semester | Session | Batch | StaffID | StaffName
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
980207-03-6112 | Khalida | DB   Sdn.Bhd | 255751 | Noradilla | 7 | 2018/2019 | AI71 | 001 | Zhamri

1NF
EvaluationForm( formID, section, secName, secPercent, skillCode, skillName, rating, subskill, total, icNum, name, compName, matricNo, stuName, semester, session, badge, staffID, staffName),
Primary Key formID,
Primary Key skillCode,
Primary Key icNum,
Primary Key matricNo,
Primary Key staffID

FormID | FormName | Section | Section | SecName | SecName | SecPercent | SecPercent | SkillCode | SkillCode | SkillCode | SkillCode | SkillCode
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
PRAK01 | Organization | 1A | 1B | Individual   Assesment | Project   Assesment | 20% | 20% | 01 | 02 | 03 | 04 | 05


SkillName | SkillName | SkillName | SkillName | SkillName | Rating | Rating | Rating | Rating | Rating
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Knowledge | Verbal   Communication | Social Skills | Project   Presentation | Problem Solving | 3 | 3 | 3 | 3 | 3


SubSkill | SubSkill | SubSkill | SubSkill | SubSkill | Total | ICNum | Name | CompName | MatricNo
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Understanding of   organization management | Clear delivery   of ideas | Self-expression | Purpose of   presentation | Problem   identification analysis |   | 980207-03-6112 | Khalida | DB Sdn.Bhd | 255751


StudName | Semester | Session | Batch | StaffID | StaffName
-- | -- | -- | -- | -- | --
Noradilla | 7 | 2018/2019 | AI71 | 001 | Zhamri


FormID | FormName | Section | Section | Section | SecName | SecName | SecName | SecPercent | SecPercent | SecPercent
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
PRAK02 | UUM’s   supervisor | 2A | 2B | 2C | Project   presentation | Individual   assesment | Project | 20% | 20% | 20%


SkillCode | SkillCode | SkillCode | SkillCode | SkillName | SkillName | SkillName | SkillName
-- | -- | -- | -- | -- | -- | -- | --
06 | 07 | 08 | 09 | Verbal   communication | Pratical | Knowledge | Proposal


Rating | Rating | Rating | Rating | SubSkill | SubSkill | SubSkill | SubSkill
-- | -- | -- | -- | -- | -- | -- | --
4 | 4 | 4 | 4 | Presentation | Functional   specification | Understanding of   organization governance | Project title

2NF
EvaluationForm (formId, formName, section, secName, secPercent, skillCode, icNum, matricNo, staffId),
Primary Key formId,
Foreign Key skillCode references Skill(skillCode),
Foreign Key icNum references Officer(icNum),
Foreign Key matricNo references Student(matricNo),
Foreign Key staffId references Supervisor(staffId)

EvaluationForm

formID | formName | Section | secName | secPercent | skillCode | icNum | matricNo | staffID
-- | -- | -- | -- | -- | -- | -- | -- | --
PRAK01 | organization | 1A | Individual Assesment | 20% | 01 | 980207-03-6112 | 255515 | 001
  |   |   |   | 20% | 02 |   |   |  |
  |   |   |   | 20% | 03 |   |   |  |
  |   | 1B | Project   Assessment | 20% | 04 | 980207-03-6112 | 255515 | 001 |
  |   |   |   |   | 05 |   |   |  |
PRAK02 | UUM’s   Supervisor | 2A | Project   Presentation | 20% | 06 | 980207-03-6112 | 255515 | 001 |
  |   |   |   |   | 07 |   |   |  |
  |   | 2B | Individual   Assessment | 20% | 08 | 980207-03-6112 | 255515 | 001 |
  |   | 2C | Project   Assessment | 20% | 09 | 980207-03-6112 | 255515 | 001 |


Skill (skillCode, skillName, rating, subSkill, total),
Primary Key skillCode

Skill 

skillCode | skillName | rating | subSkill | total
-- | -- | -- | -- | --
01 | Knowledge | 3 | Understanding   of organization management | 80
02 | Verbal   communication | 3 | Clear   delivery of ideas | 80
03 | Social   Skills | 3 | Self-expression | 80
04 | Project   Presentation | 3 | Purpose   of presentation | 80
05 | Problem   Solving | 3 | Problem   identification | 80
06 | Verbal   Communication | 4 | Presentation | 80
07 | Practical | 4 | Functional   specification | 80
08 | Knowledge | 4 | Understands   of organization governance | 80
09 | Proposal | 4 | Project   Title | 80

Officer (icNum, name, compName),
Primary key icNum
Officer 

icNum | name | compName
-- | -- | --
980207-03-6112 | khalida | DB Sdn.Bhd

Student (matricNo, stuName, semester, session, batch),
Primary Key matricNo
Student 

matricNo | stuName | semester | session | Batch
-- | -- | -- | -- | --
255515 | noradilla | 7 | 2018/2019 | A171

Staff (staffId, staffName),
Primary Key staffId
Staff

staffID | staffName
-- | --
001 | zhamri

3NF
EvaluationForm (formId, secCode, secName, secPercent, skillCode, skillName, rating, subskill, total, icNum, name, compName, matricNo, stuName, semester, session, badge, staffId, staffName),
Primary Key formId,
Foreign Key skillCode references Skill(skillCode),
Foreign Key icNum references Skill(icNum),
Foreign Key matricNo references Skill(matricNo),
Foreign Key staffId references Skill(staffId),
Foreign Key secCode references Section(section)

EvaluationForm

formID | secCode | secName | secPercent | skillCode | skillName | rating | subskill | total | icNum
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
PRAK01 |   | Individual   Assessment | 20% | 01 | Knowledge | 3 | Understanding   of organization management | 80 | 980207-03-6112
 
1A
  |   |   |   | 02 | Verbal   communication | 3 | Clear   delivery of ideas | 80 |  
  |   |   |   | 03 | Social   skills | 3 | Self-expression   ctlquette | 80 |  
  | 1B | Project   Assessment | 20% | 04 | Project   presentation | 3 | Purpose   of presentation | 80 | 980207-03-6112
  |   |   |   | 05 | Problem   solving | 3 | Problem   identification analysis | 80 |  
PRAK02 |   | Project   Presentation | 20% | 06 | Verbal   communication | 4 | Presentation | 80 | 980207-03-6112
  | 2A |   |   | 07 | Practical | 4 | Functional   specification | 80 |  
  | 2B | Individual   Assessment | 20% | 08 | Knowledge | 4 | Understand   of organization government | 80 | 980207-03-6112
  | 2C | Project   Assessment | 20% | 09 | Proposal | 4 | Project   title | 80 | 980207-03-6112


Name | CompName | matricNo | StuName | Semester | Session | Badge | StaffID | StafName
-- | -- | -- | -- | -- | -- | -- | -- | --
Khalida | Db.sdn.bhd | 255515 | Noradilla | 7 | 2018/2019 | A171 | 001 | Zhamri

Skill (skillCode, skillName, rating, subSkill, total),
Primary Key skillCode
Skill

skillCode | skillName | rating | subSkill | total
-- | -- | -- | -- | --
01 | Knowledge | 3 | Understanding of organization management | 80
02 | Verbal communication | 3 | Clear delivery of ideas | 80
03 | Social Skills | 3 | Self-expression | 80
04 | Project Presentation | 3 | Purpose of presentation | 80
05 | Problem Solving | 3 | Problem identification | 80
06 | Verbal Communication | 4 | Presentation | 80
07 | Practical | 4 | Functional specification | 80
08 | Knowledge | 4 | Understands of organization governance | 80
09 | Proposal | 4 | Project Title | 80

Officer (icNum, name, compName),
Primary key icNum
Officer

icNum | name | compName
-- | -- | --
980207-03-6112 | zhamri | Db.sdn.bhd

Student (matricNo, stuName, semester, session, badge),
Primary Key matricNo
Student 

matricNo | stuName | semester | session | Batch
-- | -- | -- | -- | --
255515 | noradilla | 7 | 2018/2019 | A171

Staff (staffId, staffName),
Primary Key staffId
Staff

staffID | staffName
-- | --
001 | khalida

Section(section, secName, secPercent),
Primary key section

Section | SecName | SecPercent
-- | -- | --
1A | Individual   assesment | 20%
1B | Project   assesment | 20%
2A | ProjectPresentation | 20%
2B | Individual   assesment | 20%
2C | Project   assesment | 20%



video presentation https://youtu.be/brM9V1Lf9YQ

Reference
1.1NF, 2NF, 3NF and BCNF in Database Normalization. (n.d.). Retrieved 11 21, 2018, from http://www.studytonight.com/dbms/database-normalization.php
2.Date, C. J. (1999). An Introduction to Database Systems. Addison-Wesley. Retrieved 11 21, 2018
3.Julien, L. R., Liu, W., & Yu, H.-l. (2006). Normalization support in a database design tool. Retrieved 11 21, 2018, from http://freepatentsonline.com/y2007/0168334.html
4.Kostoff, R. N., & Martinez, W. L. (2005). Is citation normalization realistic. Journal of Information Science, 31(1), 57-61. Retrieved 11 21, 2018, from http://journals.sagepub.com/doi/abs/10.1177/0165551505049260
5.Wang, T. J., Du, H., & Lehmann, C. M. (2010). Accounting For The Benefits Of Database Normalization. American Journal of Business Education, 3(1), 41-52. Retrieved 11 21, 2018, from http://files.eric.ed.gov/fulltext/ej1060329.pdf


