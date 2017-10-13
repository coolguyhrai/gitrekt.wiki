US 06.01.01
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
    <td>After clicking "create event" user will be asked if they want to add their current location to their habit event, selecting "yes" on popup will successfully do so</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated</td>
    <td>User creates an event</td>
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
  <li>User clicks on "create event"</li>
  <li>User selects "yes" when asked if they want to add location to their habit event</li>
    </ol> </td>
  </tr>
</table>



US 06.02.01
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
    <td>User clicks on map icon in the "social" page</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated</td>
    <td>User has habit events that have locations</td>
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
</table>



US 06.03.01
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
    <td>User clicks on the map icon on the "Friends" page.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated</td>
    <td>User has friends that have recent habit events.</td>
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
  <li>User clicks on the map icon</li>
  <li>App displays a map of their friends recent habit events. </li>
    </ol> </td>
  </tr>
</table>



US 06.04.01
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
    <td>User clicks "Hightlight Event" on "Create Habit" page before clicking create event.</td>
    <td>User clicks "Hightlight the event of their friends that are within 5km.</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User is authenticated</td>
    <td>User has friends that have habit events, that are within 5km.</td>
    <td>User creates habit events.</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>User has their habit events highlighted.</td>
    <td>User has the habit event of their friends highlighted.</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects "Create habit"</li>
  <li>User clicks "Highlight" button</li>
  <li>User clicks create event</li>
    </ol> </td>
    <td>Basic flow 2</td>
    <td><ol>
  <li>User logs into the app</li>
  <li>User selects "Social"</li>
  <li>User selects "Map" button</li>
  <li>User clicks event of one of their friends</li>
  <li>User selects highlight event after clicking on friends habit event</li>
    </ol> </td>
  </tr>
</table>



