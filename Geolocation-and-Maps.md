UC 06.01.01
<table>
  <tr>
    <th>Use case name</th>
    <th>LocationOnHabitEvent</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>Optionally attach current location to habit event</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>After selecting "create event" user will be asked if they want to add their current location to their habit event, selecting "yes" on popup will successfully do so</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated<br>User creates an event</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User location is attached to their habit event.</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects "create habit"</li>
  <li>User selects on "create event"</li>
  <li>User selects "yes" when asked if they want to add location to their habit event</li>
    </ol> </td>
  </tr>
 <tr>
    <td>User Stories Addressed</td>
    <td><ol>
  <li>US 02.01.01</li>
    </ol> </td>
  </tr>
 <tr>
    <td>Online/Offline behaviour</td>
    <td><ol>
  <li>Offline capabilities not available.</li>
    </ol> </td>
  </tr>
</table>



UC 06.02.01
<table>
  <tr>
    <th>Use case name</th>
    <th>MapOfHabitEvents</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User to see a map of the habit events from their filtered habit history list</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects on map icon in the "social" page</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated<br>User has habit events that have locations</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User views a map of habit events from their filtered habit history list.</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects social button</li>
  <li>User selects the map button</li>
  <li>App displays the locations of habit events on a map </li>
    </ol> </td>
  </tr>
 <tr>
    <td>User Stories Addressed</td>
    <td><ol>
  <li>US 02.01.01</li>
    </ol> </td>
  </tr>
 <tr>
    <td>Online/Offline behaviour</td>
    <td><ol>
  <li>Offline capabilities not available.</li>
    </ol> </td>
  </tr>
</table>



UC 06.03.01
<table>
  <tr>
    <th>Use case name</th>
    <th>FriendsHabitEventLocations</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User views a map of their friends recent habit event.</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects on the map icon on the "Friends" page.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated<br>User has friends that have recent habit events.</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User views the locations of their friends recent habit events on a map. </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects social button</li>
  <li>User selects Friends button</li>
  <li>User selects on the map icon</li>
  <li>App displays a map of their friends recent habit events. </li>
    </ol> </td>
  </tr>
 <tr>
    <td>User Stories Addressed</td>
    <td><ol>
  <li>US 05.03.01</li>
    </ol> </td>
  </tr>
 <tr>
    <td>Online/Offline behaviour</td>
    <td><ol>
  <li>Offline capabilities not available.</li>
    </ol> </td>
  </tr>
</table>



UC 06.04.01
<table>
  <tr>
    <th>Use case name</th>
    <th>HighlightHabitEvent</th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary)</td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>For the user to highlight habit events of theirs or by participants that they are following that are within 5 km of their current location.</td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects "Hightlight Event" on "Create Habit" page before selecting create event.<br>User selects "Hightlight the event of their friends that are within 5km.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated<br>User has friends that have habit events, that are within 5km.<br>User creates habit events.</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User has their habit events highlighted.<br>User has the habit event of their friends highlighted.</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects "Create habit"</li>
  <li>User selects "Highlight" button</li>
  <li>User selects create event</li>
    </ol> </td>
  </tr>
  <tr>
    <td>Basic flow 2</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects "Social"</li>
  <li>User selects "Map" button</li>
  <li>User selects event of one of their friends</li>
  <li>User selects highlight event after selecting on friends habit event</li>
    </ol> </td>
  </tr>
 <tr>
    <td>User Stories Addressed</td>
    <td><ol>
  <li>US 05.03.01</li>
  <li>US 02.01.01</li>
    </ol> </td>
  </tr>
 <tr>
    <td>Online/Offline behaviour</td>
    <td><ol>
  <li>Offline capabilities not available.</li>
    </ol> </td>
  </tr>
</table>



