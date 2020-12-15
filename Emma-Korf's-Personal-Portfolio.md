# Personal portfolio

Name: Emma Korf \
Student number: 18070558 \
Course: Applied Data Science \
Project group: OrthoEyes 

### A short summary of our project
///

# Table of contents
*  [Obligatory criteria](#obligatory_criteria)
   *  [Datacamp accomplishments](#datacamp)
   *  [Reflection on my own contribution to the project](#reflection_own)
   *  [Reflection on my own learning objectives](#reflection_learning)
   *  [Evaluation on the group project as a whole](#reflection_group_project)

*  [Research Project](#research_project)
   *  [Task definition](#task_definition)
   *  [Evaluation](#evaluation)
   *  [Conclusions](#conclusions)
   *  [Planning](#planning)

*  [Communication](#communication)
   *  [Feedback](#feedback)
      *  [Received feedback from groupmembers](#received_fb)
      *  [Given feedback for groupmembers](#given_fb)
   *  [Presentations](#presentations)
      *  [Public presentation week 4](#public_pres_4)
      *  [Presentation week 11](#pres_11)
      *  [Presentation week ??](#pres_??)
*  [Communication](#communication)
   *  [Plan of Attack](#poa)
   *  [Documentation anomalies in the dataset](#doc_anomalies)
   *  [Documentation of essence features of 'AB'](#essence_AB)
*  [Predictive Analytics](#written_code_and_results)
   *  [Rotation matrices](#rotation_matrices)
      *  [Plotting the symmetry of the rotation in the shoulders](#code_sym_rot_shoulder)
         *  [Results of plotting the symmetry of the rotation in the shoulders](#res_sym_rot_shoulder)
      *  [Plotting Euler angles (Z1, X, Z2) left for two categories](#code_eul_z1xz2_left)
         *  [Results of plotting Euler angles left (category 1 and 3)](#res_eul_left_1_3)
   *  [Search for features](#search_features)
      *  [Position, velocity and acceleration](#p_v_a)
         *  [Code for plotting position, velocity and acceleration](#code_p_v_a)
         *  [Results of plotting position, velocity and acceleration](#res_p_v_a)
         *  [Code of experiments implementing velocity and acceleration](#code_exp_vel_acc)
         *  [Results of experiments, what are promising features?](#res_exp_vel_acc)
      *  [Angular velocity and acceleration](#angular_v_a)
         *  [Code for calculating angular velocity and acceleration and implementing in an experiment](#code_res_angular_v_a) 

# Obligatory criteria <a name="obligatory_criteria"></a>
## Datacamp accomplishments <a name="datacamp"></a>

* Introduction to Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate2.pdf)
* Intermediate Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate3.pdf)
* Python Data Science Toolbox (Part 1) : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate4.pdf)
* Python Data Science Toolbox (Part 2) : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate5.pdf)
* pandas Foundations : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate6.pdf)
* Introduction to Data Visualization in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate7.pdf)
* Manipulating DataFrames with pandas : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate19.pdf)
* Data Types for Data Science in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate20.pdf)
* Cleaning Data in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate8.pdf)
* Preprocessing for Machine Learning in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate9.pdf)
* Merging DataFrames with pandas : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate10.pdf)
* Exploratory Data Analysis in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate11.pdf)
* Hyperparameter Tuning in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate12.pdf)
* Writing Efficient Python Code : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate13.pdf)
* Winning a Kaggle Competition in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate14.pdf)
* Intermediate Data Visualization with Seaborn : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate15.pdf)
* Introduction to Deep Learning with PyTorch : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate16.pdf)
* Introduction to Data Science in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate17.pdf)
* Working with Dates and Times in Python : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate18.pdf)
* Data Manipulation with pandas : [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/certificate_1.pdf)

<details>
   <summary>Click for a brief look at all the completed DataCamp courses</summary>

All the mandatory courses, advised courses and some extra courses that interest me are completed.  
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/datacamp_proof1.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/datacamp_proof2.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Datacamp%20Accomplishments/datacamp_proof3.png)

</details>

## Reflection on my own contribution to the project <a name="reflection_own"></a>
///

## Reflection on my own learning objectives <a name="reflection_learning  "></a>
///

## Evaluation on the group project as a whole <a name="reflection_group_project "></a>
///

# Research project <a name="research_project"></a>

## Task definition <a name="task_definition"></a>
Over the past three years, different project groups have worked on the project OrthoEyes. The final goal of the project is to classify individuals with different gradients of shoulder injuries, using a machine learning model and a camera. For this iteration of the project we are focusing on expanding and perfecting the OR-ensemble by searching for and implementing trustworthy and effective features. This is done by brainstorming features, evaluating the results of these features and their mathematical operations used, and medically justifying the useful features. We also want to make the model more trustworthy by cleaning and scaling the data which is used to train, validate and test the ensemble.

**Main research question**

Which models can be added to the OR-ensemble to improve the ability to identify individuals as part of the correct patient group, using the existing data gained from a Flock of Birds system? 

**Sub-questions**
* Based on the 3D animations from the Flock of Birds system, which features are promising for classifying shoulder injuries from a physio therapeutic perspective?
* Based on the data from the Flock of Birds system, which features are promising for classifying shoulder injuries from a data science perspective? 
* Which ensemble methods result in the highest recall given a precision of 1.0 and is medically justifiable?  
* What is the certain added value of the parameters that were chosen in addition to the existing ensemble? 
* How do patients refrain certain parts of movements and how can this be recognized in the data set? 

The group and I wrote a 'Plan of Attack' which explains the goal, challenge, cause, target, result, planning, scope, consequences, conditions, and risks of this project in greater detail. The parts I wrote in this document are: challenge and cause. I read and gave feedback on every paragraph and helped thinking and formulating the research questions. To take a look at this entire document, [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Plan%20of%20Attack.pdf). \
\
P.s. The research questions in the document differ from the research questions stated above, because after a couple of weeks we made small alterations in the focus of our study. The research questions in the attached document are not up to date, whilst the questions above in the text are the most recent version.

## Evaluation <a name="evaluation"></a>
### Future work in Data Science
To be quite honest, I started this minor because it sounded very interesting and cool to me and this was one of the few possibilities I had to escape from delay in my studies. I was not at all known with what Data Science entailed and what I would use it for in the rest of my career. Although I started this minor for kind of a mediocre reason, I learned a lot and came to really like the field of Data Science. So much so that I hope to give it a place in my future internships, studies and/or jobs.

Maybe a cool thing to note is that I will be applying what I learned during this minor in my internship at ASML, in the semester right after this minor. Writing software is surely a part of my study, Mechatronics, but not that great of a section that I can do all my internships in Data Science. But for my first internship, I will be analyzing data and creating models to give an indication of the quality of the data. It is a really exciting opportunity to apply everything I learned from this minor and apply it at such a successful company as ASML. This also inspired me to seriously consider Data Science as a Master, because it combines my enthusiasm for writing code, mathematics and building a new and useful applications.

As for my job, I am still not really sure where I see myself working in the future. It is hard for me to make such decisions, so I would rather keep studying and after completing my Bachelor continue with a master at the TU Delft. Maybe I will get more of an idea into where I would like to work during my internships. But for now, I am not sure what I want to do as a job and therefore am unsure if I will do something with Data Science at my job. The possibility is there, because I really enjoyed the project, working with data and models like we did, and coming to a great result at the end of the period. 

### Reflection of my own research
In the beginning of the minor the group and I were trying to establish the direction we wanted to go with our research and familiarizing ourselves with the subject at hand. As part of getting in touch with the project OrthoEyes and clearing up what was already done by previous iterations of the project, I read the paper of three previous groups that worked on this project.\
**Previous papers:**
* [One-Sided Clissification for Interpretable Predictions](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/ortho.pdf) by Jeroen Vuurens, Tony Andrioli and Erwin de Vlugt
* [Kinematic analysis of shoulder motion for diagnostic purposes](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/Ortho_Eyes_Paper.pdf) by Arjun Sardjoe Missier, Lennart van Koppen, Brice Lang-Nguyen, Raphael Pickl, Hassan Ali, Eddie Versluis, Rachelle Kiepe, and Dr. Tony Andrioli
* [Kinematic analysis of shoulder motion for diagnostic purposes](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/paper_ortho_eyes2018-2019.pdf) by Kasper van der Hoofd, Luke de Keijzer, Vincent van den Oord, Rogier Zitman, and Dr. Tony Andrioli 

For some more specific subjects, I did research on topics including rotation matrices, Euler angles, and human joint motion. Most of the papers we found were not useful or usable for our project, which is why I did not include them in the list. These are some of the papers from which we gather a lot of information and used to get further in our project. \
**Helpful papers I read:**
* [Computing Euler angles from a rotation matrix](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/euler.pdf) by Gregory G. Slabaugh
* [Euler Angle Formulas](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/EulerAngles.pdf) by David Eberly
* [Three-Dimensional Rotation Matrices](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/rotation_12.pdf) from the Harvard syllabus for Mathematics of Modern Physics
* [ISB recommendation on definitions of joint coordinate systems ofvarious joints for the reporting of human joint motion—Part II:shoulder, elbow, wrist and hand](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Literature%20(%2Bnotes)/Wu_etal_2005%20(1).pdf) by Ge Wua, Frans C.T. van der Helmb, H.E.J.(DirkJan)Veeger, Mohsen Makhsouse, Peter Van Royf, Carolyn Angling, Jochem Nagelsh, Andrew R. Kardunai, Kevin McQuadej, Xuguang Wangk, Frederick W. Wernerl, and Bryan Buchholz


## Conclusions <a name="conclusions"></a>
///

## Planning <a name="planning"></a>
To plan the project, we used a Trello-board and a basic long term planing.

<details>
   <summary>Click here to view both plannings and explanations</summary>
The image below is a screenshot of the second version of the main planning Jamsijn made. It is a global overview of the project and what general tasks need to be completed by which dates. This general planning helped stay on track and guide us through the project, but I have found the trello page a lot more useful than the global planning. We used the trello page every day and updated it weekly, but left the longterm planning behind a little during the progress of the project. It did help us keep track of where we were in the progress and if we were not falling behind on our tasks.
<img src="https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/longterm_planning.png" width="640" height="350"/>

I added an image of the Trello board below and will give a short explanation of how we used it. DataCamp courses and Jupyter assignments were organized chronologically and every member of the project group could tick off their name if they finished that assignment. Due dates were implemented to keep up with the schedule. There is a to do list, which covers all tasks that need to be done and due dates as soon as these are decided. Every monday morning after the daily standup and weekly presentations, we had a planning meeting to list new tasks and discuss the deadlines for each of these tasks. As soon as we divided the tasks among the members of the team, the tasks were added in Trello (adding a cover to clearly distinguish the aspect of the project the task relates to) and back to work we went. As soon as a task was started and work on, this task is moved to 'In progress', 'Bezig' in Dutch. When the task is done, the card is moved to 'Done', or 'Klaar' in Dutch and the deadline in ticked of. \
Seeing that the Trello page was easy accessible for all member of the group and all lecturers, it seemed like a good idea to list the literature we used in Trello too, including the name of whom found the paper. Furthermore, the retrospectives are planned in Trello and the results of these meetings, along with a group picture, is added every week. The presentations are also planned, under the name 'Presentaties'. If there were any tasks put on hold for a while or random ideas that could be useful in the future, these are added under 'Overig'. Everyone was in charge of updating their own cards and most of the times, this went great. Sometimes people needed a nudge to keep up with the board, but overall it was a great way to keep a grasp of the progress.\
<img src="https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/trelloboard.png" width="640" height="350"/>


</details>




### Received feedback from group members <a name="received_fb"></a>

<details>
   <summary>Click for received feedback from groupmembers</summary>

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_groep_voor_emma.png)

</details>

### Given feedback for groupmembers <a name="given_fb"></a>

<details>
    <summary>Click for given feedback to groupmembers per member</summary>

#### Feedback for myself
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_emma_voor_emma.png)
#### Feedback for Jasmijn
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_emma_voor_jasmijn.png)
#### Feedback for Donna
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_emma_voor_donna.png)
#### Feedback for Beau
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_emma_voor_beau.png)
#### Feedback for Danny
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_emma_voor_danny.png)
#### Feedback for Tim
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/360%20degree%20feedback/feedback_van_emma_voor_tim.png)

</details>

# Communication <a name="communication"><a/>
## Plan of attack <a name="poa"><a/>

<details>
   <summary>Click to view the challenge and cause, and a link to the entire POA</summary>

### Challenge and cause
When making the plan of attack, we divided the parts of the document over each group member. I volunteered to write the challenge and the cause for the project. I added an image of these parts down below. 

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/challenge%20and%20cause.png)
### Entire plan of attack
If you would like to review the whole plan of attack, including the parts my group members wrote, [click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/Plan%20of%20Attack.docx).

</details>

## Documentation anomalies in the dataset <a name="doc_anomalies"><a/>
Tim and Jasmijn were given the assignment to provide insight in were the anomalies in the dataset are. They did this by building some code and typing the results somewhere in the comments of that code. To provide some more oversight, I took a look at the code and formulated the anomalies properly. I took a screenshot of the document I made and added in the Teams files.

<details>
   <summary>Click for the documentation of anomilies in the dataset</summary>

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Paperwork/documentation%20anomilies%20in%20dataset.png)

</details>

## Documentation of essence features of 'AB' <a name="essence_AB"><a/>
In order to keep track of the great amount of combinations that can be made when trying out potential features, I kept a sort log of the feature combinations along with the used parameters. The results of the experiments are added as screenshots and the promising features are marked yellow. To get a better explanation, view the 'Results of experiments, what are promising features?' chapter of this Wiki. There I added all combinations that seem promising to add to the existing ensemble and explain what parameters were used etc.
This document was a quick and dirty approach to keep track and show what features I had already checked. [Click here to view the document](!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!)

## Presentations <a name="presentations"></a>
### Public presentation week 4 <a name="public_pres_4"><a/>
In week four of the minor the first public presentations were given. I gave the presentation to represent my project group, explained what our project was, what the goals are and how far we have come so far. Also I showed some results of plotting some features. The presentation I gave is linked here, to view in the GitHub code. There you can download it, if you would like to review. [Click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/Presentations/public%20presentation.pptx)

### Presentation week 11 <a name="pres_11"><a/>
In the beginning of week eleven I gave the weekly presentation representing the group. Beginning with a short summary of what our project entails, continuing with the progress we made in the week after the last presentation. Then gave a short overview of the planning for this week, including the meeting with the project owner Jurriaan de Groot and continuing to analyse the features we have found in the last couple of weeks. The full presentation is linked here, to view in the GitHub code. There you can download it, if you would like to review the topics and/or slides I just mentioned.
[Click here](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Communication/Presentations/Week%2011%20presentation%20(16-11).pptx)

### Presentation week ?? <a name="pres_??"><a/>


# Predictive Analytics <a name="written_code_and_results"><a/>
## Rotation matrices <a name="rotation_matrices"></a>
### Plotting the symmetry of the rotation in the shoulders <a name="code_sym_rot_shoulder"><a/>
Danny and I worked on writing code to plot the symmetry of rotation in the shoulder blades, per rotation (Z1, X, Z2). We specifically looked at the abduction movement, because there is a clear range of heights of the wrists where the shoulder blades should start to move.  I assisted Danny by researching information, watching along as he programmed, gave my insights and opinion and asked for explanation if I didn't understand a part of the code. Danny did the writing itself and most of the building of the code, because I have some trouble with that. It helped to look at his approach and the next time we program together, I will do the actual programming and building the code to apply what I learned.The written code is added in screenshots below.

<details>
   <summary>Click here to view screenshots of the code</summary>

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20sym%20shoulder%20deel1.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20sym%20shoulder%20deel2.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20sym%20shoulder%20deel3.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20sym%20shoulder%20deel4.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20sym%20shoulder%20deel5.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20sym%20shoulder%20deel6.png)

</details>

#### Results of plotting the symmetry of the rotation in the shoulders <a name="res_sym_rot_shoulder"><a/>

<details>
   <summary>Click here to view the results of the code above</summary>

##### Result of plotting symmetry of rotation in the shouders for category 1 patient 1
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/sym_rot_c1_p1.png)
##### Result of plotting symmetry of rotation in the shouders for category 2 patient 5
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/sym_rot_c2_p5.png)
##### Result of plotting symmetry of rotation in the shouders for category 3 patient 5
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/sym_rot_c3_p5.png)
##### Result of plotting symmetry of rotation in the shouders for category 4 patient 2
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/sym_rot_c4_p2.png)

</details>

### Plotting Euler angles (Z1, X, Z2) left for two categories <a name="code_eul_z1xz2_left"><a/>
In the understanding code Euler angles for two categories are calculated for the movement abduction, AB. These Euler angles are added to the initial data frame and plotted in subplots. The Euler angles are constructed by multiplying yaw1, pitch and finally yaw2. All these different rotation angles are plotted separately from each other, for all the patients in each category. The patients with a frame count greater than 200 were excluded from these graphs, because it distorts the information in the plots with significantly lower amounts of frames. 
I was the one that wrote this program, with Danny helping by talking me through building the code and assisting by explaining his vision for components of the code and researching some functions.

<details>
   <summary>Click here to view screenshots of the code</summary>

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20euler%20deel1.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20euler%20deel2.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/plot%20euler%20deel3.png)

</details>

#### Results of plotting Euler angles left (category 1 and 3) <a name="res_eul_1_3"><a/>
The result of plotting the rotations for Z1, X and Z2 individually per person is displayed below. We aren't certain what kind of conclusions we can make with this information, but will definitely dive into that.  

<details>
   <summary>Click here to view the results of the code above</summary>

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/euler_angles_Z1.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/euler_angles_X.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Rotation%20Matrices/euler_angles_Z2.png)

</details>

## Search for features <a name="search_features"></a>
### Position, velocity and acceleration <a name="p_v_a"></a>
#### Code for plotting position, velocity and acceleration <a name="code_p_v_a"></a>
In the search of new features to make a separation between the options in the OR ensemble, we wanted to plot the position, velocity and acceleration of the elbow of both sides of a patient. Danny and I made the beginning of the code and together with Donna I finished writing this code.

<details>
   <summary>Click here to view screenshots of the code</summary>
 
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/acc_vel_code1.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/acc_vel_code2.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/acc_vel_code3.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/acc_vel_code4.png)

</details>

#### Results of plotting position, velocity and acceleration <a name= "res_p_v_a"></a>
The results of the code added above looked like this. We plotted the attributes of category 1, patient 1 where we can see a smooth movement in the y and z direction. The velocity increases and decreases gradually, indicating a smooth movement without any weird movements. The acceleration has very small spikes and comparing the height of these spikes seems to hint to an increase in height of spikes if the patient suffers from greater injuries.

<details>
   <summary>Click here to view results of the code above</summary>

##### Results of plotting position, velocity and acceleration (category 1: patient 1)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/results/acc_vel_plot_cat1_pat1.png)

##### Results of plotting position, velocity and acceleration (category 2: patient 19)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/results/acc_vel_plot_cat2_pat19.png)

##### Results of plotting position, velocity and acceleration (category 3: patient 12)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/results/acc_vel_plot_cat3_pat12.png)

##### Results of plotting position, velocity and acceleration (category 4: patient 1)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/results/acc_vel_plot_cat4_pat1.png)

</details>

#### Code of experiments implementing velocity and acceleration <a name= "code_exp_vel_acc"></a>
When certain feature look promising to distinguish between different categories, an experiment is made to test if this is actually the case. My task last week was to plot positions, velocities and accelerations in all three directions for the movement 'AB'. Therefor, I wanted to continue working with these features to figure out if the plotted factors are usable in the definite OR-ensemble. 
I did this by writing code you can view below. Since there are a lot of features to be tested and even more possible combinations of promising features and other factors, I thought it would be overkill to show all the code for every instance. Instead I added as much code as possible, with part of the features in the comments. A lot of combinations gave rather bad outcomes like a precision under 1.0 (which is mandatory for all features we add to our ensemble) and extremely low recalls and accuracy. 

<details>
   <summary>Click here to view screenshots of the code</summary>

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/Experiment%20results/exp_acc_vel_code1.png)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/Experiment%20results/exp_acc_vel_code2.png)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/Experiment%20results/exp_acc_vel_code3.png)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/Experiment%20results/exp_acc_vel_code4.png)

</details>

#### Results of experiments, what are promising features? <a name= "res_exp_vel_acc"></a>
The features and specific combinations that fulfilled our wishes and give promising outcomes for the accuracy and recall are added as screenshots below. A short description of the picture and explanation of what the feature is and what parameters were used, are added.

<details>
   <summary>Click here to view screenshots of the code</summary>

The feature used in this experiment is the acceleration of the elbows. First the velocity and then the acceleration is calculated. Followed by taking the absolute value, to be able to take the max over the highest and lowest peak of the plot. After that dropna was used to ensure that there wouldn't occur any problems due to NaN values. The factor which was used in fit_inliers_ensemble is 1.4. As shown in the picture the precision for the feature acc_elbows_z_r_max_AB is 1.0 and the recall and accuracy are acceptable. A nice 0.622 and 0.70 in addition to other promising features, can increase the recall and accuracy even more. (Original ensemble already has recall: 0.702703 and accuracy: 0.833333)

![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Acceleration%20and%20velocities/Experiment%20results/acc_elbow_AB_1234_dropna_factor1.4.png)


</details>

### Angular velocity and acceleration <a name="angular_v_a"></a>
#### Code for calculating angular velocity and acceleration and implementing in an experiment <a name="code_res_angular_v_a"></a>
Jasmijn and I wrote a code to analyse the features 'Angular velocity' and 'Angular acceleration'. Jasmijn wrote the code and I gave my ideas, insights and findings. Along while Jasmijn was creating functions, I worked on creating the same functions to actively be working for the same solution. 
For the movements 'AB', 'AF', and 'RF' the length of the upper arm was calculated first. After that the sum of velocities per arm were calculated using Pythagoras' theorem. By using the formula v=ω*r the angular velocity can be calculated. ω=v/r, where v is the sum of velocities per arm and r is the length of the arm. This calculation was done per frame for both the left and right elbow. 

For the movement 'EL' is also an interesting feature, only the angular velocity of the wrists are interesting instead of the elbows. So a small addition to the already existing code was made, to calculate the length of the forearm for both left and right. The total velocity is divided by the length of the forearm, just like in the formula we used for the other movements. 

To find the angular acceleration, the only addition that has to be done in to differentiate the angular velocity. This is easily done by using the .diff() function by using axis=0 as the argument, so it calculates the difference between the rows of a column.

The results of these features shown in the tables created by running the features in an experiment. 

<details>
   <summary>Click here to view screenshots of the code</summary>
 
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code1.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code2.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code3.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code4.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code5.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code6.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code7.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code8.png)
![](https://github.com/EmmaKorf/PortfolioAppliedDataScience_EmmaKorf/blob/main/Code/Angular%20velocity%20and%20acceleration/ang_vel_code9.png)

</details>


