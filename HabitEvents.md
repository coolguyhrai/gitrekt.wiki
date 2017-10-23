UC 02.01.01

<table>
  <tr>
    <th>Use case name</th>
    <th>AddNewHabitEvent</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User adds a new habit event for the current day</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User has a habit scheduled for the current day</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated. <br>User has created a habit previously.<br>User has a habit scheduled for the current day</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the new habit event is added to History</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects a habit scheduled for today</li>
  <li>User enters an comment (optional)</li>
  <li>User attaches a photograph (optional)</li>
  <li>User attaches current location to habit event (optional)</li>
  <li>User taps Save Event button</li>
    </ol></td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 02.01.01</li>
  <li>US 02.02.01</li>
  <li>US 02.03.01</li>
  <li>US 02.07.01</li>
  <li>US 06.01.01</li>
  <li>US 07.01.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Online and Offline Capability. Can add habit events for the current day offline. </td>
</tr>
</table>

UC 02.02.01
<table>
  <tr>
    <th>Use case name</th>
    <th>ViewHabitEventDetails</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User views the details about a specific habit event</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects a habit event from the History</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated.<br>User has created a habit event previously</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User views the details of the habit event</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects the History button</li>
  <li>User selects a habit event in the list</li>
  <li>App displays the habit event details</li>
    </ol> </td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 02.04.01</li>
  <li>US 07.01.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Online and Offline Capability. Can view habit event details. </td>
</tr>
</table>


UC 02.03.01
<table>
  <tr>
    <th>Use case name</th>
    <th>EditHabitEventDetails</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User edits details of a specific habit event</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects a habit event from the History</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated.<br> User has created a habit event previously</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the habit event details are changed</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects the History button</li>
  <li>User selects a habit event in the list</li>
  <li>App displays the habit event details</li>
  <li>User edits the Habit Event details</li>
    </ol> </td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 02.05.01</li>
  <li>US 07.01.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Online and Offline Capability. Can edit habit event details for the current day offline. </td>
</tr>
</table>


UC 02.04.01
<table>
  <tr>
    <th>Use case name</th>
    <th>DeleteHabitEvent</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User deletes a specific habit event</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects a habit event from the History</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated.<br> User has created a habit event previously</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the habit event is deleted from the History</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects the History button</li>
  <li>User selects a habit event in the list</li>
  <li>App displays the habit event details</li>
  <li>User selects Delete Event button</li>
    </ol> </td>
  </tr>
  <td>User Stories Addressed</td>
    <td><ul>
  <li>US 02.06.01</li>
  <li>US 07.01.01</li>
    </ul></td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Online and Offline Capability. Can delete habit events for the current day offline. </td>
</tr>
</table>




<!--<table>
  <tr>
    <th>Use case name</th>
    <th></th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td></td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td></td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td></td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td></td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li></li>
  <li></li>
  <li></li>
  <li></li>
  <li></li>
  <li></li>
    </ol> </td>
  </tr>
</table>-->


