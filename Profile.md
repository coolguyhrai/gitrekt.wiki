<table>
  <th>US 03.01.01</th>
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
  <li>Enters username and password </li>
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
</table>

<br>

<table>
  <th>US 03.02.01</th>
  <tr>
    <th>Use case name</th>
    <th> SignUpUserProfile </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td> New User (primary) </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td> Creates a new user account </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td> User selects sign up button  </td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td> User enters all information necessary for creation of a new account/User has not logged into the app </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, user account information is stored in a database and is granted access to the application   </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User selects sign up option </li>
  <li>User is given requirements needed to create an account  </li>
  <li>System stores and creates user account in database </li>
  <li>User is granted access to the application t</li>
    </ol> </td>
  </tr>

  <tr>
    <td>Exception 1</td>
    <td><ol>
    <li> User name is already in use</li>
    </ol></td>
  </tr>
 <tr>
    <td>Exception 2</td>
    <td><ol>
    <li> The user is presented with a message telling them to choose another user name</li>
    <li> Username is blank</li>
    <li> User is presented with error message telling them to enter username</li>
    </ol></td> 
 </tr>
  <tr>
    <td>Exception 3</td>
    <td><ol>
    <li>  Network request/response fails</li>
    <li> Failure message shown to user</li>
    <li> User can select the sign up button again</li>
    </ol></td>
  </tr>




</table>
<br>

<table>
  <th>US 03.03.01</th>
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
    </ol> </td>
  </tr>
</table>
<br>

<table>
  <th>US 03.04.01</th>
  <tr>
    <th>Use case name</th>
    <th> Forgot password </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td> Existing User (primary) </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td> Resets user password </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td> User selects forgot password button  </td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td> User knows what they want as a new password </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, the user is able to reset the password </td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
  <li>User enters security question answer(s)</li>
  <li>Reenters and set new password</li>
  <li>System, saves updated password in database</li>
    </ol> </td>
  </tr>
</table>
<br>

<table>
  <th>US 03.05.01</th>
  <tr>
    <th>Use case name</th>
    <th> ViewaAndEditUserProfile </th>
  </tr>
  <tr>
    <td>Participating Actors</td>
    <td> Existing User/New User  (primary) </td>
  </tr>
  <tr>
    <td>Goals</td>
    <td> Creates or edit user's profile </td>
  </tr>
  <tr>
    <td>Trigger</td>
    <td>User selects any button related to profile settings</td>
  </tr>
  <tr>
    <td>Precondition</td>
    <td>User, must have preexisting account. </td>
  </tr>
  <tr>
    <td>Postcondition</td>
    <td>On success, user is able to navigate, edit and customize profile settings.</td>
  </tr>
  <tr>
    <td>Basic flow</td>
    <td><ol>
    <li>User must have an already created account</li>
    <li>User can access any button within the application related to profile. </li>
    <li>User is able to navigate application, edit and customize profile settings. </li>
    </ol> </td>
  </tr>
</table>
<br>


<table>
<tr>
<td> Sample user case diagram for profile </td>
<td><a href="https://www.lucidchart.com/documents/embeddedchart/20fef590-38d2-4aa2-90e3-2dc9c5f77829">User Case: Profile</a>
</td>
</tr>
</table


