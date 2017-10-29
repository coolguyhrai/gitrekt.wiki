# HabitType Documentation

HabitType is custom object for the application. 
An entity of this type is created when a user creates a habit. It can have a title, a reason, a start date, a plan and a status indicator.
The plan is represented is represented by a list of max 7 integer values, where each value may represent the time in 24-hour clock for the habit for that day. A day can be added or removed from the list.
The status indicator is represented the number of times the habit was completed by the user after being scheduled, and the max number of times it could have occurred since being scheduled.

Attributes:
* private String title
This is a private String variable, which contains the title of the HabitType. It cannot be greater than 20 chars
* private String reason;  // reason for the habit type
This is a private String variable, which contains the reason for the HabitType. It cannot be greater than 30 chars
* private Date dateToStart; // date to start
This is a private Date type object, which contains the start date for the HabitType. 
* private ArrayList<Integer> plan; // list of days of the week for the plan
This is a private ArrayList<Integer> object. It will describe the weekly plan for the HabitType. It will consist of a max of 7 integer values and a min of 0, for every day of the week. Sunday will be at index position 0, Monday at 1, Tuesday at 2, Wednesday at 3, Thursday at 4, Friday at 5 and Saturday at 6. If a HabitType is scheduled for a certain day, an integer value representing the hour (in 24 hour clock) will be added to the appropriate index value.
* private Integer completedCounter; // habit events currently completed
This is a private Integer variable, which is a counter for how many times the user has completed the habit
* private Double currentMaxCounter; // total number of habits events possible so far
This is a private Integer variable, which is a counter for how many times the habit has been scheduled so far
    
Methods:
*    public String getTitle() {
    }
This method returns the title string

*    public Boolean setTitle(String title) {
    }
This method sets a given string as the title string. It ensures that the given string is 20 chars or less

*    public String getReason() {
    }
This method returns the reason string

*    public Boolean setReason(String reason) {
    }
This method sets a given string as the reason. It ensures that the given string is 30 chars or less

*    public Date getDateToStart() {
    }
This method returns the start date

*    public void setDateToStart(Date dateToStart) {
    }
This method sets a given date to as the start date

*    public ArrayList<Integer> getPlan() {
    }
This method returns the plan for the habit as a list of max 7 integers

*    public Boolean setPlan(ArrayList<Integer> plan) {
    }
This method sets a given list of 7 integers (max) as the plan for the habit

*    public Double getStatus(){
    }
This method returns a Double value of the completedCounter divided by currentMaxCounter

*    public void incrementCounter(){
    }
This method increments the completedCounter by 1

*    public void incrementMaxCounter(){
    }
This method increments the currentMaxCounter by 1

*    public Boolean addDayToPlan(Integer pos, Integer hour){
    }
This method adds a day to the habit plan.

*    public Boolean removeDayFromPlan(Integer pos){
    }
This method removes a day from the habit plan.