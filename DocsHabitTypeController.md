public class HabitTypeController {
    private Context ctx;
    private final String FILE_NAME = "habitTypes.sav";
    private final String ID_FILE_NAME = "htid.sav";
    private final String DATE_FILE_NAME = "htdate.sav";

    public HabitTypeController(Context givenContext){
        this.ctx = givenContext;
    }

    /**
     *
     * This method creates a new habit type object, given its name, reason
     * start date, and ArrayList of Integers representing the days of the week for
     * its schedule
     *
     * @param title
     * @param reason
     * @param startDate
     * @param schedule
     */
    public void createNewHabitType(String title, String reason,
                                   Calendar startDate, ArrayList<Integer> schedule) {
    }

    public ArrayList<HabitType> getAllHabitTypes(){
    }

    public void generateHabitsForToday(){
    }

    public ArrayList<HabitType> getHabitTypesForToday(){
    }

    public void deleteAllHabitTypes(){
    }

    public void deleteHabitTypesForToday(){
    }

    public void deleteHabitType(Integer requestedID) {
    }

    public HabitType getHabitType(Integer requestedID) {
    }

    public ArrayList<HabitType> getHabitTypeElasticSearch() {
    }

    public void editHabitTypeTitle(Integer requestedID, String newTitle){
    }

    public String getHabitTitle(Integer requestedID){
    }

    public String getHabitReason(Integer requestedID){
    }

    public Calendar getStartDate (Integer requestedID){
    }

    public ArrayList<Integer> getSchedule (Integer requestedID){
    }

    public Integer getCompletedCounter(Integer requestedID) {
    }

    public Integer getMaxCounter(Integer requestedID) {
    }

    public void incrementHTCurrentCounter(Integer requestedID) {
    }

    public void incrementHTMaxCounter(Integer requestedID) {
    }

    public void loadFromFile() {
    }

    public void saveToFile() {
    }

    public void saveHTID(){
    }

    public void loadHTID() {
    }

    public void saveHTDate(){
    }

    public void loadHTDate() {
    }
}
