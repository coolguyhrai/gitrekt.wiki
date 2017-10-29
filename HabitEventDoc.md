# HabitEvent Documentation

A HabitEvent is a custom object for the application
It is generated for every occurrence of each habit, and it is viewable under History

## Attributes
*    private HabitType habit; // Habit that the current event corresponds
This is the HabitType that the current event belongs to
*    private String comment; // comment for the event - <= 20 chars
This is the comment string for the event
*    private String image; // temporary placeholder for an image object
This is a temporary placeholder for an image object
*    private String location; // temporary placeholder for a location object
This is a temporary placeholder for a location object

## Methods:
*    public HabitEvent(HabitType habit) {
    }
This is a constructor for the HabitEvent object. It requires to be associated with a HabitType. The HabitType must be verified by the callee

*    public HabitType getHabit() {
    }
This returns the HabitType that the current object is associated to

*    public void setHabit(HabitType habit) {
    }
This associates the current HabitEvent object with the given habit type

*    public String getComment() {
    }
This returns the comment string for the event

*    public Boolean setComment(String comment) {
    }
This method sets the given comment string as the comment for the current event. It also verifies if the given comment is 20 chars or less. It returns True if the comment was successfully set or False otherwise