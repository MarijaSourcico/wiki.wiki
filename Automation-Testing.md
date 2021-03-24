<table>
  <tr>
   <td>Suite Name
   </td>
   <td>Test Name
   </td>
   <td>Android
   </td>
   <td>Desktop
   </td>
   <td>Chrome
   </td>
   <td>&experienceId
   </td>
   <td>&launcher
   </td>
   <td>&mobile
   </td>
   <td>&maxFaceSize
   </td>
   <td>&playground
   </td>
   <td>&scene_configuration
   </td>
  </tr>
  <tr>
   <td>Visualizer Smoke Tests
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Visualizer
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Favorites
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Hotspots
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Window
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
<h6>Scenes - end to end tests</h6>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Visualizer
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Scenes
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
<h6>Hotspots - end to end tests </h6>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Visualizer
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>Hotspot
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
   <td>✓
   </td>
  </tr>
</table>
<h2>Test descriptions</h2>
<ol>
<li>Visualizer - smoke tests
<p>
    I. Visualizer
</p>
<ul>
<li>Should Load : expect visualizer to load
<li>Should have visible float menu : expect floating menu to be visible in DOM
and UI
<li>Should have visible save scene menu : expect to have “heart” icon to save
scene
</li>
</ul>
</li>
</ol>
<p>
	II. Favorites
</p>
<ul>
<li>Should add and remove favorites from save scene menu : save scene > open
favorites > expect favorites container to be favorites > expect list count to be
1 > remove scene using “heart” icon > expect list count to be 0
<li>Should add favorites from save scene menu and remove from favorites panel :
save scene > open favorites > expect favorites container to be favorites >
expect list count to be 1 > remove scene using “trash” icon > expect list count
to be 0
<p>
        III. Scenes
</p>
<ul>
<li>Should open scene panel : expect scene panel to be visible in DOM and UI >
expect scenes container to be scenes
</li>
</ul>
</li>
</ul>
<p>
IV. Hotspots
</p>
<ul>
<li>Should open Hotspot drawer(strip) : expect hotspot drawer to be visible in
DOM and UI
<li>Should close Hotspot drawer(strip) : expect hotspot drawer to be closed on
click side
<li>Should select Hotspot item and open a panel: expect to select “Countertop”
hotspot
</li>
</ul>
<p>
V.Window
</p>
<ul>
<li>Should be full screen : expect visualizer to be shown in Full screen
</li>
</ul>
<ol>
<li>Scenes - end to end tests
<p>
    I. Visualizer
</p>
<ul>
<li>Should Load : expect visualizer to load
<p>
    II. Scenes
</p>
<ul>
<li>Should open scene panel : expect scenes panel to be visible in DOM and UI
<li>Should filter scenes : expect using filter to show proper scene count in
list
<li>Should select and change scene : expect a scene to be selected and loaded
<li>Should select scene from favorites : expect to selec scene from favorites
and load it
<li>
<li>Hotspots - end to end tests
<p>
    I. Visualizer
</p>
<ul>
<li>Should Load : expect visualizer to load
<p>
    II. Hotspot
</p>
<ul>
<li>Should open Hotspot drawer(strip) : expect hotspot drawer to be visible in
DOM and UI
<li>Should select hotspot item and open a panel : each hotspot select  > expect
hotspot title to match title in opened hotspot panel
<li>Should filter items : expect selected filter to show correct tag list count
<li>Should add a product to favorites : expect added product using “heart” icon
to be in favorites
<li>Should have selected products : get array from hotspots products > expect to
match
<li>Should select a product : select a product from list > expect product
selected to match array from applied products on scene