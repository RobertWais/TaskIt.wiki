# TaskIt
# TaskIt

TaskIt is a task manager for grounds keepers of all sorts to manage issues on the ground with an easy to use UI that displays tasks through shapes on the grounds’ blueprints

# Audience
The audience is users who work at any area with grounds.


# Experience
The user opens the app to Login/Signup/Sign a Company Up. The user can sign up and during the sign up stage must give the unique identifier for their given company. The Login is if the user already has an account with a company. The sign a company up is to create a company which has a name and a unique identifier for users to acquire. Once signed in the user can insert shapes onto the blueprint that is loaded for each company and delegate tasks with those shapes based on their position. The user can also tap previous shapes and can complete a task

# Technical
Firebase – (Companies, Company Image, Company image layovers,Users, Tasks,)
CoreData – (Saving image locally on user’s phone so that they don’t have to load that every time from Firebase)

## Technical

- `User` Firebase model
  - `email: String`
  - `username: String`
  - `string: String`
  - 'tasks: [Tasks]

- `Company` Firebase model
  - `name: String`
  - `users: [User]`

- 'Task' Firebase model
  - `shape: ShapeView`
  - `users: [User]'
  - `description: String'

- 'ShapeView' local model
  - `type: enum`
  - `color: UIColor'


## Views
Add sketch

​
## Controllers
- StartVC 
- SignUpVC 
- CompanySignUpVC 
- MapVC 
- ConfirmVC (Modal)


# Daily Milestones


Week 1
## Monday/Tuesday
 Confirm structure of holding data
 Confirm and start logging in users and companies
 Build Firebase Database/Auth
 Build Login

## Wednesday/Thursday
	Image with scrollView loaded (Play with settings)
	UI Build for toolbar
	Presenting Modal Confirm View
	Start Loading images and figuring out location

## Friday
	Start saving location of shapes on firebase
	Refractor





Week 2


## Monday/Tuesday
	Storing overlays at a certain location solved and stored
	Testing out different device styles
## Wednesday/Thursday
	Storing tasks in the shapes being stored
	Storing data in Firebase about tasks
	Building modal views for tasks when Touched/Entered

## Friday/Saturday
	Running Tests
	Adding users to tasks / Confirm Task is finished
	Log out feature if time 
## Sunday
	Refractor

Week 3

## Monday
	Log out feature if not done 
	Paperwork

## Tuesday – (Wait)