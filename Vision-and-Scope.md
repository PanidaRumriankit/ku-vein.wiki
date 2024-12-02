## 1. Problem Statement
### 1.1. Background
At Kasetsart University, students often rely on informal networks, friends, classmates, or online forums to gather information about courses, instructors, and the workload involved in their major which some might need more information. However, these sources can be incomplete, biased, or inaccessible to everyone, leaving some students without adequate information. KU Vein addresses these gaps by providing an anonymous platform where students can freely review and rate the subjects they have taken.
### 1.2. Stakeholders and Their Needs
| Stakeholder |                                                              Major Interests                                                             |                                                             Value                                                             |
|:-----------:|:----------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------:|
| Students    | Access to reviews of every subject at Kasetsart University to make informed decisions about course selection. Ensuring the platform remains anonymous. | Ability to prepare themselves before the courses they are going to learn, reducing stress and improving academic performance. |
| Professors  | Understanding student feedback to improve course content and teaching methods.                                                           | Insights into student experiences and areas for improvement, leading to enhanced teaching effectiveness and course quality.   |
| Alumni      | Providing feedback on courses they have completed to help future students. Keeping the platform relevant to current academic trends.     | Contribution to the university community by sharing their experiences and helping shape future curricula.                     |
### 1.3. Users or Customers
The primary users of the KU Vein platform are undergraduate students at Kasetsart University. These students are often looking for detailed, candid reviews of their courses to help them make informed decisions about their academic journey. Currently, students rely on word-of-mouth, informal networks, or limited online platforms to gather information about courses, which can lead to inconsistent and biased data. The lack of a centralized, reliable source of feedback leaves many students making course choices without a clear understanding of what to expect.

This gap in accessible course information creates significant challenges for students, such as enrolling in courses that may not align with their academic goals or learning preferences. The anonymity KU Vein aims to solve these issues by offering a platform where students can access various reviews.
### 1.4. Existing Solutions and Opportunity
There is an existing quite similar application for this online called KUclap but it has limitations and the purposes of these 2 apps are different.

[KUclap](https://www.kuclap.com/) is designed to facilitate the anonymous review of general education subjects at Kasetsart University. In contrast, KU Vein now includes courses beyond just General education courses. Additionally, KUclap has limitations, including the absence of an organization login system to improve the review section and prevent spam, as well as a lack of subject group classification. KU Vein aims to overcome these limitations, offering a more organized platform with reduced spam, tailored to the diverse needs of students across various courses.
## 2. Vision of the Solution
### 2.1. Vision Statement
For KU undergraduate students who want to read or write major-specific subject reviews, our product is a web application that provides the ability to read and write reviews on major-specific subjects. 

Our product provides a website for reading and writing reviews, giving a vote on a review, classifying subjects by major, and filtering reviews by earliest, latest, or most voted. Additionally, users can bookmark their favorite notes, and follow their favorite user.
### 2.2. Major Features
1. Users can browse and read course reviews without the need to log in
2. Reviewers must log in with their KU account to submit reviews, but their identity remains anonymous.
3. Reviewers provide feedback by selecting the year they took the course, their final grade, and sharing their overall thoughts and experiences with the course.
4. Default sorting reviews based on the latest submissions. Users can also sort reviews by upvotes or the earliest submissions to find the most relevant information.
5. Users can report reviews that are against the rules, for example, hate, abuse, violence, privacy, etc.
6. There are Q&A section and sharing section for each course.
7. Users with accounts can save notes as bookmarks
### 2.3. Additional Features
1. The follow feature provides notifications to followers whenever the users they follow post new notes. A red dot will pop up on the icon and when clicked on the icon, the short description will appear.
2. Users can personalize their browsing experience by choosing between a dark theme or a light theme.
### 2.4. Features that will not be developed
Features that compromise privacy by gathering personal data, including real academic grade and real name.
### 2.5. Risks
**External factors:**
- Negative reviews could unfairly damage the reputation of certain courses or instructors, leading to conflicts with faculty members or administration.
- The platform may struggle to attract a sufficient number of active users and reviewers, leading to limited content and reduced value for the user base.

**Internal factors:**
- Over time, maintaining and updating the platform could become a burden if not properly managed, leading to obsolescence or abandonment.
### 2.5. Additional Detail
1. Collect information about courses from [KU curriculum website](https://registrar.ku.ac.th/class
) by web scraping through the website.
2. Promote the platform through university channels, incentivize reviews, and ensure the platform’s usability and relevance to encourage participation.
3. All reports will be handled by the development team.
## 3. References
[KUclap](https://www.kuclap.com/)

[Registra KU, ตารางเรียน](https://registrar.ku.ac.th/class)