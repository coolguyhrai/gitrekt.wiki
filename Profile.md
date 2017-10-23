<table>
  <th>UC 03.01.01</th>
  <tr>
    <th>Use case name</th>
    <th> LoginToUserProfile </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td>Exisiting User (primary) </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td>User logins into account/application and gains access to the application features  </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects login Button</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User enters login information</td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the user is allowed access to the application</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>Enters username</li>
  <li>Select login button </li>
  <li>System verifies user login information with preexisting database </li>
  <li>User gains access to account, if login information is successful. If not successful
       user is prompted to reenter username/password</li>
 </ol>
 </td>
  </tr>
  <tr>
    <td>Exception 1</td>
    <td><ol>
    <li>User name does not exist in system</li>
    </ol></td>
  </tr>
  <tr>
    <td>Exception 2</td>
    <td><ol>
    <li> The user is presented with a message telling them to enter a correct username </li>
    </ol></td>
  </tr>
  <tr>
    <td>Exception 3</td>
    <td><ol>
    <li> Network request/response fails</li>
    <li> Failure message shown to user</li>
    <li> User can select the login button again</li>
    </ol></td>
  </tr>
  <tr>
  <td> User Story Addressed </td>
  <td> US 03.01.01 </td>
  </tr>
 </tr>
<td>Online/Offline Behaviour</td>
<td> Login available whether user is online or offline. </td>
</tr>
</table>
<br>

<table>
  <th>UC 03.02.01</th>
  <tr>
    <th>Use case name</th>
    <th> LogoutOfUserProfile </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td> Existing User (primary) </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td> Logs user out of account/Application </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td> User selects Logout button  </td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td> User selects logout button </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, User logout of account/application. Account information and habit activities are saved    </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects logout button </li>
  <li>System saves account information and habit activities</li>
  <li>User is successfully logged out of account/application </li>
    </ol></td>
  </tr>
  <td> User Story Addressed </td>
  <td> US 03.01.01 </td>
  <tr>
  <td>Online/Offline Behaviour</td>
  <td> Logout is available whether user is online or offline. </td>
  </tr>
</table>
<br>


