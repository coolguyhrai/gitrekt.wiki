UC 01.01.01
<table>
  <tr>
    <th>Use case name</th>
    <th>AddNewHabitType</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User adds a new habit type</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects the Create a Habit button</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the new habit type is added to the list of habits</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects Create a Habit button</li>
  <li>User enters habit title </li>
  <li>User enters a reason for the habit</li>
  <li>User selects the start date for the habit</li>
  <li>User selects the occurrence for the habit</li>
  <li>User selects Create Habit button</li>
    </ol> </td>
  </tr>
  <tr>
    <td>User Stories Addressed</td>
    <td><ul>
  <li>US 01.01.01</li>
  <li>US 01.02.01</li>
  <li>US 01.06.01</li>
    </ul> </td>
  </tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot create habit type offline. </td>
</tr>
</table>

UC 01.02.01
<table>
  <tr>
    <th>Use case name</th>
    <th>ViewHabitTypeDetails</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User views the details about a specific habit type</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects a habit from the list of habits</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated, and user has created a habit previously</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User views the details of the habit type</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects the All Habits button</li>
  <li>User selects a habit in the list</li>
  <li>App displays the habit details</li>
    </ol> </td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 01.03.01</li>
  <li>US 01.08.01</li>
    </ul> </td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot view habit type offline. </td>
</tr>
</table>

UC 01.03.01
<table>
  <tr>
    <th>Use case name</th>
    <th>EditHabitTypeDetails</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User edits the details about a specific habit type</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects a habit from the list of habits</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated.<br>User has created a habit previously</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User has changed the details of the habit type</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects the All Habits button</li>
  <li>User selects a habit in the list</li>
  <li>App displays the habit details</li>
  <li>User selects the detail to be changed</li>
    </ol> </td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 01.04.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot edit habit type offline. </td>
</tr>
</table>


UC 01.04.01
<table>
  <tr>
    <th>Use case name</th>
    <th>DeleteHabitType</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User deletes a specific habit type</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects a habit from the list of habits</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated.<br> User has created a habit previously</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the habit type is deleted from the list of habits</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects the All Habits button</li>
  <li>User selects a habit in the list</li>
  <li>App displays the habit details</li>
  <li>User selects Delete Habit button</li>
    </ol> </td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 01.05.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot delete habit type offline. </td>
</tr>
</table>


UC 01.05.01
<table>
  <tr>
    <th>Use case name</th>
    <th>ViewHabitsForToday</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User views the habits for the current day</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>Uses authenticates/opens the app</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User views the habit events he or she has for today</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User views the habit events for the day on the main screen</li>
    </ol></td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 01.07.01</li>
  <li>US 07.01.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Online and Offline Capability. Can view habit events for the current day offline. </td>
</tr>
</table>



