UC 05.01.01
<br>
<table>
  <tr>
    <th>Use case name</th>
    <th>requestFollow </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary), participant </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User to ask permission to follow the statuses of other participants's statuses of all their habits, and follow for each of their habits, it's most recent event  </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>Request follow button</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>Access to users database </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the other participant is prompted that the User wishes to follow them and can decide whether to accept or not  </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>Open the search database for participants </li>
  <li>Press on profile of participant you'd like to add </li>
  <li>Press the request follow button </li>
  <li>System prompts the other participant that this User wishes to follow them </li>
    </ol> </td>
  <tr>
<tr>
<td>Exception 1</td>
    <td><ol>
<li>User does not wish for the other participant to follow them
<li>User declines the other participant follow request
  <ol></td>
 <tr>
<tr>
<br>
<tr>
<td>User Stories Addressed</td>
 <td> US 05.01.01 </td>
  </tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot search for another User to request a follow without being online. </td>
</tr>
</table>
UC 05.02.01

<table>
  <tr>
    <th>Use case name</th>
    <th>acceptFollow </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary), participant </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>For User to accept the participant follow request  </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>Prompt to User which says participant has requested User to allow them to follow the User  </td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>Participant wishes to follow the User and the User wishes to accept  </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, User accepts and the other User is granted permission to follow the User    </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User is prompted that another participant wishes to add them   </li>
  <li>They are given the choice on whether to accept or decline  </li>
  <li>User accepts the other participant follow request  </li>
  <li>System prompts the other participant that the User has granted them permission </li>
    </ol> </td>
  </tr>
<tr>
<td>User Stories Addressed</td>
 <td> US 05.02.01 </td>
  </tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot accept another User's follow request without being online. </td>
</tr>
</table>
<br>
<br>

UC 05.03.01

<table>
  <tr>
    <th>Use case name</th>
    <th>ViewFriendsActivity  </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>User (primary), participant </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>For the User to view as a list the habit statuses of the Users they are granted to follow, ordered by participant identifier then habit title  </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>Select ViewFriendsActivity button   </td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>To be able to view friends activity which will display the habit statuses of the participants the User was granted permission to follow they must actually have participants who have accepted or granted them permission to follow    </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>the habit statuses of the participants the User is granted to follow are displayed, ordered by participant identifier then habit title.    </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>Select the ViewFriendsActivity button     </li>
  <li>The user is able to scroll view as a list the habit statuses of the participants they follow    </li>
    </ol> </td>
<tr>
<tr>
  <td>Exception 1</td>
    <td><ol>
<li>User has no other participants who've granted them permission to follow
<li>User's ViewFriendsActivity page shows they have no one they are following
  <ol></td>
 <tr>
<tr>
</tr>
<td>User Stories Addressed</td>
 <td> US 05.03.01 </td>
  </tr>
<tr>
<td>Online/Offline Behaviour</td>
<td> Strictly Online Capability. Cannot browse friends activity without being online. </td>
</tr>
</table>