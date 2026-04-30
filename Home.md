Welcome to the cs690-project-jakefitness wiki!

## Scenario
### A Day in the Life of Jake

**_Morning_**

Jake wakes up feeling motivated. He’s been meaning to get back into a workout routine but hasn’t been consistent. Today’s the day to restart! 

After breakfast, he grabs a pen and paper to sketch out a weekly plan. “Maybe cardio on Mondays, strength training on Wednesdays, and yoga on Fridays?” he mutters, scribbling down ideas. But the paper quickly becomes cluttered, and he leaves it on the counter, half-finished. 

**_Late Morning_**

At work, Jake’s coworker Chris talks about their new gym plan. “I stick to a schedule, but I always mix up the exercises,” Chris explains. “It keeps me from getting bored.” 

Jake nods, wondering how he could do the same. He thinks about looking up workout ideas online but doesn’t have time. 

**_Lunch_** 

Over lunch, Jake scrolls through a fitness blog and jots down a few ideas for new exercises. His notes include things like “push-ups, squats, planks,” but there’s no structure. 

He feels overwhelmed by the number of workouts to choose from and quickly loses interest. “I just need something simple to follow,” he thinks. 

**_Afternoon_** 

Jake heads to the gym after work, determined to try his new plan. When he gets there, he realizes he didn’t bring the notes he wrote this morning. “What was I going to do today?” he mutters, frustrated. 

He ends up doing the same old exercises he always does, feeling like he’s making no progress. 

**_Evening_** 

Back home, Jake sits on the couch, scrolling through social media. He sees a post from a friend who’s tracking their fitness journey. “They make it look so easy,” he sighs. 

He glances at his half-finished workout plan on the counter. “If only there were a way to organize this without all the guesswork,” he thinks. But the thought drifts away as he gets up to make dinner. 


## Business Requirements
We create a digital fitness management system that enables users to organize workout plans, track exercise variety, and eliminate manual record-keeping, to improve consistency and reduce planning frustration.

## Use Cases
* **UC1: Manage personal exercise library**
  * [FR1: Add new exercise to library](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/1)
  * [FR2: View all exercises in library](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/2)

* **UC2: Create and modify weekly schedules**
  * [FR3: Assign exercises to specific days](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/3)
  * [FR4: Clear or edit scheduled exercises](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/4)

* **UC3: Execute daily workout (gym mode)**
  * [FR5: Display current day's planned exercises](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/5)
  * [FR6: Mark exercise as completed](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/6)

* **UC4: Dynamic workout generator**
  * [FR7: Generate random workout of 3 exercises](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/7)
  * [FR8: Filter random generation by category](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/8)

* **UC5: Session history tracking**
  * [FR9: Save workout data to local file](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/9)
  * [FR10: Display summary of last 7 days](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/10)
  * [NFR1: Portability and Data Persistence](https://github.com/FeodoraTeferi/cs690-project-jakefitness/issues/11)

## Prioritization Reasoning
* High Priority (Core Logic): These focus on the foundational needs of Jake. Without the ability to store exercises (UC1) and view a daily plan (UC3), the application fails to solve his primary problem of losing his notes and feeling disorganized at the gym.

* Medium Priority (User Experience): These items, like tracking history (UC5), provide long-term value and motivation. While the app is functional without them, they are necessary for a complete fitness journey.

* Low Priority (Bonus Features): Features like the random workout generator (UC4) are included to address boredom and variety. These are nice to have features that will be implemented once the core system is stable.

## Constraints
* User Interface: The app will be strictly console based.

* Platform: The software must be developed using .NET, the latest version.

* Environment: The project will be managed and hosted on a GitHub repository, with all relevant materials (code and documentation) stored there.

## Visual Prototype
<img width="876" height="554" alt="first-prototype" src="https://github.com/user-attachments/assets/e53ac956-998f-4519-913d-6c0f8ec2cdbb" />
