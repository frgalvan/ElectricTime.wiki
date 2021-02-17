# ElectricTime
ElectricTime took some ad-hoc learning to create since I've never extensively coded in Java, or for Android before.  I used this opportunity to really get comfortable with Java and learn about the development granularity offered by Android Studio.

## Application Walkthrough

<table align="center">
  <td align="center">
  <img src="https://github.com/frgalvan/ElectricTime/blob/main/app/src/main/imgs/img1.png" width="400px" align="middle"/>
  <br>
    <em>Figure 1: root/ main view</em>
  </td>
    
  <td align="center">
  <img src="https://github.com/frgalvan/ElectricTime/blob/main/app/src/main/imgs/img2.png" width="400px" align="middle"/>
  <br>
    <em >Figure 2: dropdown selection</em>
    </td>
</table>


From the root screen, the user will be greeted with a pleasant sky-blue background with a gradient transition into light-gray.  They are prompted to *"Select a method of transport"*.  After tapping the downward arrow on the right, a drop-down menu appears (*Figure 2*), allowing them to select from 1 of 9 electric vehicles, or the default selection: Walking.  


Once a vehicle is chosen, the selected vehicle's Icon will replace the default one displayed in the dropdown (spinner) container. Underneath the transport selection, the user's can fill out a text field with their desired distance to travel.  This is signaled to the user by the *"Distance(miles)"* placeholder inside the text field. The user can then submit their distance by tapping the button to the right labeled *"How long will it take?"*

<p align="center">
  <img src="https://github.com/frgalvan/ElectricTime/blob/main/app/src/main/imgs/img3.png" width="400px" align="middle"/>
  <br>
    <em>Figure 3: results</em>
</p>

After entering their distance, the application boldly displays the time it will take to travel with their selected transport.  I chose to apply some color in the result to implicitly signal the validity of their inquiry. Meaning: if the users vehicle of choice lacks sufficient range to travel the entire distance, the impossible results will be replaced with red text reading **"Too far: Out of Range"**, otherwise the primary results will be displayed in green (meaning distance is within range).

Under the primary results, there's an italicized header reading *"Here's how long it might take for the others..."* (just north of center in Figure 3), underneath of which are the same list of transports (minus the primary selection) as the initial list, each with the calculation to travel the user's distance if that distance is within range (and *"Too far for this vehicle!"* of not).

<p align="center">
  <img src="https://github.com/frgalvan/ElectricTime/blob/main/app/src/main/imgs/img4.png" width="790px" align="middle"/>
  <br>
    <em>Figure 4: landscape orientation</em>
</p>

And as extra credit, we were challenged with allowing our app to provide a layout for landscape orientation.  The layout is effectively the same as the original with some reorganizing of the individual buttons/ menus to make better use of the open space.

# Later: link to technical details (flesh out the wiki)